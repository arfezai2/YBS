YÖNETİM BİLİŞİM SİSTEMLERİ
13. Uz İletişim ve Ağ Sistemleri - 4
13. Uz İletişim ve Ağ Sistemleri - 4



Birlikte Düşünelim
 
1.      Aşağı yükleme ve yukarı yükleme gibi iki farklı bant genişliği olmasaydı bu durum herhangi bir soruna neden olur mu?

2.      TCP/IP protokolü ne amaçla kullanılır?

3.      Hareket halinde kullaılan kablosuz ağ protokolleri hangileridir?

 

 


Başlamadan Önce
 
Özellikle günümüzde bir ağa çok çeşitli donanımlardan ve farklı yazılımlardan bağlanmak söz konusu olmaktadır. İlk zamanlarda olduğu gibi yalnızca bilgisayarların birbirine bağlanmasının çok ötesinde bir teknolojiyle karşı karşıyayız. Telefonların, çeşitli oyun platformlarının televizyonların ve hatta araba ve beyaz aşyaların ağa bağlanması söz konusudur. Bunların her birisi farklı yazılımlar tarafından yürütülmektedir. İşte bu kadar çeşitli cihazların ağda birbiriyle haberleşebilmesi için Ağ Protokolleri ortaya çıkmıştır. Yine bu protokollerin devamı olarak dev bir ağ olarak görülmesi gereken Internet ve böylece İnternet Ağ Hizmetleri ihtyiacı ortaya çıkmaktadır. Bu bölümn her iki konuyu derinlemesine ele alacaktır.

 

 

Giriş
İnternet’ in 1990’ lardan itibaren hızla gelişmesiyle birlikte artık günümüzde veri transferi hayatımızın ayrılmaz bir parçası haline geldi. Veri transferi ağ protokolleri denilen belli standartlara göre yapılmaktadır. Kısaca ağ protokolü verinin ağdan nasıl paketlenip, iletileceğini belirleyen, iletilen verinin aslıyla aynı olup olmadığını ve hatalarını denetleyen kurallar bütünüdür.

13.1. Ağ Protokolleri
Protokol kelimesi Yunanca “protocollon” sözcüğünden gelmektedir. Yunanca’ daki bu kelimenin anlamı bir dergi ya da kitabın içindekiler sayfasıdır. İletişim protokolleri açısından ele alındığında ise protokol kurallar bütünüdür. Eğer ağ iletişiminden bahsediliyorsa o zaman ağ protokolü söz konusu olmaktadır. Buna göre her ağın kendi içerisinde iletişim kuralları olacaktır. Bu kurallar veri iletiminin nasıl başlayacağı ve nasıl biteceği gibi standartlar sunmaktadırlar. Birbirinden farklı ağ protokolleri olsa da bunları birbirinin rakibi olarak değil birbiriyle bütünlük içinde görmek gerekir [Oz-2006].

Söz konusu protokoller ANSI, ITU, IEEE gibi bazı organizasyonlar tarafından geliştirilir. Geliştirilen bu protokollere bağlı standartlara da her geçen gün bir yenisi eklenmektedir. Örneğin dizin hizmetleri veren hafif dizin erişim protokolünü (lightweight directory access protocol veya LDAP) kullanan H.350 standardı çoklu ortam konferanslarına ilişkin bilgilerin saklanmasını ve onlara erişimi düzenler. Böylece İnternet’ te görüntü ve sesler rahatlıkla taranabilmektedir. Saltzman ve ark. [2008] özellikle enformasyon iletişim teknolojilerindeki standartları incelemiş, bazı boşlukların olduğunu ve standart geliştirmeye yönelik standartların olmadığını tespit etmişlerdir. Bu sorun için çeşitli önerilerde bulunmuşlardır.

Yerel ağlar, geniş ağlar ve kablosuz ağlar için farklı ağ protokolleri vardır. Ancak bunlar içerisinde özellikle TCP/IP diğerlerine kıyasla çok daha sık karşılaşılan bir ağ protokolüdür.

13.1.1. TCP/IP
İletim kontrol protokolü (transmission control protocol veya TCP) ve İnternet protokolü (Internet protocol veya IP) günümüzde İnternet iletişiminde kullanılan protokollerdir. Aslında protokoller üst üste geçmiş katmanlar olarak görülmelidir. Buna göre en üst katmanda uygulama protokolleri vardır. Bunlar yardımlı metin aktarım protokolü (Hypertext transfer protocol veya HTTP) ve dosya aktarım protokolü (File transfer protocol veya FTP)  gibi kullanıcı düzeyindeki protokollerdir. Örneğin HTTP, Web sayfalarının aktarımını bir tarayıcı aracılığıyla sağlarken FTP, çeşitli yazılımlar vasıtasıyla dosya aktarımını sağlar. Bu katmandaki protokollere uygun olarak düzenlenmiş olan iletilecek veri bir alt katmana, yani TCP veya kullanıcı veri bloğu protokolüne (user datagram protocol veya UDP) iletilir. Daha çok TCP kullanılmaktadır. Buna göre TCP gelen veriyi parçalara ayırır. Her bir parçanın başına alıcıda doğru olarak bir araya getirilebilmesi için sıra numarası koyar. Aynı amaçla kullanılan UDP’ nden ise kısa verilerin gönderilmesinde yararlanılır. Çünkü UDP veriyi parçalara ayırmaz.

İnternet’ e doğrudan bağlı olan bir bilgisayar anasistem (host) olarak adlandırılır. Ancak unutmamak gerekir ki bir yerel ağdaki bilgisayar İnternet’ e doğrudan bağlı değildir. Söz konusu bilgisayar çıkış noktasındaki bir sunucu vasıtasıyla İnternet’ e bağlanır. Görüldüğü gibi İnternet’ e doğrudan bağlı olan anasistem, yani bahsi geçen çıkış bilgisayarı olmaktadır. Bu sebeple anasistemler bazen sunucu olarak ta isimlendirilmektedir. Her anasistemin adresini gösteren bir numara vardır ve bu numaraya IP numarası denilir. Çünkü veri iletimini bir anasistemden diğerine gidene kadar IP kontrol eder. Ancak hemen hatırlatmak gerekir ki numaraların akılda tutulması zorluğundan dolayı, bunlara karşılık gelen isimler kullanılır. Bu isimler alan adı (domain name) olarak adlandırılırlar. Örneğin “istanbul.edu.tr” alan adıdır ve karşılık geldiği bir IP numarası vardır. Alan adı anasistemin adresini göstermemektedir. Dolaysıyla alan adlarının karşılık geldiği IP numaralarının listesi alan adı sistemlerinde (domain name system veya DNS) saklanır. İnternet hizmet sağlayıcılarının DNS’ leri olduğu gibi bazı organizasyonlar kendi yerel ağları içerisinde DNS barındırabilirler.

 

 

Şekil 1 Anasistemlerin TCP/IP’ üne göre iletişimdeki rolleri

Böylece herhangi bir anasisteme ulaşan veri buradan da Şekil 1’ de görüldüğü gibi o anasisteme bağlı istemci aygıta iletilir. Başka bir anlatım biçimiyle, TCP katmanında düzenlenen verinin IP katmanında gideceği adres (veya rota) belirlenmektedir.

Eğer bir yerel ağ yönlendirici üzerinden İnternet’ e bağlanıyorsa o zaman bu ağdaki aygıtların yerel ağdaki IP numaraları önemsizdir. Zira tüm ağın tek bir IP numarası ile İnternet’ e bağlanması söz konusudur. Ancak yönlendiricide bilgisayarların yerel ağ IP numaraları saklanır. Böylece yönlendirici İnternet’ te yaptığı veri iletiminin sonuçlarını doğru bilgisayarlara aktarabilmektedir.

Bir sunucu veya anasistem kalıcı IP numarasına sahip olmak zorundadır. Sürekli değişen bir IP numarası bunların adreslerinin bilinememesi anlamına gelecektir. Dolayısıyla bunlara statik IP numarası verilir. Ancak anasistemlere bağlı bilgisayarların IP numaraları genellikle değişkendir. Anasisteme esneklik sağlamak için kendisine tahsis edilmiş mevcut IP numaraları içinden birisini ataması mümkündür. Bu durum çoğu ev kullanıcıları için geçerlidir. İnternet hizmet sağlayıcı her bağlantıda farklı bir IP numarası verebilmektedir.

13.1.2. Ethernet
Orijinal Ethernet 1970’ lerde Xerox Firması tarafından geliştirilmiştir. Başlangıçta 3 Mbps’ lik Bant genişliğini destekleyen bu protokol sonraları 10 Mbps (10Base-T), 100Mbps (100Base-T veya Hızlı Ethernet), 1Gbps ve 10 Gbps’ a (Gigabit Ethernet) kadar bant genişliklerini destekler hale gelmiştir. İki damarlı veya eş eksenli kablolar Ethernet tarafından kullanılmaktadırlar. Yerel ağlarda sıklıkla tercih edilen bir protokoldür. Uluslararası Elektrik ve Elektronik Mühendisleri Birliği (IEEE) tarafından sunulan ve IEEE 802.3 olarak bilinen standartlar Ethernet 1.0’ a dayanmaktaydı [Cisco-2003].

Ethernet mücadeleci bir protokol olarak bilinir [Oz-2006]. Bunun sebebi ağ üzerindeki tüm aygıtların, diğerlerinin iletim sürelerine karşı mücadele vermesinden kaynaklanmaktadır. Her bir aygıt ağda iletim olup olmadığını devamlı olarak gözler. Bununla beraber taşıyıcı algılama çoklu erişim (carier sense multiple access veya CSMA) ve çakışma önleme (collision detection veya CD) protokolü (kısaca CSMA / CD) iletimde hiçbir çakışmanın olmamasını garanti eder. Başka bir ifadeyle, hiçbir aygıt diğerininkine zarar vermeden veri iletmek için ağın boşalmasını bekler.

Bilindiği gibi bilgisayarların yerel ağ bağlantılarının sağlanabilmesi için kullanılan ağ kartları, Ethernet kartı olarak ta bilinmekteydi. Bu kartların her birine üretim esnasında verilmiş olan 48 bitlik bir adres vardır. Bu adres tektir ve yerel ağ içerisindeki erişimler gerçekte bu adres kullanılarak gerçekleşir. Bu adres ortam erişim kontrolü (media access control veya MAC) olarak adlandırılır [Çölkesen-2006].

13.1.3. Kablosuz Ağ Protokolleri
Bilindiği gibi kablosuz ağ cihazları radyo dalgaları aracılığıyla sayısal veri iletir. Başka bir ifadeyle, radyo dalgalarında bit’ ler iletilmektedir. Bu işi yerine getirmek için cihazlar bazı protokollere bağlı olarak farklı frekanslar kullanılırlar. Söz konusu kablosuz ağ protokolleri kablosuz bağlılık, mavi diş, dünya çapında mikrodalga erişim için bir arada çalışılabilirlik (worldwide interoperability for microwave access veya WiMAX) ve mobil geniş bant kablosuz erişim (mobile broadband wireless access veya MBWA) şeklinde sayılabilir.

13.1.3.1. Kablosuz Bağlılık Protokolü
Kablosuz bağlılık, orijinal isminin kısaltması olan “Wi Fi” ile daha çok bilinmektedir. Bu ağ protokolü IEEE 802.11 ailesi standartları olarak ta adlandırılmaktadır. Görüldüğü gibi “ailesi” kelimesi kullanılmıştır. Bunun sebebi birden fazla standart oluşu ve bunların hepsinin IEEE 802.11 çatısı altında yer almasıdır. Bunlardan IEEE 802.11b standardı yaklaşık 100 metrelik bir alanda ve 11 Mbps’ lik bant genişliğinde kablosuz iletişimi destekler. Bir diğer standart IEEE 802.11g aynı mesafede fakat 54 Mbps’ lik bant genişliğini desteklemektedir. Her iki protokole uyumlu cihazlar bir ağ içerisinde bir arada kullanılabilir. Fakat b türü cihazlar g türü cihazlarla aynı bant genişliğini destekleyemediği için aralarındaki iletişim düşük hızda (en fazla 11 Mbps) olur. Bu protokol 2.4–2.5 GHz’ lik bir bantta radyo frekansı yayar ki bu mikrodalga fırınlarla aynıdır. Ayrıca, Wi Fi devamlı olarak en iyi frekansı arar. Böylece diğer kablosuz aygıtlarla çakışmalar asgariye iner. Buna rağmen IEEE 802.11a standardı çakışmaların önlenmesi için başka bir seçeneği sunmaktadır. Bu standardı destekleyen cihazlar 5 GHz’ lik frekans bandı içinde çalışırlar ve bant genişlikleri 54 Mbps’ dir. Fakat bunların kullanım alanları 20 metre ile kısıtlıdır. Gerek 2.4 GHz gerekse de 5 GHz’ lik frekans bantları özel izin gerektirmediğinden her yerde rahatlıkla kullanılabilmektedirler.

Kablosuz ağlarda erişim noktası (access point) önemli iki işleve sahiptir. Bunlardan birincisi bir noktaya kadar erişen radyo dalgalarını güçlendirerek o noktadan daha ileriye aktarabilmesidir. Böylece kısıtlı olan Wi Fi iletişim alanı gerekli miktarda erişim noktası kullanılarak istenildiği kadar genişletilebilir. Ancak kablosuz ağ oluşturulacak bir bölgede erişim noktalarının yerleştirilmesi bir problemdir. Böyle bir problemde değişkenler Jaffres-Runser ve ark. [2008] göre erişim noktası sayısı, erişim noktalarının yerleştirilebileceği konumlar, iletim gücü ve anten gücüdür. Bu değişkenlere bağlı olarak kullanıcı başına düşen bant genişliğini maksimize etmek için araştırmacılar karmaşık bir matematiksel model oluşturmuşlardır.

Erişim noktalarının bir diğer önemli işlevi ise kablosuz olan bir ağı özellikle İnternet gibi kablolu bir ağa bağlayabilmeleridir. Başka bir ifadeyle bunlar yönlendirici özelliğine sahiptirler. Her erişim noktası kendisini tanımlayan bir isme sahiptir. Bu isim hizmet seti tanımlayıcı olarak (service set identifier veya SSID) adlandırılır. Bir bilgisayarın kablosuz ağa, başka bir ifadeyle erişim noktasına bağlanabilmesi için söz konusu ismi bilmesi gerekir.

Erişim noktası gibi merkezi bir yönlendirici cihaz kullanılmaksızın oluşturulan ağlara tasarsız (ad hoc) ağ denilir. Bu tür ağlarda her kablosuz aygıt kendi erişim alanındaki diğer kablosuz aygıtlara veri iletebilir. Ancak erişim alanının dışındaki aygıtlara da veri iletebilmesi mümkündür. Bunu erişim alanındaki aygıtlar üzerinden sağlamaktadır. Başka bir ifadeyle hedefe ulaşana kadar veri düğümden düğüme (aygıttan aygıta) aktarılır. Bazı durumlarda ise tasarsız ağların İnternet’ e bağlantı kurmak veya buna benzer sebeplerle kablolu ağla bağlantısının sağlanması istenebilir. Bu amaçla IEEE 802.11s standardı ile mesh ağlar kullanılabilir. Bu ağlarda düğümden düğüme veri aktarımı olduğu gibi düğümlerden bazıları kablolu ağa da bağlantı kurabilir [bkz. Wang ve Lim-2008].

Kablosuz ağlarda daha önce de değinildiği gibi en önemli sorun güvenliktir. Radyo dalgası ile iletilen veri erişim alanı içerisinde yer alan herhangi bir kişi tarafından alınabilir. Bu sebeple IEEE 802.11a standardı ile güvenlik geliştirilmiştir. Böylece, kablolu eş güvenlik (wired equivalent privacy veya WEP), Wi Fi korumalı erişim (Wi Fi protected access veya WPA)  ve WPA2 protokolleri ile radyo dalgaları ile taşınan veri şifrelenmektedir.

Günümüzde Wi Fi protokolünün desteklediği ağlar oldukça yaygın bir hale gelmiştir. Artık havaalanlarında, alışveriş merkezlerinde, okullarda, pastane ve restoranlarda Wi Fi ağlar sunulmaktadır. Taşınabilir bilgisayarlar ile bu tür yerlerde kolaylıkla ağa girmek mümkündür. Bu ağlar da erişim noktaları aracılığıyla İnternet’ e bağlıdırlar.

13.1.3.2. Mavi Diş Protokolü
Orijinal adı olan “bluetooth” çok daha fazla kullanılmaktadır. Öyle ki çoğu uzman dahi mavi dişi ilk anda anlamakta güçlük çekmektedir. Bu terim Danimarkalı Kral Harald Bluetooth’ un isminden gelmektedir. Kral Bluetooth onuncu yüzyılda birbirinden farklı pek çok kabileyi bir araya getirmeyi başarmıştır. Mavi dişi ilk geliştirenlerin İskandinavya’ lı olmalarının yanı sıra bu protokolün telefon, bilgisayar ve otomobil gibi birbirinden farklı cihazların bağlanabilmesini sağladığından, ilk başta bir kod isim olarak kullanılmıştır. Ancak zamanla bu isim yerleşmiştir.

Çok kısıtlı bir alanda (en fazla 10m) kablosuz iletişimi destekleyen mavi diş protokolü IEEE 802.15 standardı olarak ta bilinmektedir. Bu protokol 2.4 GHz frekans bandında çalışan cihazları destekler. Bant genişliği 1 Mbps’ tır. Daha çok fare, klavye veya mikrofon gibi bilgisayara yakın aygıtların kablosuz olarak kullanılabilmesini sağlamak için kullanılır. Ayrıca cep telefonu ile bilgisayar arasında kablosuz bağlantı sağlanarak özellikle resim, müzik ve görüntü verilerinin iletimi sağlanabilir. Bunlar kısıtlı erişim alanları ve düşük bant genişlikleri nedeniyle daha çok kişisel ağlarda kullanılırlar.

13.1.3.3. Dünya Çapında Mikrodalga Erişim için Bir Arada Çalışılabilirlik Protokolü
Bu protokolün gerek orijinalinin gerekse de Türkçe karşılığının oldukça uzun olmasından ötürü genellikle kısaltması olan WiMAX kullanılır. Ayrıca IEEE 802.16 standardı olarak ta bilinmektedir. Bu kablosuz ağ 110 km’ lik bir erişim alanına kadar genişleyebilmekte olsa da uygulamada 16 km’ nin üzerinde pek kullanılmamaktadır. Bant genişliği 100 Mbps’ a kadar çıkmaktadır. Frekans bandı 2-11 GHz olduğu için lisansının alınması gerekmektedir. Böyle özellikleri destekleyen bir protokol yerel ağlar için kullanılmaz. Bunlar metropolit ağlar için kullanılan protokollerdir. Şekil 2’ te görüldüğü gibi yerel ağların bir yönlendirici aracılığıyla WiMAX ağına bağlanmaları mümkündür. Böylece bir ev kullanıcısı anten yardımıyla kablosuz olarak İnternet’ e bağlanabilir. Filedelfiya gibi Amerika Birleşik Devletleri’ ndeki bazı şehirlerde kullanım örnekleri vardır. Hareket halindeyken ağa bağlanabilmek için özel aygıtlar gerekmektedir. Bununla beraber IEEE 802.16e ve 802.20 standartları özellikle ağa mobil erişimin sağlanabilmesini desteklemektedirler [bkz. Oz-2006].

 

 

Şekil 2 WiMAX protokolüne göre İnternet erişimi

13.1.3.4. Mobil Geniş Bant Kablosuz Erişim Protokolü
Bu daha önce de değinildiği gibi mobil olarak kablosuz iletişimi destekleyen bir protokoldür. Çeşitli cihazlar kullanarak IEEE 802.16 protokolü ile 150 km/s hıza kadar hareket esnasında kablosuz erişim sağlanabilmektedir. Kısa adı MBWA olan mobil geniş bant kablosuz erişim ile söz konusu hız 250 km/s’ e kadar çıkmıştır. Bu sebeple daha çok cep telefonlarında kullanılan bir ağ protokolüdür. IEEE 802.20 standardı olarak ta bilinen bu protokol cep telefonlarına benzer biçimde çalışır. Başka bir ifadeyle sabit kulelere yönlendiriciler yerleştirilir. Bu yönlendiricilerin her birisinin erişim alanı bir hücre gibi düşünülebilir. Böylece en yüksek erişim alanı bu yöntemle elde edilebilmektedir. Bant genişliği 1 Mbps’ nin üzerindedir. Frekans bandı ise 3.5 GHz’ in altında olduğu için lisans alınması gerekmektedir. Bu sayede bir bilgisayar ağı ile yapılan her şeyin telefon ile yapılabilmesini sağlamaktadır. Örneğin dosya iletimi, Web tarama, e-posta gönderme veya alma ve görüntülü konferans bunlara örnek olarak verilebilir. Bu standart henüz gelişimini sürdürmektedir. Tablo 1’ de görüldüğü gibi en geniş kablosuz erişim alanına sahip olsa da mavi dişten sonra en düşük bant genişliğine sahip kablosuz ağ protokolüdür. Bu sebeple de yapılabilecekler daha sınırlı olmaktadır.

Bilindiği gibi VPN kısaca, kiralanan bir hat vasıtasıyla özel bir ağın oluşturulmasıdır. Söz konusu özel ağa hareketli üyelerin dâhil olabilmesiyle ağ hareketli özel sanal ağ (mobile virtual private network veya mVPN) adını alır. Ancak bu ağda VPN kanalının aynısı oluşturulamaz. Çünkü hareketli kullanıcı farklı bir hücreye geçtiğinde IP numarası değişebilecektir. Bu sorun hareketli IP (mobile IP veya MIP) kullanımıyla çözülür. Buna göre MIP’ in iki kopyası olur. Bunlardan birisi kanalın kırılmamasını sağlarken, diğeri de verinin kullanıcıya yönlendirilmesini garanti eder. Hareketli aygıtların işlemci güçlerinin zayıf oluşu, bu aygıtların kullanıcılarının güvenlikle ilgili özel bilgilerinin olmayışı ve bant genişliğinin şifreli veri iletimi için düşük oluşu mVPN’ lerin dezavantajları olsa da bunlara Xenakis ve ark. [2008] çeşitli çözüm önerileri sunmuşlardır.

Tablo 1 Kablosuz ağ protokolleri

Protokol

En Fazla Erişim Alanı

En Fazla Bant Genişliği

Kullanımı

802.11a

19 m

54 Mbps

Yerel Ağ

802.11b

100 m

11 Mbps

Yerel Ağ

802.11g

100 m

54 Mbps

Yerel Ağ

802.15

10 m

1 Mbps

Kişisel Ağ

802.16

50 km

100 Mbps

Metropolit Ağ

802.20

Sınırsız

4 Mbps

Hareketli veri transferi ve İnternet iletişimi

 

 13.2. İnternet Ağ Hizmetleri

Daha önce de değinildiği gibi İnternet bir geniş ağdır. Bu durum İnternet’ te yer alan her türlü doküman, görüntü, ses, resim vb verilerin çeşitli Web sunucuları üzerinde bulunduğu anlamını taşımaktadır. Bu sunuculara bağlanabilmek için, başka bir ifadeyle ağa bağlanabilmek için gereken alternatif yöntemler vardır. Her bir yöntem kullanıcıya sunulan bir İnternet ağ hizmetidir. Böylece, her bir hizmetin kendisine göre ayrı maliyeti bulunmaktadır. Bu maliyetlerle birlikte hizmetlerin sunduğu bant genişliği de değişmektedir. Buraya kadar anlatılanlarla bant genişliği kavramının anlamı çok açıktır: kısaca veri iletim hızıdır. Ancak hemen ilave etmek gerekir ki özellikle İnternet hizmetleri için veri iletimi iki parçaya ayrılmaktadır. Buna göre bir ağa bağlı herhangi bir aygıtın o ağ ile iletişimi iki kanaldan olmaktadır: aşağı akım (downstream) ve yukarı akım (upstream).  Aşağı akım ile ağdan aygıta veri akmakta, yukarı akımlaysa aygıttan ağa veri akımı olmaktadır. Uygulamada yükleme (download) ve yukarı yükmleme (upload) terimleri veri akış yönünü anlatmak için daha çok kullanılır. Buna göre bir bağlantının bant genişliği çoğu İnternet bağlantısı için iki ölçütle açıklanır: aşağı akım hızı ve yukarı akım hızı. Bant genişliğinin böyle iki ölçütten meydana gelmesinin sebebi İnternet’ in ev kullanıcıları tarafından ağırlıklı olarak kullanılmasıdır. Bu nedenle ev kullanıcıları karşı tarafa kısıtlı miktarda veri iletmektedirler. Bunlar da Web sunuculara iletilen isteklerdir. Bununla beraber daha çok veri almaktadırlar. Dolayısıyla sunulan ağ hizmetlerinde genellikle yükleme hızı daha yüksektir. İnternet ağ hizmetleri aşağıdaki gibi sayılabilir [bkz Oz-2006]:

·         Kablo. Kablolu televizyon yayınlarının taşındığı kablolarda aynı zamanda veri de taşınır. Kablo abonede ikiye ayrılır. Biri televizyona yayın aktarırken, diğeri bir modem aracılığıyla bilgisayara bağlanır. Televizyon izleyicilerinin arttığı saatlerde (19:00 – 23:00) bağlantıda yavaşlamalar oluşu dezavantajıdır. Daha çok ev kullanıcılarına uygundur.

·         Sayısal abone hattı. Bu daha önce de değinilmiş olan orijinal isminin kısaltmasıyla (DSL) daha fazla bilinen bir hizmettir. Telefon hatlarının sayısal veri iletebilme yeteneği sunmasıyla ortaya çıkmıştır. Hız 8 Mbps’ a kadar çıkabilir (VDSL2 teknolojisi ile 32 Mbps’ a kadar ulaşmıştır). Ancak ortalama olarak 1.5 Mbps’ tır. Yukarıda değinilen sebeplerden ötürü aşağı ve yukarı akım hızlarının farklı olduğu türe asenkron sayısal abone hattı (orijinal kısaltması ADSL) denir. Bölgesel hizmet verici merkezi ile kullanıcının bilgisayarı arasındaki mesafe iletim hızına olumsuz etki etmektedir. Ev kullanıcıları ve çeşitli organizasyonların yararlandığı bir hizmettir.

·         T1 ve T3 hatları. Bunlar pahalı yüksek bant genişliği sağlayan ağ hizmetleridir. Kullanılan kablonun özelliğinden kaynaklanan bir hız söz konusudur. Zira T1 hattı her birinin bant genişliği 64 Mbps olan 24 kanala, T3 hattı ise 672 kanala sahiptir. Bunlar pahalılıkları nedeniyle bazı işletmeler tarafından tercih edilmektedirler.

·         Uydu. Kablo veya DSL bağlantının sağlanamadığı kırsal veya buna benzer bölgelerde daha çok tercih edilir. Bir çanak anten vasıtasıyla iletişim kurulur. Bant genişliği 45 Mbps’ a kadar çıkabilmektedir.

·         Optik taşıyıcılar. Bunlar çok pahalı ve çok yüksek hızlara ulaşabilen optik-lif kablolarla oluşturulan bağlantılardır. C-1’ den C-3072’ ye kadar çeşitlenmektedirler ki her birisi 51.84 Mbps’ ın katını temsil etmektedir. Örneğin C-1000 50 Gbps’ den fazla bant genişliğine sahiptir. Çok hızlı bağlantıya ihtiyaç duyan işletmeler kullanırlar.

·         Elektrik hattında geniş bant (broadband over power lines veya BPL). Daha önce de değinildiği gibi elektrik taşınan her yere ağ bağlantısı sağlayabilirler. Bu sebeple kablo ve DSL bağlantının sağlanamadığı bölgelerde tercih edilir. Abone elektrik prizine bilgisayarını bağlayabilmektedir. Bant genişliği, DSL’ in bant genişliğini aşmamaktadır. Pek yaygın olarak kullanılmamaktadır.

 


Bölüm Özeti
Gerek kablolu gerekse de kablosuz ağlarda genel bağlantı standartları ve kuralları ele alınmış ve hepsi anlatılmıştır. Ayrıca İnternet bağlantısı için sunulan ve en çok bilinen hizmetler kısaca incelenmiştir.

 


Kaynakça
Cisco Systems Inc., Internetworking Technologies Handbook, Cisco Press, 2003.

Çölkesen R., Network TCP/IP UNIX El Kitabı, Papatya Yayınları, Dördüncü baskı, 2006.

Oz E., Management Information Systems, Thomson, Beşinci baskı, 2006.

Runser J. K., Gorce J. M., Ubeda S., “Mono and multi objective formulations for the indoor wireless LAN planning problem”, Computers & Operations Research 35, 3885 – 3901, 2008.

Saltzman J., Chatterjee S., Raman M., “A framework for ICT standards creation: The case of ITU-T standard H.350”, Information Systems 33, 285–299, 2008.

Wang X., Lim A. O., “IEEE 802.11s wireless mesh networks: Framework and challenges”, Ad Hoc Networks 6, 970–984, 2008.

Xenakis C., Ntantogian C., Stavrakakis I., “A network-assisted mobile VPN for securing users data in UMTS”, Computer Communications, doi:10.1016/j.comcom.2008.05.018, 2008.

 YÖNETİM BİLİŞİM SİSTEMLERİ
13. Uz İletişim ve Ağ Sistemleri - 4
Soru 1:
En geniş alanda geçerli olan kablosuz ağ protokolü hangisidir?

(Çoktan Seçmeli)


Wi Fi


WiMAX


Bluetooth


Hiçbiri



Soru 2:
Erişim noktası gibi merkezi bir yönlendirici cihaz kullanılmaksızın oluşturulan ağlara ne ad verilir?

(Çoktan Seçmeli)


Hizmet seti tanımlayıcı ağ


Wi Fi korumalı erişim ağı


Tasarsız (ad hoc) ağ.


Hiçbiri



Soru 3:
Hangisi devamlı olarak en iyi frekansı arar ve böylece diğer aygıtlarla çakışmalar asgariye iner?

(Çoktan Seçmeli)


Wi Fi


Bluetooth


Ethernet


Hiçbiri



Soru 4:
En kısıtlı alanda geçerli olan kablosuz ağ protokolü hangisidir?

(Çoktan Seçmeli)


Wi Fi


WiMAX


Bluetooth


Hiçbiri



Soru 5:
TCP ile UDP arasındaki fark nedir?

(Çoktan Seçmeli)


TCP kısa veriler için kullanılır, UDP veriyi parçalar bu nedenle daha uzun veriler için kullanılır.


UDP kısa veriler için kullanılır, TCP veriyi parçalar bu nedenle daha uzun veriler için kullanılır.


TCP intenet için kullanılırken, UDP yerel iletişim için kullanılır.


Hiçbiri



Soru 6:
Aşağıdakilerden hangisi mücadeleci bir protokol olarak bilinir?

(Çoktan Seçmeli)


TCP/IP


Wi Fi


Ethernet


Hiçbiri



Soru 7:
Televizyon izleyicilerinin arttığı saatlerde hangisinde yavaşlamalar gözlenebilir?

(Çoktan Seçmeli)


T1 ve T3 hatları


Kablo


Optik taşıyıcılar


Hiçbiri



Soru 8:
Hangisinde iki farklı IP tutulması gerekir?

(Çoktan Seçmeli)


TCP/IP


Ethernet


WiMAX


Hiçbiri



Soru 9:
En yüksek bat genişliğini destekleyen kablosuz ağ protokolü hangisidir?

(Çoktan Seçmeli)


802.16


802.11a


802.15


Hiçbiri



Soru 10:
Aşağıdakilerden hangisi her biri 64Mbps bant genişliği olan 672 kanala sahiptir?

(Çoktan Seçmeli)


T1 hattı


Optik taşıyıcılar


Uydu


Hiçbiri



Soru 11:
Aşağıdakilerden hangisi "protokol" kelimesinin kökeni hakkında doğru bir açıklamadır?

(Çoktan Seçmeli)


Latince'den türetilmiştir


Fransızca bir kelimedir


Yunanca "protocollon" kelimesinden gelmektedir


İngilizce bir terimdir


Türkçeye Arapçadan geçmiş bir kelimedir



Soru 12:
Aşağıdakilerden hangisi ağ protokollerinin işlevlerinden biridir?

(Çoktan Seçmeli)


Ağ bağlantısının hızını belirlemek


Veri iletiminin nasıl başlayacağı ve nasıl biteceği ile ilgili standartlar sunmak


Veri iletimi sırasında sinyal gücünü artırmak


Yazılım lisanslarını düzenlemek


Kullanıcı adı ve şifre kontrolü yapmak



Soru 13:
Aşağıdakilerden hangisi TCP ve IP protokollerinin özelliklerinden biri değildir?

(Çoktan Seçmeli)


TCP, gelen veriyi parçalara ayırır ve her parçaya sıra numarası koyar


IP, verinin gideceği adresi belirler


UDP, veriyi parçalara ayırmaz


TCP, genellikle kısa verilerin iletiminde kullanılır


TCP ve IP, üst üste geçmiş katmanlar olarak görülür



Soru 14:
İnternet’te bir anasistem (host) ile ilgili doğru bir ifade aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Her anasistemin bir IP numarası vardır


Anasistemler, yerel ağdaki bilgisayarlar olup doğrudan İnternet’e bağlanamazlar


Anasistemler, yalnızca alan adı ile tanımlanabilir


Anasistemlerin IP numarası sürekli değişir


Anasistemler, yalnızca IP numarası kullanarak iletişim kurar



Soru 15:
Aşağıdakilerden hangisi Ethernet protokolü ile ilgili doğru bir özellik değildir?

(Çoktan Seçmeli)


Ethernet, 10 Mbps ile 10 Gbps arasında bant genişliklerini destekler


Ethernet, genellikle fiber optik kablolarla kullanılır


Ethernet, yalnızca 48 bitlik adresler kullanır


Ethernet, mücadeleci bir protokol olarak bilinir


Ethernet, IEEE 802.3 standardına dayanır



Soru 16:
Ethernet protokolünde CSMA/CD'nin işlevi nedir?

(Çoktan Seçmeli)


Ağdaki tüm cihazlar arasında veri iletimi sağlamak


Ethernet ağlarında veri paketlerinin boyutlarını belirlemek


Yerel ağda bağlantı hatalarının tespit edilmesi


Aygıtların birbiriyle bağlantı kurabilmesi için sinyalleri güçlendirmek


Aygıtların iletimde çakışmaması için ağın boşalmasını beklemek



Soru 17:
IEEE 802.11b standardı hangi bant genişliğini destekler?

(Çoktan Seçmeli)


1 Mbps


54 Mbps


100 Mbps


1 Gbps


11 Mbps



Soru 18:
Wi-Fi ağlarında, veri şifreleme güvenliği için hangi protokoller kullanılır?

(Çoktan Seçmeli)


TCP, IP


Ethernet, WiMAX


WEP, WPA, WPA2


DNS, HTTP


UDP, TCP/IP



Soru 19:
Mobil geniş bant kablosuz erişim (MBWA) ile sağlanan hız ne kadar olabilir?

(Çoktan Seçmeli)


250 km/s


100 km/s


150 km/s


500 km/s


1,000 km/s



Soru 20:
Hareketli özel sanal ağ (mVPN) kullanımında IP numarasının değişmesiyle ilgili sorun nasıl çözülür?

(Çoktan Seçmeli)


VPN teknolojisiyle


Sabit IP kullanımıyla


Kablolu bağlantı kullanımıyla


Hareketli IP (MIP) kullanımıyla


Yönlendirici aygıtlarla
