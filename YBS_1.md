YÖNETİM BİLİŞİM SİSTEMLERİ
8. Yazılım - 1
8. Yazılım - 1



Birlikte Düşünelim
 
1.      Yazılım ile işletmelerdeki üretkenlik arasındaki ilişkiyi açıklayınız.

2.      API’ ler sabit diske dosya kaydetmek maksadıyla kullanılabilir mi?

3.      Nesneye dayalı programlama dillerinin en önemli katkıları nelerdir?

4.      Görsel bir programlama dili kullanarak MS Windows işletim sistemi için yazılım geliştiren bir programcı API kullanır mı? Eğer kullanmazsa programda yer alan pencereler, düğmeler ve liste kutuları gibi görsel öğeler nasıl oluşur?

5.      HTML kodları derleyici veya yorumlayıcıya ihtiyaç duyarlar mı?

6.      Farklı işletim sistemlerine aynı Java sanal makinesi kurulabilir mi?

 

 


Başlamadan Önce
 
Bir enformasyon sisteminden bahsedildiğinde akla gelmesi gereken ilk bileşen şüphesiz ki yazılımdır. Zira enformasyonun işletmenin ihtiyaçlarına uygun olarak üretilmesini sağlayan yazılımdır. Öyle ki çoğu zaman donanım ihmal edilir. Oysa yazılımın performansı için donanımın da büyük önemi olduğuna değinilmişti. Dolayısıyla önce yazılım geliştirilmeli ve buna uygun donanım daha sonra temin edilmesi gerekir. Ancak gerçek hayatta genellikle tam tersi olduğundan burada da önce donanım ve ardından yazılım ele alınmıştır. Bu bölümde programlama dilleri ve yazılım geliştirme araçları ele alınacaktır. Programlama dillerinin evrimi ve türleri incelenecektir. Günümüzde artık oldukça yaygın hale gelen görsel programlama, nesneye dayalı programlama ve son olarak çok önemli bir noktaya gelmiş olan Web programlama ve tasarımı bu bölümde incelenecek konulardandır.

 

 

Giriş
Daha önceki kısımlarda da değinildiği gibi günümüz işletmelerinde üretkenlik rekabet açısından son derece önemli hale gelmiştir. Öyle ki bir işletmenin hayatta kalabilmesi için olmazsa olmazlardan bir tanesidir. Hatırlanacağı gibi üretkenlik daha az çalışanla daha fazla işin yapılabilmesidir. Kuşkusuz ki kazma-kürek kullanarak çalışan onlarca işçinin yapacağı işi, iş makinesi kullanan bir operatör tek başına yapabilmektedir. Görüldüğü gibi bir işin daha az çalışanla yapılabilmesi için destek araçlarının çok önemli katkısı bulunmaktadır. Buna göre işletmelerde üretkenlik için gereken en önemli araç yazılımdır. Hatırlanacağı gibi üçüncü kısımda da işletmeler açısından yazılımın önemi vurgulanmıştı.

Yazılım ile program birbirine sıklıkla karıştırılmaktadır. Oysa yazılım, programı kapsamaktadır. Başka bir ifadeyle her programın bir amacı vardır ve bunlar bir araya gelerek yazılımın amacına hizmet ederler. Bu sebeple yazılım için sistem, program için de alt-sistem benzetmesi hiç yanlış olmayacaktır. Yazılım, bilgisayara verilen program ve talimatlardan oluşur. Söz konusu program ve talimatlar, bilgisayarın bordro işlemesini, stok takibi yapmasını vb. sağlar [Gökçen-2005]. Başka bir ifadeyle kullanıcının çok daha az komutla, pek çok işlevi yapmasını sağlar. Söz konusu komut fareyle bir düğmenin tıklanması veya klavyeyle emirlerin yazılması gibi çeşitlilikler gösterir. Özet olarak bilgisayarın temelde iki karardan birisini verebildiğine daha önce değinilmişti. Bu kararlar evet/hayır veya doğru/yanlış gibi düşünülebilir. Aslında bu durum bilindiği gibi bir devreden akım geçmesi ya da geçmemesi halidir. İlk bilgisayarlarda yazılım geliştirme, devrelerin yan yana getirilerek tasarlanması biçimindeydi. Başka bir ifadeyle donanım tasarımından ibaretti [bkz. Oz-2006]. Bu kuşkusuz ki yapılması çok daha zor ve esnek olmayan bir durumu ortaya çıkarmaktaydı. Günümüzde ise yazılım geliştirme, komutların arka arkaya yazılması biçiminde algılanabilir. Özündeyse birler ve sıfırlar vardır. Fakat hiç bir programcı bu şekilde yazılım geliştirmez. Onun yerine programlama dilleri kullanılır.

8.1. Programlama Dilleri ve Yazılım Geliştirme Araçları
Yazılım geliştirme süreci programlama olarak adlandırılır. Daha önce kısaca değinildiği gibi aslında programlamanın tek yolu bir ve sıfırlardan oluşan bir lisan kullanmaktır. Başka bir ifadeyle bilgisayara komutlar bit’ lerden oluşan diziler biçiminde verilmektedir. İşte bilgisayarın anladığı bu tek dile makine dili denilir. Kolayca tahmin edilebileceği gibi öğrenmesi ve yazılım geliştirilmesi böyle bir dilde son derece zordur. Günümüzde bu dili kullanan neredeyse hiçbir programcının kalmadığını söylemek yanlış olmayacaktır. Bu dil doğrudan bilgisayarın anladığı dil olduğu için bilgisayara en yakın dildir. Hiçbir çeviriye gerek kalmamaktadır. Bir programlama dili ne ölçüde makineye yakınsa o kadar düşük seviyeli (low-level), ne kadar programcıya yakın olursa o kadar yüksek seviyeli (high-level) bir programlama dili olarak açıklanır. Makineye yakınlık kısaca izah edilmiştir. Ancak kullanıcıya yakınlık üzerinde tam olarak durulmamıştır. Bir programlama dili kullanıcıya yakınsa, bu durumda daha az ve kolay komut kullanarak daha fazla iş bilgisayara yaptırılabilmektedir. “Kolaylık” ile kastedilen programlama dilinin insanların günlük konuşma diline yakın, hatta aynı terimler içermesidir. Hemen değinmek gerekir ki yüksek seviyeli bir dili aslında bilgisayarın anlaması mümkün değildir. O zaman bir araç yüksek seviyeli bir dille yazılmış programı makine diline tercüme etmelidir. Söz konusu aracın kendisi de bir yazılımdır ve bunlara günümüzde bütünleşmiş geliştirme ortamı (integrated development environment veya IDE) denilmektedir.

Makine dilinden daha sonra program yazmayı biraz daha kolaylaştıran çevirici dil (assembly language) ortaya çıkmıştır. Böylece bir ve sıfırlarla ifade edilen komutlar kelimelere dönüştürülmüştür. Bu dil de kullanıcıya aslında çok yakın değildir fakat makine diline kıyasla daha kolay öğrenilebilmektedir. Donanıma tamamen hâkim olmak isteyen bazı programcılar halen bu dili kullanmaktadırlar. Şekil 1’ de örnek olarak x = 12 + 23 işlemini yapan bir program örneği hem çevirici dil, hem de karşılık gelen makine diliyle verilmiştir. Görüldüğü gibi çevirici dil daha kolay anlaşılabilmektedir.

Çevirici Dil

Makine Dili

LDA #12

10100110

00001100

10101011

00010111

ADD #23

10110111

00000000

10001110


STA X





STOP





 

Şekil 1 Aynı işi yapan çevirici ve makine dilleri

Çevirici dilde doğrudan bir ve sıfırlar yerine kelimeler kullanılmasına rağmen yine de konuşma diline çok az benzemektedir. Dolayısıyla öğrenmesi hala oldukça zordur. Bunun için yordamsal dil (procedurel language) daha yüksek seviyeli bir dil olarak ortaya çıkmıştır. Bu dile yordamsal denmesinin sebebi programın detay işleri yapan yordamlardan oluşuyor olmasıdır. Örneğin bir yordam tüm verilerin ortalamasını, bir diğeri standart sapmasını hesaplayabilir. Bu işleri yerine getiren yordamlar program içinde ihtiyaç duyuldukça çağrılır. Yordamsal diller konuşma diline çok yakındır. Genel olarak bilinen yordamsal diller İngilizce terimler içermektedir. Bununla beraber bir komutla birçok iş yapılabilmektedir. Örneğin yukarıdaki x = 12 + 23 işlemi gerek çevirici dil, gerekse makine dili için birden fazla komutla yapılabilmekteydi. Ancak yordamsal diller sayesinde doğrudan x = 12 + 23 bir program satırı olarak yazılabilmektedir. Bu tür programlama dillerine örnek olarak COBOL, C, BASIC, PASCAL vb. verilebilir.

Şunu da ilave etmek gerekir ki makine dilli birinci nesil diller, çevirici diller ikinci nesil diller ve yordamsal diller üçüncü nesil diller olarak gruplandırılır. Bir sonraki kuşak ise dördüncü nesil dillerdir. Bunlar konuşma diline çok yakındır. Öğrenmesi çok daha kolaydır. Örneğin bir veritabanında ödemeler isimli bir tabloda miktar isimli bir kolon olduğu düşünülsün. Eğer en küçük ödeme miktarının bulunması isteniyorsa Select min(miktar) from ödemeler komutu yazılabilir. Görüldüğü gibi en küçük değerin nasıl aranacağı bilinmemektedir. Yalnızca bu komutun ne işe yaradığını bilmek yetecektir. Tüm programlama dillerinin evrimi, bunların seviyeleri ve buna bağlı olarak kullanıcıya yakınlıkları Şekil 2’ de gösterilmektedir.

 

 

Şekil 2 Programlama dillerinin evrimi

8.1.1. Görsel Programlama
Görsel programlama (visual programming) çoğunlukla bir sonraki ayrıtta değinilecek olan nesneye yönelik programlamayla karıştırılmaktadır. Günümüzde görsel programlama dillerinin neredeyse tamamı aynı zamanda nesneye yöneliktir. Ancak tüm nesneye dayalı programlama dilleri görsel değildir. Bunun en güzel örneği Microsoft C++ ve Microsoft Visual C++’ tır. Microsoft C++ nesneye dayalı bir dil olsa da görsel değildir.

Günümüzde yazılımlar büyük ölçüde görsel unsurlardan meydana gelmektedir. Örneğin açılan pencereler, kayan ekranlar ve fareyle tıklanan düğmeler bunlardan bazılarıdır. Bu tür programlar kullanıcılar tarafından çok daha kolayca benimsenmektedir. Buna rağmen işletim sistemi görsel olsa bile bir yazılımın görsel programlanması zor bir iştir. Örneğin Microsoft Windows işletim sistemlerinde bir pencere yaratmak için Şekil 3’ te görülen uygulama programlama ara yüzü (application programming interface veya API) olarak bilinen yordamın kullanılması gereklidir [bkz. Petzolt-1999]. Görsel programlama dilleri ise tüm bu işlerin fare kullanarak yapılmasını sağlarlar. Daha açık ifade etmek gerekirse; uzunluk, genişlik gibi bazı parametrelere dayalı olarak program kodlarıyla oluşturulan pencere artık fareyle tasarlanabilmektedir. Buna rağmen görsel dillerde verinin işlenebilmesi için hala kodlamaya ihtiyaç duyulmaktadır. Ancak bu diller sayesinde programcı görsel tasarıma daha az zaman harcayarak, geliştirilen yazılımın amacına odaklanmaktadır. Günümüzde en fazla bilinen görsel programlama dilleri Microsoft Visual Basic, Visual C++ ve Borland Delphi’ dir. 

CreateWindow ( Pencere ismi, Pencere başlığı, Pencere türü,
 Pencerenin ekrandaki x koordinatı,
 Pencerenin ekrandaki y koordinatı,
 Pencerenin genişliği, Pencerenin uzunluğu,
 Varsa pencerenin üst penceresinin adresi,
 Varsa pencerenin menü adresi,
 Programın adresi, İlave verilerin adresi)

 

Şekil 3 Microsoft Windows işletim sistemlerinde pencere oluşturma fonksiyonu

8.1.2. Nesneye Dayalı Programlama
Programlama dilleri temelde iki parçadan meydana gelmektedir: veri ve veri üzerindeki işlemler. Veri durağandır ve değiştirilemez. Veriyi değiştirme görevi işlemlerindir. Nesneye dayalı programlama dillerine kadar bu ayrım net olarak yapılamamaktaydı. Bu sebeple bir yazılım geliştirme süreci ihtiyaca uygun veri ve işlemlerin tasarlanması ve programlama dili yardımıyla kodlanması biçimindeydi. Bu bir bütün olarak yapıldığından yazılımın bakımında sorunlar ortaya çıkmaktaydı. Yazılımda yapılması gerekli irili ufaklı değişiklikler için yeniden kodlama yapmak gerekmekteydi. Ancak nesneye dayalı programlama yaklaşımında veri ve işlemler birbirinden ayrıldığı için yalnızca düzeltilmesi gereken işlemler yeniden kodlanmak durumunda kalmaktadır. Programcıların zamanlarının %60 ile %85 arasındaki kısmını bakım için harcadıkları göz önüne alınacak olursa, nesneye dayalı yaklaşımın önemi daha da rahatlıkla görülebilecektir [Oz-2006].

Veri ve işlemlerin birbirinden ayrılması aynı zamanda hata önleme açısından da büyük yararlar sağlamaktadır. Bir veri, nesne dışından erişime kapalıdır. Veriye ancak metotlar vasıtasıyla erişilebilmektedir. Örneğin bir sayının, verinin mevcut değerine bölünmeye çalışıldığı varsayılsın. Böyle bir durumda verinin mevcut değeri sıfırsa, sonuç sonsuz olacaktır ki bu bir hatadır. Dolayısıyla, veriye müdahale edecek olan metot kendi içinde verinin mevcut değerini kontrol ettikten sonra işlemi gerçekleştirecektir.

Nesneye dayalı programlama için şöyle bir örnek verilebilir: Microsoft Windows işletim sistemi için C++ ile yazılım geliştirildiği düşünülsün. Yazılımda liste kutusu (list box) kullanıldığı varsayılsın. Böylece liste kutusu oluşturmayı kolaylaştırmak için Microsoft Visual C++’ ın kütüphanesinde (Microsoft Foundation Library) sunmuş olduğu CListBox nesnesi[3] kullanılabilir. Bu nesnenin verileri kuşkusuz liste kutusunda yer alacak yazılardır. Varsayım olarak nesneye dayalı programlama yaklaşımının imkânlarıyla bu nesnenin A isimli bir kopyası yaratılsın. Bu durumda liste kutusuna veri eklemek için A.AddString(“Birinci Veri”) ve A.InsertString(1, “İkinci Veri”) metotları kullanılabilir [bkz. Prosise-1999]. Görüldüğü gibi liste kutusuna veri ilave etmek için metotlar kullanılmıştır. Bu metotlar sırasıyla çağırıldığında Şekil 4’ te görülmekte olan liste kutusu oluşacaktır.

 

 

Şekil 4 Örnek bir liste kutusu

Her nesnenin veri (hal) ve veri üzerinde çeşitli işlemlere (davranış) sahip olduğuna daha önce değinilmişti. Böylece sıradan fiziksel nesnelerle aralarında önemli bir fark olmadığı görülmektedir. Saat gibi mekanik aygıtlarda davranış ve hallerin tamamı rahatlıkla gözlemlenmektedir. Örneğin her 60 saniyede bir yelkovan (veri) davranış (işlem) göstererek bir hamle ilerler ve yeni bir hal alır. Yelkovanın 60 davranışından sonra akrep te davranış gösterir. Hatta hareketsiz parçalardan oluşan nesnelerde de bunlar gözlemlenebilir. Örneğin bir bardak boş iken (veri yok) bir davranışla yarısına kadar doldurulduğunda yeni bir hal almış olacaktır.

Nesneye dayalı programlama dillerinin getirdiği önemli avantajlardan birisi de program yeniden kullanılabilirliğine getirdiği katkıdır. Araştırmacılar önceden geliştirilmiş bir yazılımın sonraki yazılımların geliştirilme sürecinde kullanılmasının maliyetleri %75 ile %90 oranında azaltabildiğini tespit etmişlerdir [bkz. Postmus ve Meijler-2008]. Nesneye dayalı programlama sayesinde bir kez tasarlanmış nesneler başka nesneler türetebilir veya başka nesnelerin içerisinde kullanılabilir. Yukarıda verilen örnekte CListBox böyle bir nesnedir. Ancak bu nesne MS programcıları tarafından geliştirilmiştir ve MS Visual C++ kütüphanesinde sunulmuştur. Benzer bir yolla her programcı geliştirmiş olduğu nesneleri bir kütüphanede toplayarak daha sonraki yazılımlarında rahatlıkla kullanabilmektedir. Hatta diğer programcıların özellikle raporlama, veritabanı yönetimi ve ağ haberleşmesi gibi hususlarda işlerini kolaylaştırmak için nesne geliştirip satanlar bile görülmektedir.

Günümüzde en çok kullanılan programlama dillerinin neredeyse tamamının nesneye dayalı olduğunu söylemek mümkündür. Ancak yine de isim vermek gerekirse bunlardan bazıları Sun Microsystems Java, Microsoft C++, Borland C++, Microsoft Visual Basic[4] ve Borland Delphi’ dir.

8.1.3. Web Programlama / Tasarımı
Hızla gelişen İnternet günümüzün en önemli haberleşme teknolojilerinin başında yer almaktadır.  Google Inc. ve Yahoo Inc. gibi bazı İnternet firmaları günümüzde dünya devleri arasına girmiştir. İnternet üzerinden reklâm yapmak diğer haberleşme kanalları kadar olağan hale gelmiştir. Bununla birlikte Web sayfalarının tasarımı çok büyük önem kazanmıştır. Pek çok işletmede organizasyon içi işlerin dahi İntranet (işletme içi ağ) üzerinden gerçekleştirilmesi söz konusu olmaktadır.

Günümüzde Web sayfalarının tasarlanmasında yararlanılan pek çok araç ve programlama dili mevcuttur. Örneğin JavaScript, Java ve PHP en sık rastlanan dillerdir. Özellikle JavaScript’ ler ve Java ile geliştirilen Applet[5]’ ler ayrı bir yere konulmalıdır. Bunların çok önemli iki yararı vardır. Bir JavaScript veya Applet kullanıcının bilgisayarında (istemci bilgisayar) çalıştırılır.

Sıradan bir Web sayfası aslında istemci bilgisayarda anlamlı hale gelen bir kodlamadan meydana gelir. Bu kodlama yardımlı metin biçimleme dili (hypertext markup language veya HTML) ve uzatılabilir biçimleme dili (extensible markup language veya XML) olarak adlandırılmaktadır. Söz konusu kod İnternet tarayıcı (Internet browser) tarafından çözülerek resme, metine, görüntüye, animasyona vb. dönüştürülür. İşte bu kod Web sayfasının bulunduğu sunucu bilgisayarda hazırlanarak istemci bilgisayara gönderilmektedir. Ancak bunun istisnası Applet ve JavaScritp’ lerde görülür. Bunlar istemci bilgisayarda çalıştırılan programlar olarak düşünülmelidir. Böylece istemci bilgisayarda daha esnek, kapsamlı ve hızlı çalışan programlar elde edilecektir. Ancak istemci tarafında çalışan bir program söz konusu olduğunda, istemci bilgisayarda farklı işletim sisteminin bulunabilme sorunu ortaya çıkmaktadır. Daha önce değinildiği gibi donanımı yürüten işletim sistemidir ve her yazılım işletim sistemiyle haberleşmektedir. O zaman sunucu bilgisayarda Microsoft Windows XP işletim sistemi için hazırlanmış bir yazılım, Linux işletim sisteminin bulunduğu istemci tarafına aktarıldığında çalışamayacaktır. Oysa Java bu sorunu gidermektedir. Buna göre Java programlama dilinde geliştirilmiş bir yazılım Şekil 5’ te görüldüğü gibi doğrudan işletim sistemiyle haberleşmemektedir. Arada Java Sanal Makinesi (Java Virtual Machine) olarak adlandırılan bir ortam bulunmaktadır. Söz konusu ortam istemci bilgisayarda bulunan işletim sistemine bağlı olarak kurulmuş olmalıdır.  

 

 

Şekil 5 Java ile geliştirilmiş bir yazılımın işletim sistemiyle haberleşmesi

Buna çok benzer bir mantıkla Macromedia Flash ile işletim sisteminden bağımsız istemci tarafında çalışan programlar geliştirmek mümkündür. Aslında bunlar daha çok çeşitli animasyon, görsel etkiler vb. yaratmak için kullanılan araçlar gibi görünseler de programlama dili özellikleri de ihtiva etmektedirler. Tıpkı Java sanal makinesi gibi istemci bilgisayarda Macromedia Flash Oynatıcı kurulmuş olmalıdır.

Daha önce değinildiği gibi HTML kodları istemcide çözülerek bilgisayar ekranında anlamlı Web sayfasına dönüşmektedir. Bu durumda bir Web tasarımcısının HTML ile kodlamayı bilmesi gerekmektedir. Oysa çok sayıda kod olduğu için bu iş oldukça zordur. Fakat Microsoft Frontpage ve Macromedia Dreamweaver gibi araçlar kullanılarak tasarım yapılabilir. Gereken HTML kodlaması bu araçlar tarafından yapılacaktır. Böylece hepsi aynı yazım biçiminde kodlama yaptığından, bir tasarımın yarısında kullanılan araç değiştirilerek bir diğeri ile devam etmek mümkün olmaktadır.

Web tasarımında önemli bir sorun, yapılan tasarımın farklı tarayıcılarda farklı görünebilmesidir. Örneğin sık kullanılan İnternet browser, Firefox ve Opera gibi tarayıcılarda tasarımının nasıl göründüğü sınanabilir. Ancak bunların dışında kalan veya bunların farklı sürümü olan tarayıcıların hepsinin temin edilmesi zor olacaktır. Bunun için bazı Web siteleri yüklenen sayfanın görüntüsünü pek çok tarayıcı için tasarımcıya görüntülemektedir [Pretlow-2008].

 


Bölüm Özeti
Bu bölümde enformasyon sistemlerinin en önemli kısmını oluşturan yazılım konusuna giriş yapılmıştır. Programlama dilleri, görsel programlama, nesneye dayalı programlama ve web programlama gibi başlıca konular ele alınmıştır.

 


Kaynakça
Gökçen H., Yönetim Bilgi Sistemleri, EPİ Yayınları, 2005.

Oz E., Management Information Systems, Thomson, Beşinci baskı, 2006.

Petzold C., Programming Windows, Microsoft Press, Beşinci baskı, 1999.

Postmus D., Meijler T. D., “Aligning the economic modeling of software reuse with reuse practices”, Information and Software Technology 50, 753–762, 2008

Pretlow C., “10 Web Tools to Create User-Friendly Sites”, Computers in Libraries 28 (6), 14-17, 2008.

Prosise J., Programmin Windows with MFC, Microsoft Press, İkinci baskı, 1999.

YÖNETİM BİLİŞİM SİSTEMLERİ
8. Yazılım - 1
Soru 1:
Hangi iki parça nesneye dayalı dillerin temelini oluşturur?

(Çoktan Seçmeli)


Veri - enformasyon


Veri - veri üzerindeki işlemler


Programlama dili - bütünleşmiş geliştirme ortamı


Hiçbiri



Soru 2:
Yüksek seviyeli programlama dilleri ile yazılım geliştirmek için ihtiyaç duyulan ortama ne denir?

(Çoktan Seçmeli)


Bütünleşmiş geliştirme ortamı


Nesneye dayalı geliştirme ortamı


a ve b


Hiçbirisi



Soru 3:
Hangisi yordamsal dill kod örneği olabilir?

(Çoktan Seçmeli)


10100110


ADD #23


STOP


Hiçbirisi



Soru 4:
Hangisi internet tarayıcı tarafından çözümlenerek anlamlı hale gelir.

(Çoktan Seçmeli)


Java


HTTP


HTML


Hiçbiri



Soru 5:
Konuşma diline en yakın olan hangisidir?

(Çoktan Seçmeli)


Yordamsal Dil


Çevirici dil


Makina dili


Birinci nesil diller



Soru 6:
Bir bilgisayarın doğrudan anlayabildiği tek dil hangisidir?

(Çoktan Seçmeli)


Çevirici dil


Yordamsal Dil


Makina dili


Hiçbirisi



Soru 7:
Hangisi üçüncü nesil diller için söylenebilir?

(Çoktan Seçmeli)


1980’ lerde ortaya çıkmıştır. Yüksek seviyelidir.


1950’ lerde ortaya çıkmıştır. Orta seviyelidir


1940’ larda ortaya çıkmıştır. Yüksek seviyelidir.


Hiçbirisi.



Soru 8:
Microsoft Windows işletim sistemlerinde bir pencere yaratmak ...

(Çoktan Seçmeli)


için CreateWindow isimli bir uygulama programlama ara yüzü kullanılır.


Farenin tıklanması ve sürüklenmesi ile gerçekleşir.


İçin Microsoft Visual Basic kullanılır.


Hiçbiri.



Soru 9:
Bir Java uygulamasının çalıştırılabilmesi için aşağıdakilerden hangisine ihtiyaç vardır?

(Çoktan Seçmeli)


HTML


Javascript


Java Sanal Makinası


Hiçbiri



Soru 10:
Hangisi nesneye dayalı programlamanın sağladığı avantajlardandır?

(Çoktan Seçmeli)


Daha kolay uygulama geliştirebilme


Bakım sürecini kolaylaştırma


Satın alınabilecek hazır nesnelerle profesyonel uygulamalar geliştirebilmeye


Hepsi



Soru 11:
Yazılım geliştirme ile ilgili olarak aşağıdaki ifadelerden hangisi doğrudur?

(Çoktan Seçmeli)


Yazılım, programdan daha geniş bir kavramdır.


Yazılım geliştirme, sadece donanım tasarımını içerir.


Yazılım geliştirme, her zaman sıfır ve birlerle yapılır.


Program, yazılımın alt bir bileşenidir ve yazılım programları içermez.


Programlama dilleri, yazılım geliştirmede kullanılmaz.



Soru 12:
Yazılım ile program arasındaki farkla ilgili hangi ifade doğrudur?

(Çoktan Seçmeli)


Yazılım sadece tek bir programdan oluşur.


Yazılım, programları kapsar ve bunlar bir araya gelerek yazılımın amacına hizmet eder.


Program, yazılımın bir alt-bileşeni değildir.


Program, yazılımın tamamını kapsar.


Yazılım, donanım tasarımı ile ilgili olan tek şeydir.



Soru 13:
Hangi programlama dili türü bilgisayarın anlaması mümkün olmayan, ancak kullanıcıya çok yakın olan bir dil olarak tanımlanır?

(Çoktan Seçmeli)


Makine dili


Çevirici dil (Assembly Language)


Dördüncü nesil dil


Yordamsal dil (Procedural Language)


Yüksek seviyeli dil



Soru 14:
Hangi programlama dili, bilgisayarın anlayabileceği en temel dil olup, doğrudan makineye komutlar gönderir ve öğrenilmesi en zor dildir?

(Çoktan Seçmeli)


Yordamsal dil


Çevirici dil


Dördüncü nesil dil


Yüksek seviyeli dil


Makine dili



Soru 15:
Aşağıdaki programlama dillerinden hangisi nesneye dayalı bir dil olmasına rağmen görsel programlama dili değildir?

(Çoktan Seçmeli)


Microsoft Visual Basic


Microsoft Visual C++


Borland Delphi


Visual C#


Microsoft C++



Soru 16:
Görsel programlama dilleri ile ilgili aşağıdaki ifadelerden hangisi yanlıştır?

(Çoktan Seçmeli)


Görsel programlama dilleri kullanıcıların yazılımları daha kolay benimsemesini sağlar.


Görsel programlama dillerinde fare kullanarak yazılım tasarımı yapılabilir.


Microsoft C++ nesneye dayalı bir dil olsa da görsel değildir.


Görsel programlama dillerinde verinin işlenmesi için tamamen kodlama gerekmez.


Microsoft Visual Basic, Visual C++ ve Borland Delphi en bilinen görsel programlama dillerindendir.



Soru 17:
Nesneye dayalı programlama yaklaşımının sağladığı avantajlardan hangisi doğru bir şekilde ifade edilmiştir?

(Çoktan Seçmeli)


Nesneye dayalı programlama yaklaşımında veriye yalnızca metotlar vasıtasıyla erişilebilir, bu da hata önlemeye yardımcı olur.


Nesneye dayalı programlama yaklaşımında veri ve işlemler birbirinden ayrılmadığı için yazılım geliştirme süreci daha karmaşık hale gelir.


Nesneye dayalı programlamada yazılımın bakım süresi %60 ile %85 arasında azalır.


Nesneye dayalı programlamada veriye dışarıdan müdahale edilebilir, bu da hata olasılığını artırır.


Nesneye dayalı programlama, sadece işlemlerin değil, veri ile ilgili tüm değişikliklerin de yeniden kodlanmasını gerektirir.



Soru 18:
Nesneye dayalı programlamanın en önemli avantajlarından biri nedir?

(Çoktan Seçmeli)


Sadece yazılım geliştiricilerin kullanabileceği özel kütüphanelerin oluşturulması


Nesnelerin yalnızca bir kez kullanılabilir olması


Program yeniden kullanılabilirliği ile maliyetlerin %75 ile %90 oranında azalması


Nesnelerin sadece görsel programlama dillerinde kullanılabilmesi


Nesnelerin dışarıdan erişime kapalı olmaması



Soru 19:
İnternet üzerinden reklam yapmanın günümüzdeki önemi hakkında ne söylenebilir?

(Çoktan Seçmeli)


İnternet üzerinden reklam yapmak hala çok az kullanılan bir yöntemdir.


İnternet üzerinden reklam yapmak, diğer haberleşme kanalları kadar olağan hale gelmiştir.


İnternet reklamları sadece yerel işletmeler için uygundur.


İnternette reklâm yapmak yalnızca büyük şirketlere yöneliktir.


İnternet üzerinden reklâm yapmak yasaklanmıştır.



Soru 20:
Java programlama dili ile geliştirilen yazılımlar, farklı işletim sistemlerinde nasıl çalışır?

(Çoktan Seçmeli)


Java yazılımları, sadece Microsoft Windows işletim sistemlerinde çalışabilir.


Java yazılımları, yalnızca Linux işletim sistemiyle uyumludur.


Java yazılımları, hiçbir işletim sistemiyle uyumlu değildir.


Java, farklı işletim sistemleri arasında uyumsuzluk sorunlarını çözen bir araçtır.


Java yazılımlarının çalışması için yalnızca internet tarayıcısı gereklidir.

