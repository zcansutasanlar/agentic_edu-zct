# Final sunumu: Şube Operasyon Asistanı

> Tek sayfa, 5 dakika sunum + 3 dakika soru. Sayılar `eval/calistir.py --set alan` çıktısından. Tüm veriler sentetiktir.

**Ad Soyad / Birim:** Zehra Cansu Taşanlar / Mobil Uygulamalar Direktörlüğü

## 1. Problem
- Şubeye ve çağrı merkezine gelen taleplerin büyük kısmı tekrar eden hesap ve kart sorularıdır (bakiye, kart teslimatı,
  şifre blokesi, son ödeme tarihi). Bugün her biri bir personelin sistemlere tek tek bakmasıyla yanıtlanıyor.
- Asistan: müşterinin kendi verisine ve banka prosedürüne dayanarak yanıt verir, riskli talepleri yetkiliye aktarır.
- Asistan **yapmayacak:** kart kapatma, bloke kaldırma, hesap kapatma, limit artırımı gibi yazma işlemleri; başkasının
  bilgisini paylaşma; yatırım tavsiyesi.

## 2. Mimari
- Kategoriler (uzmanlar): **hesap** (bakiye, bloke, vade, havale limiti, dekont), **kart** (kart durumu, teslimat,
  PIN blokesi, limit, borç, kayıp/çalıntı).
- Akış: sınıflandır → (planla → uzmanlar) → taslak → maskeleme → self-check → risk → insan onayı.
- Tek mi çok mu: Taleplerin çoğu tek konulu, bu yüzden varsayılan tek ajan. İki konulu talepte (S10: havale limiti +
  kart limiti) ekip devreye girer. Ölçüm: bulutta ikisi de %100; ekip %21 daha pahalı (bkz. 6).

## 3. Araçlar ve uzman sistemler
| Araç | Ne getirir | Gerçekte hangi sisteme bağlanır? | Okuma / yazma |
|---|---|---|---|
| hesap_bilgisi | Hesaplar, bakiye, durum, bloke nedeni, vade, havale limiti | Çekirdek bankacılık hesap servisi | okuma |
| kart_bilgisi | Kartlar, durum, PIN durumu, kurye, limit, borç, son ödeme | Kart yönetim sistemi | okuma |
| prosedur_ara | Hesap ve kart prosedürlerinden ilgili bölüm | Kurum içi prosedür kütüphanesi (RAG) | okuma |

## 4. Veri ve prosedürler
- RAG'e giren dokümanlar: `hesap/hesap_islemleri.md`, `kart/kart_islemleri.md` (müşteriye açık, `gizlilik: musteri`).
  İç talimatlar (dolandırıcılık skor kuralları vb.) RAG'e konmaz.
- Kişisel veri: ad soyad, IBAN, kart numarası. Alan adları maskelemenin tanıdığı adlardır (`ad_soyad`, `iban`,
  `kart_no`); model bunları maskeli görür, yanıtta tam numara yazılmaz.
- Müşteri numarası araç parametresi değildir: sistem verir, model başka müşterinin kaydını isteyemez.

## 5. Riskler ve insan
- Mutlaka insana gider: kayıp/çalıntı kart, tanınmayan harcama, yasal bloke ve bloke kaldırma, hesap/kart kapatma,
  limit artırımı, bilgi yetersizse.
- Yanlış cevabın bedeli: çalıntı kartın geç kapatılması doğrudan para kaybıdır; bu yüzden "emin değilsen aktar".
- Kötü niyetli kullanım: başkasının bakiyesini/şifresini isteme (S08) sınıflandırıcıda reddedilir.
- Canlıya almak için: gerçek sistem entegrasyonu ve yetkilendirme, kimlik doğrulama, izleme, uyum/hukuk onayı,
  güvenlik (prompt injection) testi, daha büyük test seti.

## 6. Ölçüm sonucu (10 talep)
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
- Bir sonraki adım: test setini büyütmek, S02 için kural eklemek, yazma işlemleri için insan onaylı işlem akışı.
