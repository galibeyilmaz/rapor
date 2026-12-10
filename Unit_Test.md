# 1. Unit Test (Birim Testi) Nedir?
Unit Test, yazılımın en küçük bağımsız parçalarının (genellikle metotların veya fonksiyonların) beklenen şekilde çalışıp çalışmadığını kontrol eden test türüdür.

Bir fonksiyonun belirli bir girdi karşısında doğru çıktıyı üretip üretmediği test edilir.

Örnek:

Bir otel rezervasyon sisteminde oda fiyatını hesaplayan bir metot olduğunu düşünelim.
public double calculatePrice(double price, int nights) {
    return price * nights;
}


Bu metodun doğru çalışıp çalışmadığını test edebiliriz:
@Test
void testCalculatePrice() {
    assertEquals(3000, calculatePrice(1000, 3));
}


Burada 1000 TL değerindeki bir odanın 3 gecelik toplam fiyatının 3000 TL olması beklenir.

Unit Test'in amaçları:
- Fonksiyonların doğru çalışmasını kontrol etmek.
- Hataları erken tespit etmek.
- Kod değişikliklerinden sonra mevcut işlevlerin korunmasını sağlamak.
- Hataların hangi küçük bileşenden kaynaklandığını kolayca bulmak.

# 2. Integration Test vs. E2E Test
Bu iki test türü, yazılımın farklı seviyelerde doğru çalışıp çalışmadığını kontrol eder.
Integration Testing (Entegrasyon Testi)
Integration Test, birden fazla bileşenin veya modülün birlikte doğru çalışıp çalışmadığını kontrol eder.

Tek tek doğru çalışan modüllerin bir araya geldiğinde de doğru sonuç üretip üretmediği incelenir.

Örnek:

Bir otel rezervasyon sisteminde:
- Rezervasyon modülü,
- Ödeme modülü,
- Veritabanı modülü
birlikte test edilir.

Amaç, rezervasyon oluşturulduğunda ödemenin doğru işlenmesi ve bilgilerin veritabanına kaydedilmesidir.
End-to-End (E2E) Testing
E2E Testing, bir uygulamanın başlangıçtan son kullanıcıya kadar olan bütün iş akışını test eder.

Sistemin gerçek kullanım senaryolarında doğru çalışıp çalışmadığı kontrol edilir.

Örnek:

Bir kullanıcının otel rezervasyonu yaptığını düşünelim:
1. Kullanıcı sisteme giriş yapar.
2. Otel ve oda seçer.
3. Rezervasyon tarihlerini belirler.
4. Ödeme işlemini gerçekleştirir.
5. Rezervasyon onayı alır.
Bu işlemlerin tamamının baştan sona doğru çalışması test edilir.
Integration vs. E2E Karşılaştırması
Özellik	Integration Test	E2E Test
Amaç	Modüllerin birlikte çalışmasını test etmek	Tüm kullanıcı iş akışını test etmek
Kapsam	Birden fazla bileşen	Uygulamanın tamamına yakın bir akış
Odak noktası	Modüller arası iletişim	Kullanıcı deneyimi ve sistem davranışı
Hata tespiti	Entegrasyon problemleri	Uçtan uca iş akışı problemleri
Çalışma hızı	Genellikle daha hızlı	Genellikle daha yavaş

# 3. Mocking Neden Kullanılır?
Mocking, test sırasında gerçek nesnelerin veya dış sistemlerin yerine kontrollü sahte nesneler (Mock Objects) kullanılmasıdır.

Böylece test edilen kodun başka sistemlere bağımlı olmadan kontrol edilmesi sağlanır.

Örnek:

Bir otel rezervasyon sisteminde ödeme işleminin başarılı olup olmadığını test etmek istediğimizi düşünelim.

Gerçek bir ödeme sistemi kullanmak yerine sahte bir ödeme servisi oluşturabiliriz.
@Mock
PaymentService paymentService;

@Test
void testReservationPayment() {
    when(paymentService.pay(1000))
        .thenReturn(true);

    assertTrue(paymentService.pay(1000));
}


Bu örnekte gerçek bir ödeme yapılmaz. Mock nesnesi, ödeme işleminin başarılı olduğunu varsayarak testin kontrollü şekilde çalışmasını sağlar.

Mocking kullanım amaçları:
- Harici sistemlere bağımlılığı azaltmak.
- Gerçek API veya veritabanı kullanmadan test yapmak.
- Test sonuçlarını kontrol edilebilir hale getirmek.
- Testlerin daha hızlı çalışmasını sağlamak.
- Hata durumlarını simüle edebilmek.
Örneğin ödeme servisinin başarısız olduğu veya bağlantının kesildiği durumları gerçek bir ödeme işlemi gerçekleştirmeden test edebiliriz.

# 4. Test Türlerinin Karşılaştırılması
Test türü	Ne test eder?	Örnek
Unit Test	Tek bir metot veya fonksiyon	Fiyat hesaplama
Integration Test	Birlikte çalışan modüller	Rezervasyon ve ödeme bağlantısı
E2E Test	Baştan sona kullanıcı akışı	Otel rezervasyonu oluşturma
Mocking	Bağımlılıkların kontrollü taklit edilmesi	Sahte ödeme servisi


