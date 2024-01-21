Matplotlib Nedir?

Matplotlib; veri görselleştirmesinde kullandığımız temel python kütüphanesidir. 2 ve 3 boyutlu çizimler yapmamızı sağlar. Matplotlib genelde 2 boyutlu çizimlerde kullanılırken, 3 boyutlu çizimlerde başka kütüphanelerden yararlanılır.

Onu import **matplotlib.pyplot as plt** çağırabilirsin

1.Temel Görselleştirme ve Genel Komutlar

1.1.Görselleştirmede Genel Komutlar

Daha önceki derslerde belittiğim gibi kütüphaneleri yüklerken çeşitli kalıplaşmış kısaltmalar kullanılır. plt kısaltması da matplotlib kütüphanesinin kısaltması olarak kullanılır. Grafikler bu komut ile çizilir.

plt.plot(): Grafiğin ana komutunu oluşturur.Bu komutun içine ilk önce x ekseni,sonrasında y ekseni yazılır. Grafikteki temel bazı değişkenleri değiştirmek istersek ilgili kodu buraya yazmamız gerekir. Örneğin grafiğin rengi, çizgi kalınlığı, aralıklar vs.

figsize=Grafiğin boyutunu belirler.f=plt.figure(figsize=(8,6)) şeklinde yaygın olarak kullanılır. Farklı kullanımları da mevcuttur. Parantez içindeki ilk yazılan değer grafiğin eni, ikincisi boyudur.

plt.xlabel(): x ekseninin başlığını oluşturur.

plt.ylabel(): y ekseninin başlığını oluşturur.

plt.title(): Grafiğin başlığını oluşturur.

plt.show(): Grafiği çizdirmemize yarar. Bu kodu yazmazsak grafik çizilir fakat bazen ekranda görülmeyebilir.





