# FotoBaskı Hakkında Kısa Kısa

Fotobaskı projesi için öncelikle bakılması gereken platform socialprintstudio.com adresidir. Bizim süreçlerimizin benzerini işletmektedir. Bizim socialprintstudio'dan ekstra yaptığımız bir iş bayilerimize siparişleri aktarıyor olmamızdır. Bunun sebebi ise FujiFilm firmasının kendisi yerine bayilerine önem ve öncelik tanımasından kaynaklıdır. 

### Kullanılacak Teknolojiler Arasında
1. DigitalOcean
2. Parse For Push Notification
3. Mandrill E-mail Gönderimi
4. Amazon S3 Cloud File Storage
5. İletiMerkezi SMS gönderimi
6. MasterPass

FotoBaskı projesinde 4 çeşit arkaplanı kullanacak kullanıcı tipi bulunacaktır. Bunlar harici kullanıcı tipi müşterilerdir. Müşteriler ise hem mobil hem web üzerinden kullanımlarını yapabilecektir. 

* [FujiFilm Admin](https://github.com/ecuci/fotobaski-api/wiki/FujiFilm-Admin)
* [FujiFilm Normal](https://github.com/ecuci/fotobaski-api/wiki/FujiFilm-User)
* [Bayi Admin](https://github.com/ecuci/fotobaski-api/wiki/Bayi-Admin)
* [Bayi Normal](https://github.com/ecuci/fotobaski-api/wiki/Bayi-Kullan%C4%B1c%C4%B1)


# Sipariş Süreçleri
1. Kargo ile Teslimat
* En uygun basılacak bayiyi sistem belirlenen algoritmaya göre atama yapacak.

2. Bayiden Teslimat
* Seçilen bayiye sipariş gönderilecek. (Bayiye ekstra SMS(İletimerkezi) ve Eposta(Mandril) yoluyla bilgilendirme geçilecektir.)

# En Uygun Bayiyi Bulma Algoritması
Müşterinin sipariş verirken seçmiş olduğu ilçede bayi var mı?
* Evet Var. O zaman sıradaki ilçede bulunan bayiye siparişi ata. (Sipariş tarihi bazında en eskide fotoğraf basmış olan bayi.)
* Hayır Yok. İlçenin bağlı olduğu ildeki sıradaki bayiye siparişi ata.
* Eğer ilçenin bağlı olduğu ilde bir bayi yoksa o zaman merkeze (FujiFilm Normal) gönder.

# Ürün İsimlendirme Standardı
* Ürün tipi 4mm çerçeveli seçilmişse resim adı sonuna özel bir tag ekle "Ör: CV"
* Mat veya Parlak ise resim adı sonuna MT veya PR koy.
* Tüm dosyaları hem indirebilir şekilde hem de .zip'li halde hazırla.

#Sipariş Süreçleri
1. Kargo İle Teslimat
   * Taslak
   * Basım Bekliyor
   * Basımda
   * Kargolandı (Bu aşamada Müşteriye E-posta gönderimi yapılacak.)
2. Bayi İle Teslimat
   * Taslak
   * Basım Bekliyor
   * Basımda
   * Müşteri Teslim Bekliyor (Bu aşamada Müşteriye E-posta gönderimi yapılacak.)
   * Müşteri Teslim Aldı