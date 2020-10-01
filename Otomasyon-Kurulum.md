ODM.Web yardım sayfasına hoşgeldiniz!

Otomasyon kurulum aşamaları

1. Aşama : MEB Bilgi İşlemden 2 klasöre yazma, silme ve klasör oluşturma izinleri almamız gerekmekte. Kurumsal eposta adresinizden veya il bilgi işlem aracılığıyla internet@meb.gov.tr'den talebi yapmalısınız. 
İzin alınması gereken klasörler:
otomasyon/storage klasörü ve tüm alt klasörleri
otomasyon/bootstrap/cache klasörü

2. Aşama : Google iki adımlı doğrulamayı aktif hale getirip, uygulama şifresi oluşturmalısınız. 
![](https://resimag.com/p1/83717db6f0f.jpeg)

iki adımlı doğrulama aktif olacak ve uygulama şifreleri bölümünden uygulama şifre oluşturulacak.
![](https://resimag.com/p1/eb725204967.jpeg)

Uygulama şifresi oluştururken Uygulama seçiniz bölümünde diğeri seçip uygulama adını girmelisiniz. Ör: ODM.Web
![](https://resimag.com/p1/9061a248c89.jpeg)

Burada size verilen şifreyi otomasyon dizinindeki .env dosyasında mail password yazan yere eklemeniz gerekiyor. Bu şifre sistem üyelik kaydı talebi ve şifre oluşturma bağlantıları için gerekli e-postaları kullanıcıya gönderecektir.

3. Aşama: Google captcha ayarları
https://www.google.com/recaptcha/intro/v3.html adresinden admin console girerek captcha oluşturuyoruz.
![](https://resimag.com/p1/afd8373c608.jpeg)

Burada yine size verilen captcha keylerini otomasyon veritabanı settings tablosuna yazmanız gerekiyor.