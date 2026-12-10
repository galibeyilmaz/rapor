# Concurrency & Parallel Programming (Eşzamanlılık ve Paralel Programlama)
Concurrency ve Parallel Programming, modern yazılım sistemlerinde birden fazla işlemin verimli şekilde yürütülmesini sağlayan programlama yaklaşımlarıdır.

Özellikle çok çekirdekli işlemcilere (Multi-Core CPU) sahip sistemlerde performansı artırmak, kaynakları verimli kullanmak ve aynı anda gerçekleşen işlemleri güvenli şekilde yönetmek için kullanılır.

Bu kavramlar; web sunucuları, bankacılık sistemleri, oyunlar, mobil uygulamalar ve veri işleme sistemlerinde önemli bir yere sahiptir.
# 1. Concurrency vs Parallelism
Bu iki kavram birbiriyle ilişkili olsa da aynı anlama gelmez.
Concurrency (Eşzamanlılık)
Concurrency, birden fazla görevin aynı zaman aralığında ilerlemesini sağlayan programlama yaklaşımıdır.

İşlemler gerçekten aynı anda çalışmak zorunda değildir. İşlemci, görevler arasında hızlı geçiş yaparak birden fazla işlemin ilerlemesini sağlayabilir.

Örnek:

Bir otel rezervasyon sisteminde:
- Bir kullanıcı rezervasyon oluşturur.
- Başka bir kullanıcı otel bilgilerini görüntüler.
- Bir başka kullanıcı ödeme işlemi gerçekleştirir.
Sistem bu görevlerin ilerlemesini eşzamanlı şekilde yönetebilir.
Parallelism (Paralel Programlama)
Parallelism, birden fazla işlemin gerçekten aynı anda, farklı işlemci çekirdeklerinde veya işlem birimlerinde yürütülmesidir.

Bu yaklaşım özellikle büyük ve yoğun hesaplama gerektiren işlemlerin daha hızlı tamamlanmasına yardımcı olabilir.

Örnek:
Büyük bir veri kümesinin dört parçaya ayrıldığını düşünelim. Dört farklı işlemci çekirdeği bu parçaları aynı anda işler.
Böylece toplam işlem süresi azaltılabilir.

Önemli: Concurrency birden fazla görevin nasıl yönetildiğiyle, Parallelism ise işlemlerin gerçekten aynı anda yürütülmesiyle ilgilidir.

# 2. Race Condition Nedir?
Race Condition, birden fazla thread'in (iş parçacığının) aynı paylaşılan veriye eşzamanlı olarak erişmesi ve işlemlerin sonucunun çalışma sırasına bağlı olarak değişmesi durumudur.

Özellikle birden fazla thread aynı veriyi değiştirmeye çalıştığında beklenmeyen sonuçlar ortaya çıkabilir.
Örnek: Banka Hesabı
Bir banka hesabında 1.000 TL bulunduğunu düşünelim.

Aynı anda iki farklı işlem gerçekleştiriliyor:
- Thread A: 200 TL çekmek istiyor.
- Thread B: 300 TL çekmek istiyor.
Her iki thread de başlangıç bakiyesini 1.000 TL olarak okuyabilir.

İşlemler uygun şekilde senkronize edilmezse iki thread de kendi hesaplamasını yapıp bakiyeyi ayrı ayrı güncelleyebilir.

Sonuç olarak beklenen 500 TL yerine 700 TL gibi hatalı bir bakiye ortaya çıkabilir.
Race Condition örneği
Başlangıç bakiyesi: 1.000 TL

Thread A bakiyeyi 1.000 TL okur.

Thread B bakiyeyi 1.000 TL okur.

Thread A: 1.000 - 200 = 800 TL

Thread B: 1.000 - 300 = 700 TL

Son yazan değer: 700 TL

Beklenen doğru sonuç: 500 TL

İşlemler sırayla ve güvenli şekilde gerçekleştirildiğinde bakiye doğru güncellenir.

Race Condition Nasıl Önlenir?
- Lock kullanmak.
- Mutex kullanmak.
- Semaphore kullanmak.
- Paylaşılan verilere erişimi kontrol etmek.
- Thread-safe veri yapılarından yararlanmak.

# 3. Mutex, Semaphore ve Lock Kavramları
Bu kavramlar, birden fazla thread'in ortak kaynaklara erişimini kontrol etmek için kullanılan synchronization (senkronizasyon) mekanizmalarıdır.
A. Lock (Kilit)
Lock, birden fazla thread'in aynı kaynağa kontrolsüz şekilde erişmesini önlemek amacıyla kullanılan genel bir kilitleme mekanizmasıdır.
Bir thread kilidi aldığında, diğer thread'ler kilit serbest bırakılana kadar ilgili kritik bölüme erişemez.

Örnek:
Bir otel rezervasyon sisteminde aynı odanın iki farklı kullanıcı tarafından aynı anda rezerve edilmesini engellemek için oda rezervasyon işlemi sırasında lock kullanılabilir.

Java örneği:
public synchronized void reserveRoom() {
    // Critical Section
    System.out.println("Room reserved");
}

Burada synchronized, aynı nesnenin ilgili metoduna eşzamanlı erişimi sınırlar.
B. Mutex (Mutual Exclusion)
Mutex, aynı anda yalnızca bir thread'in belirli bir kritik bölgeye erişmesine izin veren kilitleme mekanizmasıdır.
Bir thread mutex'i aldığında diğer thread'ler mutex serbest bırakılana kadar bekler.

Kullanım amacı:
- Paylaşılan verileri korumak.
- Race Condition oluşmasını önlemek.
- Kritik bölgelere erişimi sıraya koymak.
Örnek: Bir banka hesabının bakiyesini güncelleyen işlemlerin aynı anda çalışmasını engellemek.
# C. Semaphore (Semafor)
Semaphore, aynı anda birden fazla thread'in belirli bir kaynağa erişmesine izin verebilen bir senkronizasyon mekanizmasıdır.

Mutex'ten farklı olarak, bir kaynağa aynı anda kaç thread'in erişebileceğini sınırlayabilir.
Örnek:
Bir otelin 3 adet ortak işlem kaynağı olduğunu düşünelim.

Semaphore değeri 3 olarak ayarlanırsa aynı anda en fazla 3 thread bu kaynakları kullanabilir. Dördüncü thread ise bir kaynak serbest kalana kadar bekler.
Mutex vs Semaphore vs Lock
Kavram	Temel amacı	Kullanım örneği
Lock	Kaynağa erişimi kilitlemek	Paylaşılan dosyayı korumak
Mutex	Aynı anda tek thread'e erişim izni vermek	Banka bakiyesi güncellemek
Semaphore	Eşzamanlı erişim sayısını sınırlamak	3 bağlantılık bağlantı havuzu

Önemli ayrım: Mutex ve Lock kavramları bazı programlama dillerinde birbirine çok yakın anlamda kullanılır. Mutex genellikle karşılıklı dışlama amacı taşırken Lock daha genel bir kilitleme mekanizmasıdır. Semaphore ise aynı anda birden fazla thread'e izin verebilir.

# 4. Junior Developer vs Professional Developer Çıkarımı
Junior yaklaşımı	Profesyonel yaklaşım
Kodun tek başına doğru çalışmasına odaklanır.	Çoklu thread ortamındaki davranışını da düşünür.
Paylaşılan verileri kontrolsüz kullanabilir.	Shared Resource erişimini senkronize eder.
Race Condition problemini gözden kaçırabilir.	Race Condition risklerini önceden belirler.
Performans için her işlemi paralel çalıştırmaya çalışabilir.	Paralelliğin gerçekten gerekli olup olmadığını değerlendirir.
Thread'lerin kaynak kullanımını göz ardı edebilir.	Lock, Mutex ve Semaphore gibi mekanizmaları doğru yerde kullanır.

# Kazanım
Concurrency ve Parallel Programming, modern yazılım sistemlerinin performansını ve kaynak kullanımını iyileştirmek için önemli programlama yaklaşımlarıdır.
Concurrency birden fazla görevin ilerlemesini yönetirken Parallelism bu görevlerin gerçekten aynı anda yürütülmesini sağlar.
Ancak birden fazla thread'in aynı veriye erişmesi Race Condition gibi güvenlik ve veri tutarlılığı problemlerine yol açabilir. Lock, Mutex ve Semaphore gibi mekanizmalar bu problemlerin önlenmesine yardımcı olur.
