toplantı notları ; 

  * Teklif ekranında müşteri seçimi olacak , N tane makina seçimi olacak , Teklif deki makina dan gelen fiyatlar
değiştirilebilecek 
  * Teklif dili olacak , tükçe ingilize gibi, müşteri ve üründen gelemeyecek, teklif ön yazısı türkçe ingilizce gibi farklı diller de girilebilecek , 
  * Teklifin döviz tipi değişebilecek, ekranda fiyatlarda bir değişim yapmayacak 

  * Mail template formatları olacak seçimle mail atacak , gönderilen maile teklif dosyası pdf linki olarak eklenenecek, mail body kısmı template den gelebilir ! 
 
 * Belirli mail gruplarına mail atabilecek teklif harici, gruplardaki lerin listesini sql ile ramiz belirleyecek 
   bu gruplara  elindeki sitok listesi maila atacak , ( atılan örnek ön yüzde yada maillerde var!)

* Mevcut yapı 10 dile kadar destekliyormus. bizde ona uygun kodlama yapıcaz

* Teklif de müşteri logos/ resim yok. müşteri deki resim gelir diye düşünülmüştü ama son durumda teklif çıktısında müşteri nin logosu yok . ürün resimleri olabilir (gelen mail örneklere bakılmalı)

* Bazen elindeki stoklar yerine tek bir makina için müşterine mail atabilir . gruplar yine sql ile ramizden gelecek 

* Rapor umuz müşteri- ürün- teklif ilişkisini raporlamalı


* Müşteri kartına tab lar geliyor , hangi ürünler teklif edilmiş tabı , hangi teklif gönderilmiş tabı, (3. tab net yazılmamıs notlara; hangi iletişimler olablir, atılan mailler gibi, en son hangi teklifleri iletmiş )
   3.tab , ön yüzden girilen Makina satın alamk istiyorum formları

* (teklif tipi bir statü ile gönderilen mailleride teklif yaparsak daha iyi olabilir, öö: not değerlendirme)

* Mail atan api servisi veren firmalar bakılacak, gitmeyen mailleri okumak , okunmayan mailleri işretlemek amac 

* Mail atarken mail içeri resim olacak text yok (yukarda text olarak yazdım). resmi ajans hazırlıyor. (e-bülten gruna mail)

* Teklif iletilenler yada mail atılanlara hatırlatma maili , bir buton ile

* Makina sayfasında yeni tab geliyor, teklifler , hangi tekliflerde kullanılmıs (amac elde kalan makina için söylenen fiyatalara bakarak yeni fiyat belirleme)

