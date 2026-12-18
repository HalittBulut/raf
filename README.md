# Raf — Windows Masaüstü Düzenleyici

Masaüstündeki dağınıklığı, gerçek klasörlerin birebir görüntüsü olan **raflarla** toplayan bir Windows uygulaması.
Fences'a benzer ama temel farkı şu: raf bir kopya değil, diskteki klasörün kendisidir ve hiçbir dosya kullanıcı onayı olmadan taşınmaz.

> 🔒 Kaynak kod şimdilik kapalı. Bu depo projeyi tanıtmak için var.

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0C54C2)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)

## Özellikler

- **Klasör aynası raflar:** her raf diskteki bir klasörü gösterir. Klasöre dışarıdan eklenen dosya yarım saniye içinde rafta belirir.
- **Alan çizerek raf oluşturma:** masaüstünde bir alan çiz, adını ve klasörünü seç, raf oradadır.
- **Sürükle bırak:** raflar arasında ve Explorer'a taşıma, `Ctrl` ile kopyalama. Aynı ad varsa hiçbir dosyanın üzerine yazılmaz.
- **Odak modu:** o an gereken raflar görünür, gerisi gizlenir. Ders, proje, oyun gibi modlar arasında tek tuşla geçilir; her mod kendi duvar kâğıdını getirir ve seçilen programları açar.
- **Oyunda kenara çekilme:** tam ekran bir oyun açılınca raflar kendiliğinden gizlenir, oyun kapanınca geri gelir.
- **Gruplu pencere geçişi:** Alt+Tab'a alternatif, açık pencereleri moda göre gruplayan ve canlı önizleme gösteren geçiş ekranı.
- **Hızlı önizleme:** rafta bir öğe seçip `Space`'e basınca dosya açılmadan önizlenir.
- **Sağ tık kısayolları:** Explorer'da bir klasöre sağ tıklayıp onu raf olarak açma, rafın boş alanından terminali o klasörde başlatma.
- **Katlama ve önizleme:** raf başlık şeridine katlanabilir, raftaki dosyalar kendi küçük önizlemesiyle görünür.
- **Çoklu ekran desteği:** konumlar fiziksel piksel olarak saklanır, farklı ölçekli ekranlarda raflar doğru yerde açılır.

## Teknik

- C# · WPF · .NET 8, masaüstü katmanı ve pencere yönetimi için Win32 API
- 700'ü aşkın otomatik kontrol; kullanıcının ekranına dokunmadan ayrı bir Windows masaüstünde çalışır
- Aşamalı yol haritası: raflar → odak modu → pencere geçişi → otomatik düzenleme
- Her iş ayrı dalda geliştirilir, ana dala test geçtikten sonra girer

## Durum

Aktif geliştiriliyor. Raflar, odak modu ve pencere geçişi çalışıyor. Sıradaki aşama otomatik düzenleme: uzantı, ad deseni, tarih ve boyut kurallarıyla masaüstündeki öğeleri ait oldukları rafa toplamak. Kural modeli ve sınıflandırıcı hazır, kural ekranı geliştiriliyor.

---

Geliştiren: [Halit Bulut](https://github.com/HalittBulut)
