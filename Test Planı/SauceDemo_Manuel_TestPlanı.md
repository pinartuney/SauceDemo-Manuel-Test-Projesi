# SauceDemo Manuel Test Planı

## 1. Amaç 

SauceDemo (https://www.saucedemo.com) e-ticaret demo sitesinde giriş, sepet ve sipariş tamamlama akışlarının beklendiği gibi çalıştığını manuel olarak doğrulamak.


## 2. Test Ortamı

|  |  |
|---|----|
|Ürün| https://www.saucedemo.com (demo e-ticaret web sitesi)|
|Tarayıcı| Chrome 158.0.8127.37(64 bit),<br> Firefox 162.0 (64 bit),<br> Microsoft Edge 159.0.4402.55 (64 bit) |
|İşletim Sistemi| Windows 11 |
|Test Tarihi | |
|Test Türü   | Manuel, keşifsel ve senaryo tabanlı |


## 3. Kapsam (Test Edilecekler)

1. **Giriş (Login):** Kayıtlı kullanıcı bilgileriyle giriş, hatalı giriş
2. **Sepet:** ürün ekleme, ürün çıkarma, sepeti tamamen boşaltma
3. **Sipariş Tamamlama(Checkout):** sipariş formunu doldurup siparişi tamamlama,fatura yazdırma
4. **Çıkış:** hamburger menüden Long out ile çıkış

## 4. Kapsam Dışı (Test Edilmeyecekler)

- Hamburger menüdeki [All Items, About, App State, ...]
- [Ürün sıralama ve filtreleme]
- Performans, güvenlik ve uyumluluk ( farklı cihaz) testler

## 5. Gözlemler 
- Sipariş adımında yalnızca [form alanlarını yaz: ad, soyad, posta kodu] isteniyor,
  kart veya ödeme bilgisi istenmiyor, ödeme yöntemi de belirtilmiyor.
  (Bu bir demo site olduğu için hata değil, gözlem olarak not edildi.)

## 6. Giriş ve Çıkış Kriterleri

- **Başlangıç:** Site erişilebilir, test kullanıcıları belli.
- **Bitiş:** Tüm test case'ler çalıştırıldı, sonuçlar kaydedildi, bulunan hatalar raporlandı.


## 7. Çıktılar

- Test Case Listesi ve Sonuçları
- Hata Raporları (Bulunursa)
