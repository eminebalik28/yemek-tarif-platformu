Nefis Yemek Tarifleri
Proje Kod Dokumantasyonu
Python / Tkinter Masaustu Uygulamasi
1. Genel Bakis
Bu proje, Python programlama dili ve tkinter kutuphanesi kullanilarak gelistirilmis bir masaustu yemek tarifi yonetim uygulamasidir. Kullanicilarin tarif eklemesine, duzenlenmesine, kategoriye gore filtrelemesine ve degerlendirilmesine olanak tanir.

Proje Adi	Nefis Yemek Tarifleri
Programlama Dili	Python 3.x
Arayuz Kutuphanesi	tkinter (standart kutup.)
Veri Saklama	JSON dosyalari
Mimari	MVC benzeri katmanli yapi
Dosya Sayisi	5 Python + 2 JSON

2. Dosya Yapisi
Proje 5 Python dosyasi ve 2 JSON veritabani dosyasindan olusmaktadir:

main.py	Uygulamanin giris noktasi
gui.py	Tum kullanici arayuzu (TarifApp sinifi)
tarif.py	Veri modelleri (Tarif, Malzeme, Kullanici siniflari)
veritabani.py	JSON okuma/yazma ve sorgulama fonksiyonlari
tarifler.json	Tum tariflerin kalici depolandigi JSON dosyasi
kullanicilar.json	Kayitli kullanicilarin depolandigi JSON dosyasi

3. main.py - Giris Noktasi
Uygulamanin calistirildigi ana dosyadir. Gorevi yalnizca tkinter penceresini olusturmak ve TarifApp'i baslatmaktir.

def main():
    root = tk.Tk()
    app = TarifApp(root)
    root.mainloop()

Bu dosya, baslangic mantigini arayuz ve is mantigi dosyalarindan ayirarak temiz bir mimari saglar.

4. tarif.py - Veri Modeli
Uygulamanin veri katmanini olusturan uc sinif bu dosyada tanimlidir.

4.1 Malzeme Sinifi
Bir tarifin malzemelerini temsil eder.

Alanlar:  malzeme_adi (str), miktar (str)
Metodlar:  bilgi_goster(), to_dict(), from_dict() (static)

to_dict() ve from_dict() metodlari, nesnenin JSON'a donusturulmesini ve JSON'dan geri yuklenip Python nesnesine cevirilmesini saglar.

4.2 Tarif Sinifi
Ana varliktir. Her tarif asagidaki bilgileri icerir:

•tarif_id: Otomatik artan benzersiz kimlik numarasi
•tarif_adi, kategori, hazirlama_suresi: Temel tarif bilgileri
•malzemeler: Malzeme nesnelerinden olusan liste
•yapilis: Adim adim yapilis talimatlarinin listesi
•puf_nokta: Tarife ozgu ipucu metni
•degerlendirmeler: (kullanici_adi, puan, yorum) uclu demetlerinden olusan liste

_id_sayaci sinif degiskeni, her yeni Tarif nesnesine otomatik olarak benzersiz bir ID atanmasini saglar. JSON'dan yukleme sirasinda bu sayac guncellenir.

Onemli Metodlar:  
•tarif_ekle(malzeme): Tarihe yeni malzeme ekler
•tarif_guncelle(...): Tarifin temel bilgilerini gunceller
•ortalama_puan(): Tum degerlendirmelerin ortalamasini hesaplar
•bilgi_goster(): Tarifin ozetini metin olarak dondurur

4.3 Kullanici Sinifi
Kayitli kullanicilari temsil eder. Tarif sinifina benzer sekilde otomatik artan ID'ye sahiptir.

Onemli Metod:  tarif_degerlendir(tarif, puan, yorum) — 1-5 arasi puan + yorum ile degerlendirme ekler.

5. veritabani.py - Kalicilik Katmani
Sinif tanimlamaz; saf fonksiyonlardan olusur. Tum JSON okuma/yazma islemleri bu dosyada merkezi olarak yonetilir.

5.1 Tarif Fonksiyonlari
•tarifleri_yukle(): tarifler.json dosyasindan tum tarifleri okur, Tarif nesnelerine donusturur
•tarifleri_kaydet(liste): Tarif listesini JSON formatinda dosyaya yazar
•tarif_bul(liste, id): Verilen ID'ye gore listede tarif arar
•tarif_sil(liste, id): Listeden tarif kaldirir
•kategoriye_gore_filtrele(liste, kategori): Belirli kategorideki tarifleri dondurur

5.2 Kullanici Fonksiyonlari
•kullanicilari_yukle(): kullanicilar.json dosyasindan tum kullanicilari yukler
•kullanicilari_kaydet(liste): Kullanici listesini JSON'a yazar
•kullanici_bul(liste, id): ID'ye gore kullanici arar
•kullanici_sil(liste, id): Kullaniciyi listeden kaldirir

6. gui.py - Kullanici Arayuzu
Uygulamanin en buyuk dosyasidir. TarifApp sinifini icerir ve tum kullanici etkilesimlerini yonetir.

6.1 Renk Paleti ve Sabitler
Arayuz, 'Nefis.com' tarzindan ilham alan sicak bir renk paletiyle tasarlanmistir:

BG_ANA	#FFF8F0 — Sicak krem arkaplan
BG_SIDEBAR	#1A1A2E — Koyu lacivert kenar cubugu
TURUNCU	#FF6B35 — Ana vurgu rengi
SARI	#FFB830 — Altin sarisi aksan
YESIL	#27AE60 — Taze yesil (salata kategorisi)
KIRMIZI	#C0392B — Silme / hata rengi

7 kategori tanimlidir: Corbalar, Ana Yemekler, Salatalar, Tatlilar, Atistirmaliklar, Icecekler, Kahvaltilik. Her kategorinin kendine ozgu emoji ikonu ve rengi vardir.

6.2 Ana Duzen (_arayuz_kur)
Uygulama penceresi uc ana bolumden olusur:

•Ust Banner: Turuncu zemin, logo, uygulama adi ve kullanici giris/cikis alani
•Sol Kenar Cubugu (Sidebar): Koyu lacivert zemin, kategori filtreleme butonlari, yeni tarif ve kullanici yonetimi linkleri
•Sag Icerik Alani: Canvas + Scrollbar ile kaydirilebilir alan, arama cubugu ve tarif kartlari

6.3 Tarif Listesi ve Kartlar
Tarifler 3'lu grid duzende kart seklinde gosterilir. Her kart sunlari icerir:

•Kategoriye gore renkli ince bir ust bant
•Kategori ikonu ve yildiz puani
•Tarif adi (kalin)
•Hazirlama suresi ve malzeme sayisi
•Goruntle, Duzenle ve Sil butonlari

Arama cubuguna yazildikca liste anlık olarak filtreler (trace 'w' ile degisken takibi).

6.4 Tarif Detay Ekrani
Pop-up pencerede tarifin tum detaylari gosterilir:

•Sol panel: Malzeme listesi
•Sag panel: Adim adim yapilis
•Alt panel (tam genislik): Puf nokta (sari vurguyla)
•Degerlendirmeler: Tum kullanici yorumlari ve puanlari
•Giris yapmis kullanicilar 1-5 arasi puan + yorum ekleyebilir

6.5 Tarif Ekleme / Duzenleme Formu
Yeni tarif ve duzenleme islemleri ayni _tarif_form_ekrani() fonksiyonuyla yapilir:

•tarif=None gelirse: Yeni ekleme modu
•Tarif nesnesi gelirse: Duzenleme modu (mevcut veriler forma doldurulur)
•Dinamik malzeme satiri ekleme/silme destegi
•Kaydet butonuna basilinca veriler JSON'a yazilir

6.6 Kullanici Yonetimi
•Giris Yap: Isme gore kullanici arama, aktif kullaniciyi belirleme
•Kayit Ol: Yeni kullanici olusturma, otomatik giris
•Kullanici Yonetimi Paneli: Kullanici listesi, yeni ekleme ve silme
•Cikis Yap: aktif_kullanici degiskenini None yaparak oturumu sonlandirir

7. JSON Dosya Yapisi
7.1 tarifler.json
Her tarif asagidaki alanlarla saklanir:

{
  "tarif_id": 1,
  "tarif_adi": "Menemen",
  "kategori": "Kahvaltilik",
  "hazirlama_suresi": 48,
  "malzemeler": [{"malzeme_adi": "Domates", "miktar": "300 g"}],
  "degerlendirmeler": [["kullanici_adi", 5, "yorum"]],
  "yapilis": ["1. adim...", "2. adim..."],
  "puf_nokta": "Tavaya onceden yag koyun"
}

7.2 kullanicilar.json
{
  "kullanici_id": 8,
  "ad": "selin arslanpencesi"
}

8. Mimari Ozet
Proje MVC (Model-View-Controller) benzeri katmanli bir mimari kullanir:

Model (Veri)	tarif.py — Tarif, Malzeme, Kullanici siniflari
Kalicilik	veritabani.py — JSON okuma/yazma fonksiyonlari
View (Gorunum)	gui.py — Tum tkinter widget'lari ve ekranlar
Controller	gui.py icindeki olay fonksiyonlari
Giris Noktasi	main.py — Pencere olusturma ve baslatis

Bu mimari sayesinde veri modeli (tarif.py) ve kalicilik katmani (veritabani.py) arayuzden bagimsiz test edilebilir ve gelistirilebilir.

9. Gelistirici Notlari
•Parola yoktur; giris yalnizca kullanici adiyla yapilir
•Tum veriler calisma sirasinda bellekte tutulur, degisiklikler aninda JSON'a yazilir
•Tarif ve kullanici ID'leri uygulama yeniden baslatildiginda JSON'dan dogru sekilde devam eder
•Arayuz minimum 900x600 pencere boyutunu destekler, yeniden boyutlandirilabirdir
•Fare tekerlegi ile kaydirma destegi varsayilan olarak tum icerik alanlarina baglidir
