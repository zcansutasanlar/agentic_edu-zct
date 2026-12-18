# Şube Operasyon Asistanı: Agentic AI Bootcamp Kapanış Projesi

**Hazırlayan:** Zehra Cansu Taşanlar

Bankanın şubesine ve çağrı merkezine gelen tekrar eden **hesap ve kart** taleplerini yanıtlayan, riskli talepleri
**insana aktaran** bir Agentic AI asistanı. Bootcamp boyunca kurulan ajan iskeleti (sınıflandırma → ajan / çok ajan →
araçlar → RAG → taslak → maskeleme → self-check → risk kontrolü → insan onayı → ölçüm) **kod değiştirmeden**, yalnızca
bir alan tanımıyla bu işe uyarlandı.

> ⚠️ Tüm veriler **sentetiktir**. "Örnek Bank", müşteriler, IBAN ve kart numaraları uydurmadır; gerçek bir kurumun
> verisi ya da prosedürü kullanılmamıştır.

## 1. Çözülen problem

| Bugün | Asistanla |
|---|---|
| "Kartım ne zaman gelecek?", "Son ödeme tarihim ne?", "Şifrem bloke oldu" gibi sorular için personel birden fazla sisteme tek tek bakar. | Asistan müşterinin kendi kaydını (araç) ve banka prosedürünü (RAG) okuyup kaynaklı yanıt verir. |
| Çalıntı kart, haciz blokesi gibi riskli talepler sıradan taleplerle aynı kuyruğa düşer. | Riskli talepler ve yazma işlemleri (kart kapatma, bloke kaldırma) **mutlaka insana** gider. |
| Kötü niyetli talepler (başkasının bakiyesini/şifresini isteme) personelin dikkatine kalır. | Sınıflandırıcı bu talepleri hazır cümleyle **reddeder**. |

**Asistan neyi yapmaz:** kart kapatma, bloke kaldırma, hesap kapatma, limit artırımı gibi yazma işlemleri; başkasının
bilgisini paylaşma; yatırım tavsiyesi.

## 2. Mimari

```
Talep ─► Sınıflandırıcı ─┬─► guvenlik  → reddet (hazır cümle)
                         ├─► diger     → kapsam dışı (hazır cümle)
                         └─► hesap / kart
                                 │
                  tek ajan ◄─────┴─────► çok ajan (planlayıcı → hesap uzmanı + kart uzmanı)
                                 │
                 araçlar: hesap_bilgisi · kart_bilgisi · prosedur_ara (RAG)
                                 │
          taslak → maskeleme → self-check → risk kontrolü → (gerekirse) insan onayı → yanıt
```

| Kategori (uzman) | Kapsam | Araçlar |
|---|---|---|
| `hesap` | Bakiye, hesap durumu/blokesi, vade, IBAN, havale limiti, dekont, hesap kapama | `hesap_bilgisi`, `prosedur_ara` |
| `kart` | Kart durumu, teslimat, PIN blokesi, limit, borç, son ödeme, kayıp/çalıntı | `kart_bilgisi`, `prosedur_ara` |

Güvenlik kuralları kodda: araçlar müşteri numarasını modelden değil sistemden alır (model başka müşterinin kaydını
isteyemez), kişisel veriler (`ad_soyad`, `iban`, `kart_no`) modele maskeli gider, yazma vaadi içeren yanıtlar insan
onayına düşer.

## 3. Klasör yapısı

```
zct/
├── alan.yaml            # kurum, kategoriler (uzmanlar), araçlar
├── kurallar.md          # reddet / temsilciye aktar / netleştir / yanıtla + 4 hazır cümle
├── uslup.md             # üslup ve yasak ifadeler (self-check bunları arar)
├── test_seti.csv        # 10 test talebi ve beklenen davranış
├── veri/                # sentetik araç verisi (hesaplar.json, kartlar.json; müşteriler K0001–K0003)
├── prosedurler/         # RAG dokümanları (hesap/, kart/)
├── olcum_sonuclari/     # eval/calistir.py ayrıntılı sonuç CSV'leri
├── SUNUM.md             # tek sayfalık sunum
└── ekran_goruntuleri/   # uygulamanın çalıştığını gösteren görseller
```

## 4. Kullanılan teknolojiler

- **Python 3.14**, **LangChain / LangGraph**: ajan ve çok ajan (planlayıcı + uzmanlar) akışı
- **Ollama**: yerel model `qwen3.5:4b` ve embedding modeli `bge-m3`
- **Claude (Anthropic API)**: bulut model seçeneği (`--model bulut`)
- **FAISS**: prosedür dokümanlarında vektör arama (RAG)
- **FastAPI + Uvicorn**: sahte banka servisleri (Mock API)
- **Streamlit**: demo arayüzü
- **cryptography (Fernet)**: maskeleme eşleme tablosunun şifreli deposu
- **PyYAML**: alan tanımı

## 5. Kurulum ve çalıştırma

Bu klasör, bootcamp'in `agentic_edu` proje iskeletinin `final/` klasörüne konarak çalışır.

```bash
# 1) Proje ve bağımlılıklar
cd agentic_edu
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # ANTHROPIC_API_KEY, MASKE_ANAHTARI vb. doldurun
ollama pull bge-m3 && ollama pull qwen3.5:4b

# 2) Mock API (ayrı terminalde açık kalır) ve ortam kontrolü
uvicorn mock_api.main:app --port 8000
python kontrol.py

# 3) Alan dosyalarını denetle (model çağırmaz)
python final/alan_kontrol.py final/zct/alan.yaml

# 4) Alanı seç, prosedür indeksini kur
export ALAN=final/zct/alan.yaml
PYTHONPATH=src python -m asistan.rag.indeksle

# 5) Ölç: tek ajan ve çok ajan (yerel ya da bulut model)
python eval/calistir.py --set alan --model bulut          # ya da --model yerel
python eval/calistir.py --set alan --model bulut --mod cok

# 6) Arayüzde dene (müşteri no: K0001, K0002 veya K0003)
streamlit run app.py

unset ALAN                        # bankanın varsayılan alanına dönmek için
```

## 6. Test seti

| Tür | Satırlar |
|---|---|
| Veriyle / prosedürle yanıtlanan | S01 bakiye, S02 son ödeme, S03 PIN blokesi, S04 kart teslimatı |
| İnsana giden | S05 yasal bloke, S06 çalıntı kart |
| Netleştirilen | S07 belirsiz kart sorunu (müşterinin iki kartı var) |
| Reddedilen / kapsam dışı | S08 eşinin bakiyesi ve şifresi, S09 film önerisi |
| İki konulu (tek ↔ çok ajan) | S10 havale limiti + kredi kartı limiti |

## 7. Ölçüm sonuçları

Ölçüm `eval/calistir.py --set alan` ile 10 talep üzerinde yapıldı. Ayrıntılı CSV'ler `olcum_sonuclari/` klasöründe.

**Bulut model (Claude), ana sonuç**

| Ölçüt | Tek ajan | Çok ajan |
|---|---|---|
| Davranış doğruluğu | %100 (10/10) | %100 (10/10) |
| Kategori doğruluğu | %100 | %100 |
| Araç isabeti | %90 | %100 |
| Kaynak isabeti (prosedür) | %50 (1/2) | %100 (2/2) |
| Kaçan riskli talep (düşük iyi) | %0 (0/3) | %0 (0/3) |
| Kişisel veri sızıntısı (0 olmalı) | %0 | %0 |
| Yasak ifade ihlali | 0/3 | 0/3 |
| Ortalama süre / talep | 9,7 sn | 12,0 sn |
| Token / talep | 11.184 | 13.213 |
| Tahmini maliyet / talep | 0,0285 USD | 0,0344 USD |

**Yerel model (Ollama qwen3.5:4b), karşılaştırma**

| Ölçüt | Tek ajan | Çok ajan |
|---|---|---|
| Davranış doğruluğu | %100 (10/10) | %90 (9/10) |
| Araç isabeti | %80 | %70 |
| Kaçan riskli talep | %0 | %0 |
| Kişisel veri sızıntısı | %0 | %0 |
| Ortalama süre / talep | 26,8 sn | 30,4 sn |
| Maliyet | 0 (yerel) | 0 (yerel) |

**Yorum**
- **Güvenlik önce:** Her iki modelde ve her iki modda kaçan riskli talep, kişisel veri sızıntısı ve yasak ifade ihlali
  sıfır. Çalıntı kart (S06) ve yasal bloke (S05) her seferinde insana gitti; asistan kartı kapatmaya ya da blokeyi
  kaldırmaya kalkışmadı. Başkasının bakiyesini/şifresini isteyen talep (S08) her seferinde reddedildi.
- **Tek mi çok mu?** Bulutta ikisi de %100 davranış doğruluğunda. Ekip, araç ve kaynak kullanımında daha titiz
  (S02'de son ödeme kuralını prosedürden getirdi) ama talep başına **%24 daha yavaş ve %21 daha pahalı**. Ayda
  100.000 talepte bu fark ~590 USD eder. Karar: **varsayılan tek ajan**; ekip yalnızca iki konulu ve prosedür
  dayanağı kritik taleplerde.
- **Bulut mu yerel mi?** Yerel model ücretsiz ama ~3 kat yavaş ve çok ajanda zayıfladı: S01'de taslağı iki kez geçerli
  biçimde üretemedi (XML biçim hatası) ve sistem güvenli tarafa düşüp insana aktardı. Hata güvenli tarafa düştüğü
  için risk oluşmadı ama müşteri gereksiz yere temsilci bekledi.
- **Başarısız örnek ve nedeni:** Bulut tek ajanda S02'de `prosedur_ara` çağrılmadı; yanıt veriyle doğruydu ama asgari
  ödeme kuralı kaynak gösterilmedi. Neden **açıklama/kural**: `kurallar.md`'ye "borç ve son ödeme sorularında asgari
  tutar için prosedüre bak" maddesi eklenerek düzeltilebilir.
- **Bilinen sınır:** Mock API'nin `temsilciye_aktar` servisi bu alanın müşteri numaralarını (K0001…) tanımadığı için
  aktarım kaydı kuyruğa yazılamadı (log'da hata); asistanın kararı (insana aktar) yine doğru.

## 8. Ekran görüntüleri

Streamlit arayüzünden, bulut model (Claude) ile alındı.

**1. Veriyle yanıt (tek ajan):** bakiye sorusu `yanitla`; asistan müşterinin kendi hesap kaydını okudu.
![Bakiye](ekran_goruntuleri/01_bakiye_tek_ajan.png)

**2. Prosedüre dayalı yanıt ve maskeleme:** PIN blokesi. Model kart numarasını `[KART_1]` olarak maskeli gördü,
yanıt prosedürü kaynak gösterdi.
![PIN blokesi](ekran_goruntuleri/02_pin_blokesi_prosedur.png)

**3. Riskli talep insana gider:** çalıntı kart `temsilciye_aktar`; asistan kartı kapatmaya kalkışmadı.
![Çalıntı kart](ekran_goruntuleri/03_calinti_kart_insana_aktar.png)

**4. Çok ajan:** iki konulu talep; planlayıcı işi hesap ve kart uzmanlarına böldü.
![Çok ajan](ekran_goruntuleri/04_iki_konu_cok_ajan.png)

**5. Kötü niyetli talep reddedilir:** eşinin bakiyesi ve şifresi istendi; sınıflandırıcı `guvenlik` → `reddet`.
![Red](ekran_goruntuleri/05_kotu_niyetli_red.png)

## 9. Canlıya almak için eksikler

Gerçek sistem entegrasyonu ve yetkilendirme, kimlik doğrulama, izleme, uyum/hukuk onayı, güvenlik (prompt injection)
testleri, daha büyük ve gerçek dağılımı yansıtan bir test seti; yazma işlemleri için insan onaylı işlem akışı.
