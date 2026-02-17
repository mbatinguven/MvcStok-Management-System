--MvcStok: Kurumsal Stok Takip ve Yönetim Sistemi--
Bu proje, bir işletmenin stok, ürün, kategori, müşteri ve satış süreçlerini dijital ortamda merkezi olarak yönetmek amacıyla ASP.NET MVC mimarisi kullanılarak geliştirilmiştir. Uygulama, veri tutarlılığı için modern ORM tekniklerini ve kullanıcı dostu bir arayüz tasarımını bir araya getirir.

-Teknik Öne Çıkanlar-
1. Arka Uç (Back-End) Mimarisi
Entity Framework (DB First): Veritabanı işlemleri Entity Framework kullanılarak modernize edilmiş, veritabanı nesneleri C# sınıfları (Entity) olarak modellenmiştir.

LINQ Sorgu Optimizasyonu: Veri listeleme, arama ve filtreleme süreçlerinde LINQ (Language Integrated Query) kullanılarak performanslı sorgular oluşturulmuştur.

Gelişmiş Sayfalama (Pagination): PagedList entegrasyonu ile kategoriler gibi yoğun veri içeren tabloların sayfa bazlı yüklenmesi sağlanarak sunucu yükü minimize edilmiştir.

Dinamik Veri Doğrulama (Validation): Model seviyesinde Data Annotations (Required, StringLength) kullanılarak hatalı veri girişi veritabanına ulaşmadan engellenmektedir.

2. Ön Yüz (Front-End) ve UI/UX
Merkezi Tasarım (Layout): _MainLayout.cshtml yapısı ile menü ve navigasyon gibi bileşenler tek bir merkezden yönetilerek tüm sayfalarda görsel bütünlük sağlanmıştır.

Bootstrap Entegrasyonu: Profesyonel ve modern bir görünüm için Bootstrap (v3.4.1) kütüphanesi kullanılmıştır.

Strongly-Typed Views: Razor View Engine üzerinden modellerle sıkı sıkıya bağlı form yapıları (Html.TextBoxFor, Html.DropDownListFor) kurulmuştur.

İnteraktif Geri Bildirimler: jQuery ve JavaScript kullanılarak işlem onayları (alert) ve dinamik kullanıcı etkileşimleri sağlanmıştır.

-Modüller ve Fonksiyonlar-
Ürün Yönetimi: Ürünlerin marka, stok ve fiyat bilgileriyle yönetilmesi, kategorilerle ilişkili olarak listelenmesi.

Kategori Yönetimi: Ürünlerin gruplandırılması için dinamik kategori ekleme, silme ve güncelleme işlemleri.

Müşteri Yönetimi: Sunucu taraflı arama özelliği ile müşteri kayıtlarının takibi ve güncellenmesi.

Satış Takibi: Ürün ve müşteri ilişkisi üzerinden satış kayıtlarının oluşturulması.

-Proje Yapısı-
Controllers: Uygulamanın iş mantığının ve yönlendirmelerin yapıldığı katman.

Models/Entity: Entity Framework tarafından yönetilen veritabanı modelleri ve context sınıfları.

Views: Kullanıcıya sunulan arayüzlerin (Razor) bulunduğu klasör.

Content & Scripts: CSS, JavaScript ve kütüphane dosyaları.

Not:Bu proje halen geliştirilme aşamasındadır.
