### Yazılım Yapımı 3 Projesi Wiki
Bu wiki dökümanı, YazilimYapimi3 projesi hakkında ayrıntılı bilgiler içermektedir. Projede kullanılan kodların anlatımı, gereksinimler, yapılandırma talimatları ve diğer önemli bilgiler burada bulunmaktadır.

## İçerikler
[Proje Tanımı](https://chat.openai.com/?model=text-davinci-002-render-sha#proje-tanimi)

[Gereksinimler](https://chat.openai.com/?model=text-davinci-002-render-sha#gereksinimler)

[Kurulum](https://chat.openai.com/?model=text-davinci-002-render-sha#kurulum)

[Kullanım](https://chat.openai.com/?model=text-davinci-002-render-sha#kullanim)

[KatContributor'lar](https://chat.openai.com/?model=text-davinci-002-render-sha#katkida-bulunanlar)

[Lisans](https://chat.openai.com/?model=text-davinci-002-render-sha#lisans)

## Proje Tanımı
YazilimYapimi3 projesi, bir kullanıcı kayıt ve giriş sistemi ile bir olay takvimi uygulamasını içermektedir. Kullanıcılar, kayıt formunu doldurarak sisteme kayıt olabilir ve ardından kullanıcı adı ve şifreleriyle sisteme giriş yapabilirler. Giriş yapan kullanıcılar, olay takvimine olaylar ekleyebilir, varolan olayları görüntüleyebilir ve düzenleyebilir. Ayrıca, kullanıcılara hatırlatıcılar sağlanır ve belirlenen tarih ve saatlerde kullanıcıya bildirim gönderilir.

## Gereksinimler
Windows işletim sistemi

Microsoft .NET Framework 4.5 veya üzeri

SQL Server veritabanı sunucusu

Visual Studio IDE (tercihe bağlı)

## Kurulum
Bu projeyi GitHub'dan indirin veya kopyalayın.
Visual Studio IDE'sini açın .
SQL Server veritabanı sunucusunda OgrenciBilgileriVT adında bir veritabanı oluşturun.
Form1.cs, Form2.cs, Form3.cs ve Form4.cs dosyalarında connectionString değişkenine uygun bağlantı dizesini tanımlayın.
Projeyi derleyin ve çalıştırın.
## Kullanım
Uygulama başlatıldığında, kullanıcı kayıt formu (Form1) görüntülenir.
Kayıt formunda gerekli alanları doldurun ve "Kaydet" düğmesine tıklayın.
Başarılı bir kayıt durumunda, bildirim mesajı açılır.
Kullanıcı giriş formunda kullanıcı adı ve şifre alanlarını doldurun ve "Giriş Yap" düğmesine tıklayın.
Başarılı bir giriş durumunda, ana form (Form2) görüntülenir.
Ana formda, tarih seçimi yapmak için takvim aracını kullanın.
Seçilen tarihte bir olay eklemek için "Olay Ekle" düğmesine tıklayın ve gereken bilgileri girin.
Varolan olayları görüntülemek için "Olayları Görüntüle" düğmesine tıklayınca gövde form(Form3)açılır.
Olayları silmek veya güncellemek için ilgili düğmelere tıklayın.
Hatırlatıcı oluşturmak için "Hatırlatıcı Oluştur" düğmesine tıklayın ve gereken bilgileri girin.
## Katkıda Bulunanlar
[Katkıda Bulunan](https://github.com/AzadEk21) - Azad Ekinci
## Lisans
Bu proje [MIT Lisansı](https://opensource.org/licenses/MIT) altında lisanslanmıştır. 