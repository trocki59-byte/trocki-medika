# TROÇKİ Medika

Türkçe web tabanlı hastane yönetimi **demo uygulaması**. HTML, CSS ve JavaScript ile çalışır; derleme veya paket kurulumu gerektirmez.

## Çalıştırma

`index.html` dosyasını güncel bir tarayıcıda açın. Tercihen klasörü bir statik HTTP sunucusuyla sunun. GitHub Pages için kaynak `main`, klasör `/ (root)` seçilmelidir.

## Modüller

- Hasta ekleme/düzenleme, bağlantılı dosya ve idari notlar
- Randevu planlama, yeniden planlama, hekim/hasta çakışma kontrolü, muayene durumu ve iptal
- Poliklinik ve personel dağılımı, vardiya bilgisi
- Yatış, boş yatak kontrolü, tek aktif yatış ve taburcu
- Tetkik istemi, numune/işlem durumu, manuel sonuç
- İlaç ve sarf stokları, giriş/çıkış, kritik stok ve son kullanım kontrolü
- Hizmet/fatura ve kısmi/tam tahsilat kayıtları; fazla ödeme kontrolü
- Hesaplanan raporlar, yazdırma, yerel işlem günlüğü
- Dört tema, kurum adı, JSON yedekleme ve doğrulamalı geri yükleme

## Veri saklama ve sınırlar

**Gerçek hasta bilgisi girmeyin.** Bu sürüm tanıtım ve iş akışı değerlendirmesi içindir. Örnek kişiler kurgusaldır. Veriler şifrelenmemiş tarayıcı localStorage alanında tutulur; hesap, kimlik doğrulama, rol tabanlı erişim veya sunucu yoktur. Profil etiketi gerçek oturum değildir. Aynı tarayıcı verilerine erişimi olan kişi kayıtları okuyabilir/değiştirebilir. İşlem günlüğü değiştirilemez denetim kaydı değildir. Sayfa kaynağında yalnızca kurgusal başlangıç verileri vardır; yerel kayıtlar GitHub'a gönderilmez.

Tarayıcı verilerini silmek kayıtları silebilir; gizli pencere kalıcı depolama için uygun değildir. Aynı tarayıcıda ve aynı site adresinde devam edin. Farklı cihazlar, tarayıcılar, file:// ve HTTP adresleri ayrı kayıt alanları kullanır. Aynı anda birden fazla sekmede düzenleme desteklenmez; son kaydetme diğer sekmedeki değişikliklerin üzerine yazabilir. JSON yedeği kayıtları içerir. İçe aktarma onaydan sonra mevcut verileri değiştirir; bu sürüme ait şema, bağlantılar ve bazı operasyon tutarlılıkları kontrol edilir. Yedekler başka HBYS ürünlerinden aktarma formatı değildir.

Klinik karar, tanı, tedavi/doz önerisi, reçete, laboratuvar cihazı bağlantısı, SGK/MEDULA, e-Nabız veya resmi e-Fatura entegrasyonu yoktur. Tahsilat girişi gerçek ödeme yapmaz. Randevu planı manuel çalışır; vardiya metninden otomatik uygunluk çıkarmaz. Eczane kaydı bir stok takip ekranıdır; reçete işleme veya ilaç güvenlik kontrolü değildir.

Gerçek kullanım için güvenli sunucu/veritabanı, kimlik doğrulama, rol/kurum bazlı erişim, güvenli yedekleme, kalıcı denetim kayıtları, eşzamanlılık, ilgili entegrasyonlar ve kurumun operasyon/güvenlik gereksinimlerine göre ayrıca geliştirme ve doğrulama gerekir.

## Lisans

Bu depoda henüz açık kaynak lisansı tanımlanmamıştır.
