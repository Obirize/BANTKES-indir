# BANTKES

Kaset çalar gibi çalışan Windows programı. Bilgisayarda çalan sesi kaydeder, linkten indirir, istediğin yeri kesip DAW'a verir.

![BANTKES ekranı](ekran.png)

## Ne yapar

- **Sesi kaydeder:** YouTube'da videoyu aç, **KAYIT**'a bas, bitince **DURDUR**. Yalnız tarayıcının sesini ya da bilgisayardaki bütün sesleri alır, kaynağı **SES KAYDET** tuşundan seçersin.
- **Linkten indirir:** **LİNK İNDİR**'e bas, linki yapıştır, **SADECE SES** ya da **VİDEO** seç, **İNDİR**. Yüzde kasetin gözlerinde görünür.
- **Keser:** Dalgada güzel yeri seç, **KES VE KAYDET**. Fare tekerleğiyle ya da + ve − tuşlarıyla yaklaşırsın. **Sürükle bırak** ile FL Studio ya da Ableton'a alırsın.
- **Boş yeri atar:** Silmek istediğin yeri seç, **Delete**'e bas. Kayıt da dosya da kısalır. Eski hali Geri Dönüşüm Kutusu'na gider, Ctrl+Z geri alır.
- **Adını değiştirir:** KAYITLARIM'da satıra sağ tıkla, **Adını değiştir**, ya da satırı seçip F2'ye bas. Diskteki dosyanın adı da değişir.
- **Yardımcı çubuk:** Başlıktaki küçük kaset simgesine bas, program ekranın üstünde ince bir çubuğa döner. YouTube'dan ayrılmadan **KAYIT**'a basarsın, **İNDİR** kopyaladığın linki alır.

Dosyalar `Müzik\Bantkes` klasöründe durur, sağ alttaki **KLASÖRÜ AÇ** gösterir.

## Kurulum

Kurulum yok. [İndirme sayfasından](https://github.com/Obirize/BANTKES-indir/releases/latest) `BANTKES-tam.zip` dosyasını indir, bir klasöre aç, `BANTKES.exe`'ye çift tıkla. Yalnız Windows'ta çalışır.

Windows ilk açılışta "Bilinmeyen yayıncı" uyarısı verebilir. Program imzasız olduğu için normaldir: **Ek bilgi**, sonra **Yine de çalıştır**.

## Güncelleme

Yeni sürüm yayınlanınca program açılışta görür, şeritte **YÜKLE** tuşu çıkar. Basınca yeni sürüm iner, denenir, program kapanıp yenisiyle açılır. Kayıtların ve ayarların yerinde kalır. Yeni sürüm çalışmazsa eskisi kalır.

## Kısayollar

| Tuş | İş |
|---|---|
| Boşluk | Çal, durdur |
| R | Kayıt |
| S | Kaydet |
| L | Döngü |
| Delete | Seçili yeri sil |
| F2 | Kaydın adını değiştir |
| Ctrl+Z | Geri al |
| Shift + oklar | Seçim |

## Bilmen gerekenler

- YouTube sesi zaten sıkıştırılmıştır. WAV onu bozmaz ama iyileştirmez.
- Kopya korumalı içerik (Spotify, Netflix gibi) indirilemez, program bunu aşmaya çalışmaz.
- YouTube indirici zaman zaman bozulur. Program kendini güncellemeyi dener, olmazsa şeritte **GÜNCELLE** çıkar.
- Hata olursa günlük dosyası: `%LOCALAPPDATA%\Bantkes\gunluk`

