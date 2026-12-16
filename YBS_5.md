YÖNETİM BİLİŞİM SİSTEMLERİ
12. Uz İletişim ve Ağ Sistemleri - 3
12. Uz İletişim ve Ağ Sistemleri - 3



Birlikte Düşünelim
 
1.      Bir değer katkılı ağ ile VPN arasındaki fark nedir?

2.      Halka ağ topolojisi ile tasarsız ağların kullandığı yöntemin benzerlikleri var mıdır?

3.      Yıldız ağ topolojisi nerelerde kullanılabilir?

 

 


Başlamadan Önce
 
Bilgisayar ağlarını oluşturan bileşenler kadar, bu ağların fiziki olarak yerleşimi de hiç şüphesiz çok önemlidir. Zira, söz konusu yerleşim verimli iletişimi ve iletişimin sınırlarını belirlemektedir. Bilgisayar ağları terminolojisinde bbehsi geçen yerleşim biçimleri Ağ Topolojileri olarak adlandırılır. Ardından fiziki yerleşimde haberleşimeyi sağlayan her bir bileşen Ağ Donanımı olarak isimlendirilir. Ayrıca günümüzde kanuna aykırı amaçlarla daha çok gündeme gelen fakat güvenli ve düşük maliyetli iletişimin önemli bir unsuru olan Özel Sanal Ağ bu bölüm içerisinde incelenecektir.

 

 

Giriş
Ağ topoloji kısaca yerleşim şekli demektir. Bilgisayar ve yazıcı gibi ağdaki cihazların fiziksel veya mantıksal olarak dizilimini gösterir. Yerel alan ağlarında bilgi paketler hâlinde iletilir. Bu paketlerin iletimi üç farklı şekilde gerçekleşir. Bunlar paketin tek bir kaynak istasyondan, tek bir hedef istasyona gönderildiği unicast; paketin tek bir istasyondan, ağda çoğaltılarak birden fazla hedef istasyona gönderildiği multicast; paketin tek bir istasyondan, ağda çoğaltılarak ağa dahil olan bütün istasyonlara gönderildiği broadcast biçimindedir.

12.1. Ağ Topolojileri
Bir yerel ağın fiziksel olarak yerleşimi ağ topolojisi olarak adlandırılır. Genel ağ topolojileri halka (ring), doğrusal (bus), ağaç (tree) ve yıldız (star) olarak isimlendirilir [Stalling-1997].

12.1.1. Halka Ağ Topolojisi
Halka topolojiler yerel ağlarda kullanılan topolojilerdir. Bu topolojide, Şekil 1’ de görüldüğü gibi iletilen sinyal kapalı bir çember içerisinde düğümden düğüme çevrim yapmaktadır. Ardından söz konusu sinyal hedef düğüm tarafından alınır. Son olarak sinyal, gönderici istasyona tekrar ulaştığında emilir [Rabiee-1999].

 

 

Şekil 1 Halka ağ topolojisi

Bu tür bir topolojide merkezi bir bilgisayara ihtiyaç yoktur. Ağdaki her bir düğüm birbirinden bağımsızdır. Bu sebeple herhangi birinin arızalı veya kapalı olması ağı etkilememektedir. Başka bir ifadeyle çevrimin tamamlanması için her bir düğümün aktif olması gereksizdir [Gökçen-2005]. Bazı yazarlar bu topolojiyi jetonlu halka (token ring) olarak ta isimlendirmektedir [bkz. Gökçen-2005 ve Çölkesen-2006]. Bunlar ofis uygulamalarından çok endüstriyel uygulamalarda kullanılırlar. Pek çok üretim zincirinde jetonlu halka tabanlı ağ kullanılır. Bunun nedeni çakışmaların olmaması ve bir düğümün belirli bir süre boyunca sinyal çevrimine sahip olmasıdır [Çölkesen-2006].

12.1.2. Doğrusal Ağ Topolojisi
Doğrusal ağ topolojileri halka topolojilere benzerler. Bunlar da yerel ağlarda kullanılırlar. Yalnız bunların farkı Şekil 2’ de görüldüğü gibi sinyalin bir çember içerisinde çevrim yapmamasıdır. İletilen sinyal hedef düğüm tarafından alınır ve yok edici nokta tarafından emilir [Rabiee-1999]. Bu ağlarda da merkezi bir bilgisayara ihtiyaç olmadığı gibi düğümler bağımsızdır. Başka bir ifadeyle, herhangi bir düğümün arızalı olması ağı etkilemez. Bu tür ağların 185 m’ yi ve 30 düğümü aşmaması önerilir [Gökçen-2005]. Maliyetleri düşük olsa da bu durum tercih edilirliğini oldukça azaltmaktadır.

 

 

Şekil 2 Doğrusal ağ topolojisi

12.1.3. Ağaç Ağ Topolojisi
Ağaç ve doğrusal topolojiler veri iletim mantığı açısından birbirlerine çok benzerler. Ancak ağaç topolojisinde, doğrusal topolojiden farklı olarak alt dallar vardır. Ağaç topoloji Şekil 3’ da görüldüğü gibi alt dalları da barındırdığından daha karmaşık bir görünüme sahiptir. Hiyerarşik ağ topolojisi olarak ta adlandırılmaktadır. Bunun sebebi en üst seviyedeki düğüme bağlı dallar vardır ve bu dallarda yer alan düğümler hiyerarşide daha alt seviyededirler. Bir düğümden gönderilen sinyal ağdaki tüm düğümlere gider ve yok edici noktalar tarafından emilirler.

 

 

Şekil 3 Ağaç ağ topolojisi

12.1.4. Yıldız Ağ Topolojisi
Yıldız ağ topolojisinde tüm düğümler Şekil 4’ da görüldüğü gibi bir merkezi bilgisayara bağlıdır. Başka bir ifadeyle, veri iletimi bu bilgisayar üzerinden olur. İletici düğüm sinyali merkezi bilgisayar üzerinden alıcıya iletmektedir. Düğümlerden herhangi birisi arızalandığında ağ bundan etkilenmez. Ancak merkezi bilgisayar arızalanacak olursa tüm ağ bu durumdan etkilenmektedir. Önemli dezavantajlarından birisi fazla kablo kullanma gereksinimi olsa da sıklıkla tercih edilen bir topolojidir.

 

 

Şekil 4 Yıldız ağ topolojisi

12.2. Ağ Donanımı
Ağlar birden fazla bilgisayar, yazıcı ve tarayıcı gibi düğümleri birbirine bağlamak için çeşitli ara cihazlar kullanırlar. Bunların her birine ağ donanımı denir.

12.2.1. Ağ Kartı
Günümüz bilgisayarlarında artık standart olarak bir ağ kartı (network interface card veya NIC) bulunmaktadır. Bunlar olmadan ağa bağlanmak mümkün olmaz. Başka bir ifadeyle ağ kablosunun bir bilgisayara bağlanabilmesi için bu kartın söz konusu bilgisayarda bulunması ve sürücüsünün (yazılım) yüklenmiş olması gerekmektedir.

Örneğin Ethernet ağının olduğu varsayılacak olursa, bilgisayara Ethernet ağ kartı takmak gerekecektir. Yerel ağlarda en sık olarak Ethernet ağlar gözlemlendiği için bunlara Ethernet kartı da denildiği görülmektedir. Ethernet ağ topolojisi yıldız topoloji olduğundan kartın bağlı olduğu kablonun diğer ucunda göbek (HUB) bulunur. Buna göre göbeğin desteklediği bant genişliği, kablonun bant genişliği ve ağ kartının desteklediği bant genişliği uyumlu olmalıdır.

12.2.2. Göbek
Türkçe literatürde göbek olarak isimlendirilmiş olsa da uygulamada daha çok orijinal ismi “HUB” ile bilinir. Öyle ki bazı uygulayıcılar göbeğin ne demek olduğunu dahi bilmemektedir. Bu cihaz yıldız ağ topolojisinde tüm düğümlerin bağlandığı merkezi yol sağlayıcısıdır. Hatta sunucu bilgisayar da göbeğe bağlıdır. Başka bir ifadeyle, göbek ağdaki düğümlerin sinyal gönderebilmeleri için yol sağlar. Fakat belirli bir zamanda yalnızca bir düğüm sinyal gönderir. Bu sinyal göbek tarafından tüm düğümlere gönderilir. Alıcı düğüm sinyali alırken diğerleri bunu emer. Çok ufak (üç – beş düğümden oluşan) ağlarda kullanılmaktadırlar.

12.2.3. Anahtar
Anahtarın orijinal adı olan “switch” terimi uygulamada daha çok kullanılmaktadır. Ağ şekli olarak göbeklerle aynı kullanılmaktadır. Ancak bunların çok önemli farkları vardır: bir göbek sinyali tüm düğümlere göndermekteyken, anahtar sinyali yalnızca alıcı düğüme iletir. Bu işlem bir anahtarlama mekanizmasıyla sağlandığından ismi de buradan gelmektedir. Böylece ağda ikili (alıcı ve verici) olarak eş zamanlı iletimler yapılabilmektedir. Ağdaki düğüm sayısı ve veri iletim trafiği arttıkça göbek yerine anahtar kullanılır.

Bir ağda belirli bir anda tek bir iletimin gerçekleşmesi aslında önemli sorunlara neden olabilir. Bu durum tabiatıyla büyük ağlar için geçerli bir durumdur. Bir bilgisayarın başka bir bilgisayara veri iletebilmesi için ağdaki trafiğin boşalmasını beklemesi gerekmektedir. Anahtarlama mekanizması sayesinde eş zamanlı iletimlerin gerçekleştiğine değinilmişti. Söz konusu anahtarlama teknikleri ikiye ayrılır: çevrim anahtarlama (circuit switching) ve paket anahtarlama (packet switching).

12.2.3.1. Çevrim Anahtarlama
Bu yöntemle iletim süresi boyunca bir kanal tahsis edilmesi söz konusudur. Bu kanal veri iletimi boyunca başka iletimler için kullanılamaz. Kanal, gönderici ile alıcı arasında var olan düğümlerin, fiziksel olarak bir elektrik çevrimiyle bağlanması suretiyle oluşmaktadır. Böylece söz konusu kanallar çevrim olarak adlandırılmaktadırlar. Görüldüğü gibi iletim düğümler üzerinden gerçekleşmektedir.

Çevrim anahtarlamada gönderici önce alıcıya veri ileteceğine dair bir mesaj gönderir. Bu mesajı alıcı algılamak zorundadır. Ardından alıcı ve gönderici arasında bir çevrim oluşur. İletim tamamlanana kadar bu çevrim başka iletimler için kullanılmaz. Veri bütün olarak gönderildiğinden gecikmeler yaşanmamaktadır. Bu nedenle çevrim anahtarlama iletişimini en fazla telefon şirketleri tercih etmektedirler. Veri trafiğini kontrol etmek için herhangi bir protokol gerekmez. Ancak iletişimin iki ucundaki cihazlar uyumlu olmak durumundadır [Oz-2006].

12.2.3.2. Paket Anahtarlama
Paket anahtarlama iletişiminde adından da anlaşılacağı gibi gönderilen veri paketlere parçalanmaktadır. Tabiatıyla her bir paket bit’ lerden meydana gelir. Buna göre bir paket içinde sırasıyla,

·         Paketin varış adresi (alıcı),

·         Paketi gönderenin adresi (gönderici),

·         Veri,

·         Hata kontrol bitleri bulunur.

Paketlerin iletimi çevrim anahtarlama yönteminde olduğu gibi düğümler üzerinden olmaktadır. Pakette yer alan bilgilere göre herhangi bir düğüm onu aldığında, paketin kimden kime gönderildiğini görmektedir. Böylece söz konusu düğüm, kendisine ulaşan paketi iletmeye devam eder. Bu yöntemde iletim süresi boyunca bir kanal tahsisatı yoktur. Paketlere ayrılmış olan bütün veri, parçalar halinde farklı yolları izleyebilir. Böylece her bir paket eş zamanlı olarak farklı düğümler üzerinden gönderilebilir. Ancak söz konusu yöntem varış noktasında bazı paketler için gecikmelerin olabilmesine neden olmaktadır. Bu sebeple telefon iletişimi gibi gecikmelerin sorun olacağı iletişim türlerinde fazla tercih edilmemektedirler. Hatırlatmak gerekir ki paketlerin hangi yolu izleyeceğini belirlemek için karmaşık bir yönlendirme ve kontrol yazılımı gerekmektedir.

Paket anahtarlama protokollerinden birisi olan çerçeve aktarımı (frame relay) en hızlı iletimi sağlar. Bunlar geniş ağlarda kullanılır. Bir paketin büyüklüğü belirli değildir. Hizmet sağlayıcı yazılım her gönderilecek veri için paket büyüklüğünü ayrı belirler.

Çoklu protokol etiket anahtarlama (Multi-protocol label switching veya MPLS) nispeten yeni bir paketleme yöntemidir. Bu yöntemle yine veri paketlere ayrılır ve bağımsız olarak alıcıya iletilir. Ancak önemli bir farkı, bu yöntemde her bir paketin aynı yolu izlemesi zorunlu kılınır. Böylece varış düğümünde gecikmeler olmaz. Özellikle İP (İnternet protokolü) üzerinden ses iletimi (Voice over IP veya VoIP) gibi hizmetleri geliştiren bir yöntemdir [Oz-2006].

12.2.4. Yönlendirici
Yönlendirici (router) Şekil 5’ de görüldüğü gibi bir yerel ağın başka yerel ağlarla veya geniş ağlarla bağlantı sağlayabilmesi için kullanılan bir cihazdır. En çok rastlanılan yönlendiricilerde bir adet yerel ağ kapısı (port) ve iki adet geniş ağ kapısı bulunur. Böyle bir yönlendirici, eldeki yerel ağın ancak başka bir yerel ağ ve bir geniş ağla bağlantılı olabilmesini sağlayacaktır. Ancak şaseli yönlendiricilerde durum farklıdır. Bunlarda şase üzerinde yer alan yuvalara ihtiyaca göre yerel ağ veya geniş ağ kapı birimleri takılabilmektedir.

 

 

Şekil 5 Yönlendirici ile yerel ve geniş ağların birbirine bağlanması

Her ağda geçerli olan bir protokol kümesi vardır. Ancak şunu belirtmek gerekir ki protokol kümesine uygun olan bir yönlendirici işletim sistemine sahip olunması gereklidir. Adından da anlaşılacağı gibi bu bir sistem yazılımıdır ve yönlendiriciyi yürütür.

12.2.5. Ağ Geçidi
Ağ geçidi (gateway) bir bilgisayarın veya bir ağın başka bir ağa bağlanabilmesini sağlayan genel terimdir. Bu durumda yönlendiriciler de birer ağ geçidi olmaktadırlar. Unutmamak gerekir ki farklı protokol kümelerini içeren ağların birbirine bağlanması da bazen gerekmektedir. Böyle durumlarda farklı protokol kümeleri arasındaki dönüşümü sağlayabilecek ağ geçitleri gerekmektedir.

Bir ağın İnternet’ e başlandığı durumu özellikle ele almak gerekir. Böyle durumlarda söz konusu ağda yer alan her bir bilgisayar, ağ geçidini bir vekil sunucu (Proxy server) olarak ta kullanmaktadır. Buna göre her bilgisayar isteklerini sunucuya iletir. Sunucu, vekâleten isteği İnternet’ te gerçekleştirir ve sonuçları istemci bilgisayara geri iletir. Vekil sunucular önbellek tutma yeteneğine sahip olduklarından, istemcinin bazı istekleri doğrudan önbellekten sağlanabilir. Böylece çok daha hızlı işlemler gerçekleşmiş olmaktadır.

Şunu da hatırlatmak gerekir ki bir ağın İnternet’ e açılması önemli riskler getirmektedir. Bu riskler kuşkusuz içeriden dışarıya gizli bilgi sızması biçimindedir. Bu tür durumlar için ağ geçidi aynı zamanda bir ateş duvarı (firewall) olmak zorundadır. Bir ateş duvarı, ağ ile dış dünya arasındaki veri trafiğini denetleyen bir sistemdir.

12.2.6. Modem
Modemler örneksel hatlar üzerinden sayısal veri iletiminin yapılabilmesini sağlayan ağ cihazlarıdır. Tek bir bilgisayarın örneksel hatta bağlanarak sayısal veri iletimini yapmasını sağladığı gibi bir yerel ağ için de aynı amaçla kullanılabilir. Günümüzde özellikle İnternet bağlantıları için bireysel kullanıcılar telefon hattından yararlanmaktadır. Buna göre kişisel bir bilgisayardan iletilmek istenen sayısal veri önce modemde örneksel veriye dönüştürülür. Aynı biçimde bilgisayara örneksel hat üzerinden gelen veri önce modemde sayısala dönüştürülür. Eğer bir yerel ağ örneksel hat üzerinden başka bir ağa bağlanacak ise o takdirde yönlendiriciden sonra bir de modem kullanılması gerekmektedir. Bu sebeple günümüzde özellikle ev kullanıcıları için üretilen modemler aynı zamanda yönlendiricidirler. Böylece iki farklı cihaz gereksinimi ortadan kalkmaktadır.

12.2.7. Erişim Sunucu
Erişim sunucular (access server), yerel ağlara uzak noktalardan bağlantı gerçekleştirilebilmesi için kullanılırlar. İki nokta arasında bir erişim kanalı oluşturulur. Örneğin evinden işletme yerel ağına bağlanmak isteyen bir personel, çevrim içi bağlantı aracılığıyla erişim sunucu üzerinden çeşitli dosyaları inceleyebilir. Ev kullanıcılarının çevrim içi bağlantılar ile İnternet kullanmaları erişim sunucuları vasıtasıyla gerçekleştirilir. Başka bir ifadeyle uzaktan erişmek isteyen kullanıcı önce erişim sunucuya isteğini iletir. Bu isteğin kullanıcının yetkileri dâhilinde olup olmadığını değerlendiren erişim sunucu, sonuca göre isteğin cevabını verir. Böylece erişim sunuculara bağlanırken istemcilerin kullanıcı adı ve şifre gibi bilgileri de vermeleri gerektiği görülmektedir.

Bu cihazlar genellikle yönlendiricilerle birlikte aynı şase içerisinde üretilir. Dolayısıyla uygulamada çoğu yönlendirici aynı zamanda erişim sunucu özelliklerini de barındırmaktadır.

12.3. Özel Sanal Ağ
Bilindiği gibi ağlar genel amaçlı ve özel amaçlı olmak üzere iki temel gruba ayrılabilir. Genel amaçlı ağlar İnternet gibi herkesin erişebildiği ağlar iken özel amaçlı ağlar bir organizasyon gibi belirli bir grubun kullandığı ağlardır. Aslında özel ağdan bahsediliyorsa bunların tamamen ayrık kendi aralarında kablo bağlantılarının olması beklenir. Kuşkusuz bu durum özellikle yerel ağlarda ve metropolit ağlarda görülmektedir. Ancak mesafeler arttıkça organizasyonların kendi özel ağlarını kurmaları yüklü bir maliyeti de yanında getirmektedir. Bunun alternatifi ise hat kiralamaktır. Böylece yine yetki sahibi olanlar kiralanmış hattı kullanabileceklerdir. Aslında bu da maliyetli olmaktadır.

Hem maliyetin daha az olması hem de uzaktan bir ağa erişebilmek için özel sanal ağlar (virtual private network veya VPN) kullanılır. Bunlar aslında genel bir ağın özel gibi kullanılmasıdır. Ayrıt 12.2.7’ de kısaca değinildiği gibi, bir organizasyonun ağına uzaktan erişebilmek için öncelikle kullanıcı adı ve şifresi gerekecektir. Bunun sebebi, herhangi yetkisiz bir kişinin herkese açık olan bir ağdan, organizasyon ağına erişiminin engellenmesidir. Ancak hala riskler olabilecektir. Çünkü iletim genel bir ağ üzerinden gerçekleşmektedir. Dolayısıyla genel ağ üzerinde alıcı ve veriler arasında bir kanal oluşturularak iletilen veri şifrelenir. Böylece görüldüğü gibi genel ağlarda sanal olarak özel bir ağ yaratılmaktadır.

 


Bölüm Özeti
Bu bölümde, fiziki olarak bir yerel ağın nasıl tasarlanabileceği incelenmiştir. Tüm ağ türlerinde ihtiyaç duyulan donanımın neler olduğu anlatılmıştır. Ayrıca genel bir ağdan düşük maliyetle yararlanarak özel bir ağ oluşturmanın ne anlama geldiği ele alınmıştır.

 


Kaynakça
Çölkesen R., Network TCP/IP UNIX El Kitabı, Papatya Yayınları, Dördüncü baskı, 2006.

Gökçen H., Yönetim Bilgi Sistemleri, EPİ Yayınları, 2005.

Oz E., Management Information Systems, Thomson, Beşinci baskı, 2006.

Rabiee M. M., “Local Area Network (LAN) in Manufacturing”, Journal of Industrial Technology 25, 1-6, 1999

Stalling W., Local & Metropolitan Area Networks.Upper Saddle River, Printice-Hall, 1997.

,YÖNETİM BİLİŞİM SİSTEMLERİ
12. Uz İletişim ve Ağ Sistemleri - 3
Soru 1:
Tüm düğümlerin bir merkezi bilgisayara bağlı olduğu ağ topolojisi hangisidir?

(Çoktan Seçmeli)


Doğrusal ağ topolojisi


Halka Ağ topolojisi


Ağaç ağ topolojisi


Hiçbiri



Soru 2:
Ağ kablosunun bir bilgisayara bağlanabilmesi için hangisine ihtiyaç vardır?

(Çoktan Seçmeli)


Göbek (HUB)


Anahtar


Ağ kartı


Hiçbiri



Soru 3:
Genel bir ağın özel gibi kullanılmasına ne denir?

(Çoktan Seçmeli)


Çoklu protokol etiket anahtarlama


Çevrim anahtarlama


Paket anahtarlama


Hiçbiri



Soru 4:
Bir yerel ağın başka yerel ağlarla veya geniş ağlarla bağlantı sağlayabilmesi için hangisi kullanılır?

(Çoktan Seçmeli)


Anahtar


Yönlendirici


Göbek (HUB)


Hiçbiri



Soru 5:
Aşağıdakilerden hangisi örneksel hatta bağlanarak sayısal veri aktarabilme yeteneğine sahiptir?

(Çoktan Seçmeli)


Ağ kartı


Modem


Erişim sunucu


Hiçbiri



Soru 6:
Hangisi yıldız ağ topolojisinde sunucu dahil tüm düğümlerin bağlandığı merkezi yol sağlayıcısıdır?

(Çoktan Seçmeli)


Ağ kart


Göbek (HUB)


Özel sanal ağ


Hiçbiri



Soru 7:
Paket anahtarlama yönteminde bir pakette hangisi bulunmaz?

(Çoktan Seçmeli)


Paketin varış adresi (alıcı)


Hata kontrol bitleri


Paketin izleyeceği yoldaki düşümlerin adresleri


Hepsi bulunur



Soru 8:
İletilen sinyalin kapalı bir çember içerisinde düğümden düğüme çevrim yaptığı ağ topolojisi hangisidir?

(Çoktan Seçmeli)


Doğrusal ağ topolojisi.


Halka ağ topolojisi


Ağaç ağ topolojisi


Hiçbiri



Soru 9:
İletilen sinyalin hedef düğüm tarafından alınıp, yok edici nokta tarafından emildiği ağ topolojisi hangisidir?

(Çoktan Seçmeli)


Doğrusal ağ topolojisi


Halka ağ topolojisi


Yıldız ağ topolojisi


Hiçbiri



Soru 10:
Yönlendirici aşağıdakilerden hangisinin görevini yapabilir?

(Çoktan Seçmeli)


Ağ kartı


Göbek


Ağ geçidi


Hiçbiri



Soru 11:
Halka topolojiler hakkında aşağıdaki ifadelerden hangisi yanlıştır?

(Çoktan Seçmeli)


Sinyal, kapalı bir çember içerisinde düğümden düğüme çevrim yapar.


Düğümler birbirinden bağımsızdır ve birinin arızalanması ağı etkilemez.


Ağda merkezi bir bilgisayar bulunur.


Jetonlu halka topolojisi, endüstriyel uygulamalarda daha yaygındır.


Çakışmaların olmaması, bu topolojinin avantajlarındandır.



Soru 12:
Doğrusal ağ topolojileri hakkında aşağıdaki ifadelerden hangisi yanlıştır?

(Çoktan Seçmeli)


Sinyal bir çember içinde çevrim yapmaz.


Düğümler birbirinden bağımsızdır ve birinin arızalanması ağı etkilemez.


İletilen sinyal hedef düğüm tarafından alınır ve yok edici nokta tarafından emilir.


Bu ağlar genellikle 185 m'yi ve 30 düğümü aşmamalıdır.


Maliyetlerinin düşük olması, bu ağların daha fazla tercih edilmesini sağlar.



Soru 13:
Yıldız ağ topolojisi hakkında aşağıdaki ifadelerden hangisi yanlıştır?

(Çoktan Seçmeli)


Yıldız ağ topolojisi, kablo kullanımını gereksiz hale getirir.


Tüm düğümler bir merkezi bilgisayara bağlıdır.


Veri iletimi merkezi bilgisayar üzerinden yapılır.


Düğümlerden herhangi birisinin arızalanması ağda bir etkiye yol açmaz.


Merkezi bilgisayarın arızalanması tüm ağı etkiler.



Soru 14:
Aşağıdaki ifadelerden hangisi ağ kartlarıyla ilgili yanlıştır?

(Çoktan Seçmeli)


Bir ağ kartı olmadan bilgisayar ağa bağlanamaz.


Ethernet ağ topolojisi dairesel yapıdadır.


Ağ kartının sürücüsünün yüklenmesi gereklidir.


Ethernet ağlarında kullanılan ağ kartına Ethernet kartı denir.


Ağ kartının bağlı olduğu kablonun bant genişliği ile göbeğin bant genişliği uyumlu olmalıdır.



Soru 15:
Aşağıdaki ifadelerden hangisi anahtar (switch) ile ilgili yanlıştır?

(Çoktan Seçmeli)


Anahtar, sinyali yalnızca alıcı düğüme iletir.


Göbek sinyali tüm düğümlere gönderirken, anahtar yalnızca alıcıya iletir.


Anahtar kullanımı, ağdaki düğüm sayısı arttıkça daha yaygın hale gelir.


Anahtarlama mekanizması eş zamanlı iletimlerin yapılmasını sağlar.


Anahtarlar yalnızca veri iletim trafiği az olan ağlarda kullanılır.



Soru 16:
Aşağıdaki ifadelerden hangisi paket anahtarlama iletişimi ile ilgili yanlıştır?

(Çoktan Seçmeli)


Paket anahtarlama, veriyi paketlere ayırarak iletir.


Paket anahtarlama yönteminde, iletim süresi boyunca bir kanal tahsisatı yapılır.


Paketler farklı yollar üzerinden eş zamanlı olarak iletilir.


Paketler iletilirken her birinin içeriği, varış adresi, gönderici adresi, veri ve hata kontrol bitlerini içerir.


Çoklu protokol etiket anahtarlama (MPLS), her paketin aynı yolu izlemesini zorunlu kılar.



Soru 17:
Aşağıdaki ifadelerden hangisi yönlendiricilerin (router) özellikleri ile ilgili yanlıştır?

(Çoktan Seçmeli)


Yönlendiriciler, yerel ağları başka yerel ağlarla veya geniş ağlarla bağlantıya sağlar.


En yaygın yönlendiricilerde bir yerel ağ kapısı ve iki geniş ağ kapısı bulunur.


Yönlendiricilerde, şaseli cihazlar harici ağ kapı birimlerini takmak için yuvalara sahiptir.


Yönlendiriciler, yalnızca yerel ağlar arasında veri iletimini sağlar.


Yönlendiricinin çalışabilmesi için protokol kümesine uygun bir işletim sistemine ihtiyaç vardır.



Soru 18:
Aşağıdaki ifadelerden hangisi ağ geçitleri (gateway) ile ilgili yanlıştır?

(Çoktan Seçmeli)


Yönlendiriciler de birer ağ geçidi olarak görev yapabilir.


Ağ geçitleri, farklı protokol kümeleri arasındaki dönüşümü sağlar.


Vekil sunucular, önbellek tutma yeteneğine sahiptir ve bazı istekleri doğrudan önbellekten sağlayabilir.


Vekil sunucular, istemcinin internet isteğini doğrudan gerçekleştirir ve sonucu hemen iletir.


Ağ geçidi, dış dünya ile ağ arasındaki veri trafiğini denetleyen bir ateş duvarı (firewall) görevi görebilir.



Soru 19:
Aşağıdaki ifadelerden hangisi erişim sunucuları (access server) ile ilgili yanlıştır?

(Çoktan Seçmeli)


Erişim sunucusu, sadece yerel ağ bağlantıları için kullanılır, İnternet erişimi sağlamaz.


Erişim sunucuları, yerel ağlara uzak noktalardan bağlantı gerçekleştirilmesini sağlar.


Erişim sunucusu, kullanıcı adı ve şifre gibi bilgileri değerlendirerek kullanıcının isteğini onaylar.


Uzaktan erişim için kullanıcılar, erişim sunucuya bağlantı kurarak çeşitli dosyalara erişebilirler.


Erişim sunucuları, çevrim içi bağlantılar ile İnternet kullanımını da mümkün kılar.



Soru 20:
Aşağıdaki ifadelerden hangisi özel sanal ağların (VPN) kullanımının nedenini yanlış açıklar?

(Çoktan Seçmeli)


Özel sanal ağlar, organizasyonların kendi özel ağlarını kurmalarına göre daha maliyet etkin bir çözüm sunar.


VPN, genel ağ üzerinden şifreli bir kanal oluşturarak güvenli veri iletimi sağlar.


VPN, yalnızca organizasyon içindeki kişilerin erişebileceği bir ağ sağlar.


VPN, uzaktan erişimi mümkün kılar ve kullanıcı adı ile şifre gerektirir.


VPN, genel ağlar üzerinden özel ağ erişimi sağlamak için kullanılır, ancak hala güvenlik riskleri olabilir.
