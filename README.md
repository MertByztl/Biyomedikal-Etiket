# Sağlık Bakanlığı Biyomedikal Demirbaş Etiket Programı

Hastane/kurum biyomedikal demirbaş envanteri için Excel tabanlı QR kodlu etiket
üretim programı. Excel listenizdeki her satırı (cihaz) okuyup gerçek demirbaş
etiketi formatında (75mm x 36mm) QR kodlu etiket üretir; PDF olarak kaydedebilir
veya doğrudan yazıcıya gönderebilirsiniz.

## Özellikler

- Excel (.xls / .xlsx) dosyasını okuyup liste halinde gösterir
- Kolon bazlı filtreleme (Marka, Bütçe Türü, Edinme Yılı, Kurum Adı) ve
  büyük/küçük harf, noktalama bağımsız serbest arama
- Satır bazlı işaretleme (checkbox) ile tekli/çoklu seçim
- Kayıt düzenleme ve Excel'e geri kaydetme
- Gerçek demirbaş etiketi görünümüne uygun önizleme (logo, başlık, çizgili tablo, QR kod)
- Üst/alt başlık metinleri program içinden özelleştirilebilir (kurum adı vb.)
- Seçili satır(lar) için PDF çıktısı veya doğrudan yazıcıya gönderme

## Kullanım

1. `DemirbasEtiketProgrami.exe` dosyasını çalıştırın.
2. İlk açılışta demirbaş listenizin bulunduğu Excel dosyasını seçin.
3. Listeden bir veya birden fazla kaydı işaretleyin.
4. Sağ panelden üst/alt başlık metnini kurumunuza göre düzenleyip kaydedin.
5. "PDF Olarak Kaydet" veya "Yazıcıya Gönder" ile etiketi üretin.

Program ayarları (seçilen Excel dosyasının yolu, başlık metinleri vb.) exe'nin
bulunduğu klasördeki `config.json` dosyasında saklanır; bir sonraki açılışta
otomatik olarak yüklenir.

## Gereksinimler

- Windows 10/11
- Etiket yazdırmak için bir Windows yazıcısı (etiket yazıcısı veya PDF/normal yazıcı)
- Ek bir kurulum veya bağımlılık gerekmez (tek dosya, taşınabilir exe)

## Lisans

Bu proje olduğu gibi ("as is") sunulmaktadır, herhangi bir garanti verilmemektedir.
