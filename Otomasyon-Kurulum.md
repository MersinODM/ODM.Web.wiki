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

4. Aşama: Veritabanı Bilgileri

.Env dosyası içerisinde bulunan aşağıdaki alanlara mysql kullanıcı ve veritabanı bilgilerini yazmalısınız.
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

5. Aşama: Veritabanını içeri aktarma işlemini yapıyoruz.
https://github.com/electropsycho/ODM.Web/releases

6. Aşama: Settings tablosu
![](https://resimag.com/p1/61d5b6de448.jpeg)
7. Aşama: institutions tablosu
![](https://resimag.com/p1/ee1a017c9a3.jpeg)
Bu tabloya kurumlarımızı ekleyeceğiz. Bunun için grupta paylaşılan excel dosyası formatına göre kurumlarınızı yazın. (İl mem istatistik biriminden toplu liste alınabilir. ) Elinizde tablo olması dahi excelde aşağıdaki alanlara göre tabloyu oluşturabilirsiniz.

![](https://resimag.com/p1/ba7c4ff5a8d.jpeg)

Excel tablomuzda kurum kodu = id, unit_id=bağlı olunan genel müdürlüğü ifade eder. Unit_id ler için aşağıdaki tabloyu kullanabilirsiniz.

![](https://resimag.com/p1/02f1400c78e.jpeg)

Excel belgenizdeki verileri csv formatına çevirerek veritabanına yükleyerek kurum ekleme işlemini tamamlıyoruz.

8. Aşama: Sisteme giriş yapma : İlk kurulum kullanıcı adı: admin@odm.meb.gov.tr Şifre: Odm.1234 şeklinde olacaktır lütfen bunları değiştirmeyi unutmayınız.

9. Genel Bilgiler:
Sistemde şu an kullanılan 3 tane kullanıcı rolü vardır.
a- Yönetici : ÖDM Birim çalışanlarının kullanacağı rol
b- Öğretmen: Soru yazarlarının kullanacağı rol
c- Üst komisyon: Soru değerlendirmelerini yapacak öğretmenler rolü
• Öğretmenler sisteme üye olmak için Yeni kayıt talebi oluştur bölümünü kullanacaklar.
![](https://resimag.com/p1/f9d008e5f63.jpeg)
![](https://resimag.com/p1/a87b7084fee.jpeg)

Bu formu doldurup kayıt talebi oluşturulduktan sonra öğretmenin epostasını kayıt talebinin alındığına ve onaya düştüğünü belirten bilgilendirme epostası sistem tarafından gönderilir ve yöneticilerin hesanına kayıt talebi düşer. Kullanıcı yönetimi bölümünden yöneticiler gelen kayıt taleplerini onayladıkları zaman öğretmene şifre oluşturma bağlantısı bulunan yeni bir eposta sistem tarafından gönderilir. Öğretmen epostadaki ilgili bağlantıya tıklayarak kendi şifresini oluşturur.
*  Sistemde kazanımlar yüklü haldedir ve her öğretmene kendi branşına ait kazanımlar listelenir.
* Sisteme sorular pdf formatında yüklenebilir ve dosya boyutu 1.2 MB den fazla olamaz.
*  Sisteme yüklenen sorulara yönetici tarafından en az 2 tane değerlendirici ataması yapılır.
*  Değerlendirici öğretmenler 1-5 arası puanlama yaparlar.
*  Soru puanı 3,5 ve üzerinde ise soru direk havuza düşer. 3 puan aldıysa revizyon yapılması gereken sorudur, değerlendirici öğretmenler neden revizyon gerekliyse sebeplerini ilgili kutulara yazarlar, soru sahibi değişikliklerini yaparak soruyu yeniden yükleyebilir. Daha düşük puanlı sorular ise kullanılamaz olarak kaydedilir.
*  Soru sahibi yazdığı soruda hata farkederse soru silme talebi gönderebilir. Bu talep yönetici ekranında soru yönetimi-soru silme istekleri bölümünden takip edilebilir.
Soruları değerlendirici öğretmene atadıktan sonra bu işlemin geri dönüşü otomasyon üzerinden yoktur ancak veritabanından ilgili kayıtları silerek değiştirerek düzeltebilirsiniz. Bu yüzden yaşadığımız tecrübelere göre tavsiyem değerlendirici öğretmen ataması yaparken aktif olarak çalışan öğretmenlerinize bu yetkiyi verin ve mümkünse soru atamadan önce kendilerini bilgilendirin.
