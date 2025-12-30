MySplit Rastgele Sayı Üreteci (PRNG) Teknik Analiz Raporu
Bu rapor, 64-bit durum yapısına sahip MySplit tabanlı deterministik bir yalancı rastgele sayı üretecinin (PRNG) tasarımını, matematiksel temellerini ve performans analizini incelemektedir.

1. Giriş ve Problem Tanımı
Rastgele sayı üretimi; simülasyonlar, oyun geliştirme, veri örnekleme ve algoritmik deneyler gibi modern bilgisayar bilimlerinin pek çok alanında kritik bir rol oynar. Bu çalışmanın temel hedefi, deterministik bir yapıya sahip, yüksek performanslı bir PRNG olan MySplit algoritmasını tanımlamak ve referans bir uygulamasını sunmaktır.
Deterministik PRNG sistemleri, aynı başlangıç değeri (tohum/seed) kullanıldığında her zaman aynı sayı dizisini üretir; bu özellik deneylerin tekrarlanabilirliği açısından büyük avantaj sağlar.
2. Tasarım Şartnamesi ve Karmaşıklık
Algoritmanın teknik karakteristikleri aşağıda özetlenmiştir:
Parametre	Değer / Özellik
Algoritma Tipi	Yalancı Rastgele Sayı Üreteci (PRNG) 5
Durum (State)	64-bit Tamsayı 6
Tohum (Seed)	64-bit Tamsayı (Kullanıcı Girdisi) 7
Teorik Periyot	$2^{64}$ 8
Zaman Karmaşıklığı	$O(1)$ (Sabit süreli işlemler) 9
Bellek Karmaşıklığı	$O(1)$ (Tekil 64-bit durum) 10
3. Algoritma Tanımı ve Matematiksel Model
MySplit algoritması iki ana aşamadan oluşur: Durum güncelleme ve karıştırma (mixing)1111. Karıştırma işlemi, durum içindeki bitlerin çıktıya daha homojen dağılmasını (diffusion) sağlar12.
3.1. Durum Güncelleme
Her adımda durum ($s$), sabit bir $\gamma$ değeri kadar artırılır131313:
$$s_{i+1} = (s_i + 0x9E3779B97F4A7C15) \pmod{2^{64}}$$
14
3.2. Karıştırma ve Çıktı Üretimi
Güncellenen durum, aşağıdaki bit düzeyinde işlemlerden geçirilerek çıktı ($x_i$) elde edilir15:
1.	$z = s_{i+1}$ 16
2.	$z = (z \oplus (z \gg 30)) \times 0xBF58476D1CE4E5B9$ 17
3.	$z = (z \oplus (z \gg 27)) \times 0x94D049BB133111EB$ 18
4.	$x_i = z \oplus (z \gg 31)$ 19
4. Python Uygulaması ve Örnek Çıktılar
Algoritmanın Python dilindeki referans uygulaması, modülo yanlılığını gidermek için rejection sampling yöntemini içermektedir20.
class MysplitRNG:
    """Deterministik PRNG (Kripto-güvenli değildir)."""
    MASK64 = (1 << 64) - 1

    def __init__(self, seed: int):
        self.state = seed & self.MASK64 [cite: 40, 41]

    def next_u64(self) -> int:
        # Durum güncelleme ve karıştırma işlemleri [cite: 44, 47]
        self.state = (self.state + 0x9E3779B97F4A7C15) & self.MASK64 [cite: 45]
        z = self.state [cite: 47]
        z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9 & self.MASK64 [cite: 48]
        z = (z ^ (z >> 27)) * 0x94D049BB133111EB & self.MASK64 [cite: 49]
        return z ^ (z >> 31) [cite: 51]
Seed = 20251230 için ilk 3 çıktı: 21
1.	0xab98432cfeea66b6 (12364706637480093366) 22
2.	0xff855eb863ca1516 (18412226797615322390) 23
3.	0x1cc977691b7edd4a (2074320396697394506) 24
5. İstatistiksel Analiz ve Gözlemler
Algoritmanın rastgelelik kalitesini ölçmek amacıyla $N=50.000$ örneklem üzerinde testler yapılmıştır252525.
•	Dağılım Testi ($x \pmod{10}$): Her sınıf için beklenen frekans ~5000 iken, ölçülen değerler bu sınıra oldukça yakındır (Örn: Sınıf 0: 5191, Sınıf 9: 4937)26.
•	Bit Dengesi: Üretilen 64-bit sayılardaki "1" bitlerinin ortalaması 32.02374 olarak hesaplanmıştır (Beklenen ideal değer: 32)27. Bu sonuç, bitlerin dengeli bir dağılım sergilediğini doğrular28.
6. Güvenlik ve Kullanım Sınırları
MySplit, yüksek performanslı bir algoritma olmasına rağmen kriptografik olarak güvenli değildir29292929.
Dikkat: Tahmin edilebilir yapısı nedeniyle parola üretimi, şifreleme anahtarları veya oturum token'ları gibi güvenlik kritik alanlarda asla kullanılmamalıdır30303030.
Uygun Kullanım Alanları: Simülasyonlar, test verisi oluşturma ve oyun içi mekanikler31.
________________________________________
Hazırlayan: Kübra DEMİRGÜÇ 
Ders: Bilgi Sistemleri Güvenliği / 3-A 

