# 🖥️ Sube2.HelloWindowsApp (v2)

Bu proje, C# ve .NET Windows Forms (WinForms) teknolojileri kullanılarak geliştirilmiş çok formlu bir masaüstü uygulamasıdır. İkinci sürüm (`v2`) ile birlikte projeye yeni form yapıları (`frm1`) eklenmiş, mevcut formlar ve kullanıcı etkileşimleri genişletilmiştir.

## 🌟 Özellikler

* **Gelişmiş Çoklu Form Yapısı:** Ana form (`Form1`), yeni eklenen alt/yardımcı form (`frm1`) ve toplama işlemleri için tasarlanmış özel formlar (`frmToplam` / `foormToplam`) arasında geçiş ve etkileşim imkanı.
* **Kullanıcı Dostu Arayüz:** Standart Windows Forms bileşenleri (TextBox, Button, Label vb.) ile oluşturulmuş sade, anlaşılır ve hızlı yanıt veren masaüstü arayüzü.
* **Olay Güdümlü Programlama (Event-Driven):** Buton tıklamaları, form yükleme olayları ve kullanıcı girdilerine dayalı dinamik veri işleme.
---

## 🛠️ Gereksinimler

Projeyi derlemek ve çalıştırmak için sisteminizde aşağıdakilerin kurulu olması gerekmektedir:

* **İşletim Sistemi:** Windows 10 veya Windows 11
* **IDE:** Visual Studio 2022 (".NET masaüstü geliştirme" iş yükü kurulu olmalıdır)
* **Framework:** .NET SDK (Proje `.csproj` dosyasında belirtilen hedef sürüm)

## 🚀 Kurulum ve Çalıştırma

1. **Projeyi İndirin veya Klonlayın:**
   ```bash
   git clone https://github.com/kullanici-adiniz/Sube2.HelloWindowsApp-v2.git
   ```

2. **Çözüm Dosyasını Açın:**
   Klasör içerisindeki `Sube2.HelloWindowsApp.slnx` dosyasına çift tıklayarak projeyi Visual Studio ile açın.

3. **Başlangıç Formunu Kontrol Edin (İsteğe Bağlı):**
   Uygulama ilk açıldığında hangi formun başlayacağını değiştirmek isterseniz `Program.cs` dosyasındaki `Application.Run(new Form1());` satırını açmak istediğiniz form adıyla (`frm1`, `frmToplam` vb.) güncelleyebilirsiniz.

4. **Derleyin ve Çalıştırın:**
   Visual Studio üst menüsünden **Başlat (Start)** butonuna tıklayarak veya klavyeden `F5` tuşuna basarak uygulamayı çalıştırın.

## 🧩 Form Açıklamaları

* **`Program.cs`:** Uygulamanın başlatıldığı ana sınıftır. Görsel stilleri etkinleştirir ve başlangıç formunu ekrana getirir.
* **`Form1`:** Uygulamanın temel ana penceresidir. Diğer formlara yönlendirme ve ana kontrolleri barındırır.
* **`frm1`:** v2 sürümüyle projeye dahil edilen, ek arayüz ve işlem mantığını barındıran Windows Forms penceresidir.
* **`frmToplam` & `foormToplam`:** Kullanıcıdan alınan sayısal değerlerin toplanması ve sonucun ekranda gösterilmesi amacıyla oluşturulmuş hesaplama pencereleridir.
