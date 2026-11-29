# README

##B. Proje Tasarımı: Yüksek Bina Yangınlarında Su Püskürten Drone

##B1. Proje Tanıtımı

Drone türü: Multikopter (ağır yük taşıyabilen 6 veya 8 pervaneli). Havada sabit kalabilmesi ve dar alanda manevra yapabilmesi nedeniyle sabit kanat yerine multikopter seçilmiştir.
Kullanım amacı: Yüksek binalarda, itfaiye merdivenlerinin yetişemediği katlarda çıkan yangınlara havadan su püskürtmek.
Çözdüğü problem: İtfaiye merdivenlerinin yüksekliği sınırlıdır ve itfaiyecilerin yanan binaya girmesi çok tehlikelidir. Bu drone, insan hayatını riske atmadan ulaşılamayan yüksekliğe müdahale imkânı sağlar.
Nasıl çalışır: Drone, yere bağlı bir hortum (tethered sistem) ile yerdeki su kaynağından su alır. Operatör yangın bölgesini belirler, drone oraya uçar, termal kamerayla yangını tespit eder, güvenli mesafede havada sabit durur ve operatör onayından sonra suyu püskürtür.

##B2. MVP Özellikleri

MVP, projenin temel amacını gerçekleştirebilen en küçük çalışan sürümdür. Drone’un ilk sürümünde mutlaka olması gereken 5 temel yetenek:
Drone ne yapabilmeli?	Neden gerekli?	Yazılımsal olarak nasıl gerçekleştirilebilir?

1. Hedef yüksekliğe çıkıp havada sabit kalabilmeli	Püskürtme sırasında oluşan geri tepme ve rüzgâr dronu savurmasın, su doğru noktaya gitsin.	Uçuş kontrolcüsünde konum ve irtifa tutma modu (GPS + barometre verisi kullanan PID kontrol).

2. Yangın noktasını algılayıp hedefe yönelebilmeli	Suyun doğru yere gitmesi ve boşa harcanmaması için.	Termal kamera ile sıcaklık eşiği veya görüntü işleme (OpenCV) ile sıcak bölgeyi bulma.

3. Su püskürtmeyi açıp kapatabilmeli	Suyun kontrollü kullanılması ve gereksiz püskürtmenin önlenmesi.	Uçuş kontrolcüsünden pompa/vana için röle (aç/kapat) komutu gönderme.

4. Canlı görüntüyü operatöre aktarabilmeli	Operatör durumu görsün, püskürtme kararını güvenli şekilde verebilsin.	Video akış protokolü (RTSP / WebRTC) ile yer istasyonuna aktarma.

5. Tehlike durumunda güvenli şekilde geri dönebilmeli	Pil bitince, aşırı ısınınca veya sinyal kopunca drone düşmesin, çevreye zarar vermesin.	Return-to-Launch (RTL) güvenlik ayarı ve pil/sıcaklık sensörü eşik kontrolleri.

##B3. Flowchart

Aşağıdaki adımlar draw.io veya Excalidraw’da akış şeması olarak çizilecektir (oval: başla/bitir, dikdörtgen: işlem, baklava: karar):

1.	Başla → Sistem kontrolü yap.

2.	Karar: Pil, GPS, su deposu ve hortum bağlantısı tamam mı? Hayır ise hata ver ve bitir.

3.	Evet ise kalkış yap ve yangın bölgesine uç.

4.	Termal kamerayla yangını ara.

5.	Karar: Yangın bulundu mu? Hayır ise çevreyi tara ve 4. adıma dön.

6.	Evet ise güvenli mesafede havada sabit kal ve operatör onayı bekle.

7.	Karar: Operatör onayladı mı? Hayır ise bekle.

8.	Evet ise su püskürt.

9.	Karar: Pil, su veya sıcaklık kritik seviyede mi? Evet ise 12. adıma git (eve dön).

10.	Karar: Yangın söndü mü? Hayır ise 8. adıma dön.

11.	Evet ise su püskürtmeyi kapat.

12.	Başlangıç noktasına dön.

13.	İniş yap ve görev raporunu kaydet.

14.	Bitir.


##B4. Pseudocode

Görev başla
Eğer pil %40'tan azsa veya su deposu boşsa veya hortum bağlı değilse:
    "Görev başlatılamaz" yaz ve dur
Değilse:
    Kalkış yap
    Yangın bölgesine git
    Yangın bulunana kadar:
        Termal kamerayla çevreyi tara
    Güvenli mesafede havada sabit kal
    Operatör onayı gelene kadar bekle
    Yangın sürdüğü sürece:
        Eğer pil %25'in altındaysa veya su bittiyse veya dron aşırı ısındıysa:
            Döngüyü bitir
        Değilse:
            Su püskürt
            Termal kamerayla yangını tekrar kontrol et
    Su püskürtmeyi kapat
    Başlangıç noktasına dön
    İniş yap
    Görev raporunu kaydet
Görev bitti

##B5. Sistem ve Veri Akış Diyagramı


Drone’da kullanılacak donanım ve yazılım bileşenleri ile aralarındaki veri akışı:
Kaynak bileşen	Hedef bileşen	Aktarılan veri
GPS + barometre	Uçuş kontrolcüsü	Konum ve irtifa bilgisi
IMU (jiroskop/ivmeölçer)	Uçuş kontrolcüsü	Denge ve eğim verisi
Uçuş kontrolcüsü	Motorlar	Hız ve devir komutları
Termal kamera	Yardımcı bilgisayar (Jetson / Raspberry Pi)	Termal görüntü
Yardımcı bilgisayar	Uçuş kontrolcüsü	Yangın konumu ve hedef bilgisi
Uçuş kontrolcüsü	Pompa / vana	Aç-kapat komutu
Yer su kaynağı	Pompa → Nozul	Hortumla gelen su
Pil ve sıcaklık sensörü	Uçuş kontrolcüsü	Pil seviyesi ve ısı bilgisi
Telsiz / Wi-Fi modülü ⇄ Yer istasyonu	Operatör	Canlı video, komutlar, durum bilgisi

Bu tablo draw.io’da kutular (bileşenler) ve oklar (veri akışı) olarak çizilecek, oklar üzerine aktarılan veri yazılacaktır.


##B6. Sorun ve Çözüm Önerileri


Olası sorun	Nedeni	Sistem üzerindeki etkisi	Çözüm önerisi
1. Su ağırlığı ve geri tepme	Püskürtme kuvveti dronu ters yöne iter, taşınan su ağırlık yapar.	Drone dengesini kaybedebilir, düşebilir.	Suyu yerde tutan hortumlu sistem, ters yönlü iki uçlu nozul, püskürtme gücünü sınırlama.
2. Yüksek ısı ve duman	Yangına yakın uçuş ve yoğun duman.	Elektronik zarar görür, kamera körleşir.	Isı sensörü, güvenli mesafe sınırı, ısıya dayanıklı koruma.
3. Rüzgâr	Bina çevresinde girdap ve ani rüzgâr oluşur.	Drone savrulur, hedef şaşar.	Rüzgâr sınırı aşılırsa görevi iptal etme, irtifa/konum tutmayı güçlendirme.
4. Hortum dolanması	Hortum binaya veya engellere takılır.	Drone çekilir, hareketi kısıtlanır.	Engel algılama sensörü, hortum gerginlik takibi, güvenli rota planı.
5. Sinyal kaybı	Bina, duman veya mesafe nedeniyle bağlantı kopar.	Drone kontrolsüz kalabilir.	Sinyal kesilince suyu kapatıp RTL yapma, görev verisini drone belleğine kaydetme.
