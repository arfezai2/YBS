YÖNETİM BİLİŞİM SİSTEMLERİ
9. Yazılım - 2
9. Yazılım - 2



Birlikte Düşünelim
 
1.      Ofis yazılımlarının bir IDE gibi kullanılması mümkün olabilir mi?

2.      Bir bilgisayar oyunu hangi tür yazılımlara dâhil edilebilir?

3.      Açık kaynak bir yazılımın dezavantaj yaratabileceği durumlar var mıdır?

4.      Günümüz çok bilinen işletim sistemlerinin bazı hizmetleri uygulama yazılımı olarak düşünülebilir mi?

 

 


Başlamadan Önce
 
Bu bölümde yüksek seviyeli bir dilde geliştirilen bir programın bilgisyarın yürütebileceği hale nasıl geldiği ele alınacaktır. Daha önceki bölümde bilgisayarların doğrudan yürütebildiği komutların makine dilinde olduğu ve bunların en düşük seviyeli programlama dilleri oldukları için program yazmanın çok zor olduğuna değinilmişti. Bu bölümde ise yüksek seviyeli dillerle yazılmış programların  Derleyiciler (Compilers) ve Yorumlayıcılar (Interpreters) aracılığıyla nasıl çalıştırıldıkları ele alınacaktır. Bunun dışında yazılım denildiğinde uygulama ve sistem yazılımları olmak üzere iki temel tür ortaya çıkmaktadır. Sistem yazılımlarının içerine işletim sistemleri de girmektedir. Bu bölüm ana hatlarıyla bu kavramları da incelemektedir.

 

 

Giriş
Yazlımlar iki ana başlık altında toplanabilir. Bunlar uygulama yazılımları ve sistem yazılımlarıdır. Uygulama yazılımları belirli amaçlar için geliştirilmiş yazılımlardır. Kelime işlem yazılımları, elektronik tablo yazılımları,  yatırım analiz yazılımları ve proje yönetimi yazılımları bunlara verilebilecek örneklerden bazılarıdır. Sistem yazılımları ise uygulama yazılımlarının çalışabilmesini, donanımın yürütülmesini sağlayan yazılımlardır. Bunlara sıklıkla işletim sistemleri (operating system) de denilmektedir. Daha önce bir sabit diskin sektörlerden oluştuğu, bu sektörlerin numaralarının olduğu ve numaralar vasıtasıyla veriye erişildiğine değinilmişti. Ayrıca söz konusu numaraların bir tabloda tutulduğuna da değinilmişti. Buna göre, sabit diskte pek çok sektöre parçalar halinde bir dosyanın saklandığı varsayılsın. Bu dosyanın açılabilmesi için gerçekleşmesi gereken adımlar sırasıyla; tablonun açılması, tablodan ilgili dosyanın hangi sektörlerde tutulduğunun okunması, bu sektörlerden verilerin alınarak iç belleğe aktarılması biçimindedir. Ancak hiç bir kullanıcı, hangi işletim sistemini kullanıyor olursa olsun, bu kadar çok işi yapmak durumunda değildir. Tek bir komutla, hatta günümüz görsel işletim sistemlerinde bir tıklamayla bu işlerin hepsi gerçekleşmektedir. Yalnızca kullanıcılar doğrudan sabit diskte depolanmış veriye erişmemekte, uygulama yazılımları da buna ihtiyaç duymaktadır. Örneğin kelime işlem yazılımıyla yazılan her bir kelimenin, sabit diskte söz konusu yazılımın biçimine uygun olarak depolanması gerekebilir. Uygulama yazılımı, bu depolama işini kullanıcının talimat vermesine benzer biçimde sistem yazılımına talimat vererek yapar. Görüldüğü gibi uygulama yazılımlarının çalışabilmesi için sistem yazılımları gereklidir. Ayrıca günümüz sistem yazılımlarının burada verilen örneğe ilaveten sayısız donanım yürütme fonksiyonu vardır.

9.1. Derleyiciler (Compilers) ve Yorumlayıcılar (Interpreters)
Bilindiği gibi bilgisayarların anlayabildiği tek dil makine dilidir. Bu sebeple diğer dillerde yazılan programlar tercüme edilmelidir. Böylece daha üst seviyeli herhangi bir dilde yazılmış olan programın tercüme edilmemiş hali kaynak kod (source code) olarak adlandırılır. Kaynak kodun tercüme edilmesi iki yöntemle gerçekleşir: derleme ve yorumlama.

Derleme daha fazla rastlanılan bir yöntemdir. Buna göre kaynak kod tercüme edilip amaç kod (object code) elde edilir. Amaç kod makine dilindedir. Bu dönüşümde önce kaynak koddaki gereksiz yazımlar çıkarılıp standart hale dönüştürülür. Her programcı kendi alışkanlıklarına göre kodlama yapmakta, bazı hatırlatıcı notlar yazmaktadır. Kaynak kod tercüme edilmeden önce standart bir hale dönüştürülür ve programcının yazmış olduğu hatırlatıcı notlar ayıklanır. Bunun ardından yazım hata denetimi yapılır. Bir hata bulunmazsa çalışmaya hazır amaç kod oluşturulur. Fakat hata çıktığında uyarı verilerek süreç kesilir. Bilindiği gibi amaç kod anlaşılması son derece zor bir yapıya sahiptir ve kolaylıkla değiştirilemez. Bu nedenle günümüzde tüm yazılım satıcıları, yazılımlarını derleyerek çalışabilir amaç kodlar halinde satmaktadırlar. Bunun sebebi telif hakkına sahip oldukları ürünün başkası tarafından değiştirilerek kullanılmamasıdır. Çünkü kaynak kod üzerinde herhangi bir programcı kolaylıkla değişiklik yapabilir.

Yorumlayıcı ise derleyicinin tüm kaynak kod için yaptığı işi her bir komut için yapar. Buna göre bir komut üzerinde hata denetimi yapılır. Eğer hata yoksa amaç koda dönüştürülerek derhal çalıştırılır. Ardından bir sonraki komut için aynı süreç tekrarlanır. Kaynak kod derleyicilerin yaptığı gibi baştan sona önceden denetlenmediği için eğer varsa hata olan kısma kadar çalışıp orada kesilmektedir. Microsoft Office Macro ve pek çok Java uygulaması için yorumlayıcılar kullanılmaktadır.

9.2. Uygulama Yazılımları
Daha önce de değinildiği gibi uygulama yazılımları belirli bir amaca hizmet eden üretkenliğe önemli etkileri olan yazılımlardır. Bu tür yazılımlar bazen programcı olmayan kişiler tarafından dahi geliştirilebilir. Hemen ifade etmek gerekir ki programcı olamayan bir kişinin yazılım geliştirmesi için başka bir uygulama yazılımını kullanıyor olması gerekmektedir. Günümüzde organizasyonlar uygulama yazılımlarını iki biçimde temin etmektedirler. Bunlardan ilki herhangi bir satıcının genel amaçlı geliştirdiği yazılımı satın alıp işletmede kullanmaktır. Özellikle ofis yazılımları bu gruba girmektedir. Örneğin kelime işlem, elektronik tablo ve ajanda yazılımları bu türdendir. Ayrıca, organizasyonun iş yapısına göre kendisinin veya profesyonel bir yazılım geliştiricisinin yeni bir yazılım üretmesiyle ya da mevcut yazılımı organizasyona uyarlamasıyla da karşılaşılabilmektedir. Bunlara örnek olarak stok takip ve üretim planlama gibi yazılımlar verilebilir. Uygulama yazılımlarını temel olarak beş başlık altında incelemek mümkündür [Oz-2006].

·         Ofis yazılımları

·         Çoklu ortam (multimedia) yazılımlar

·         Grup yazılımları (Groupware)

·         Sanal gerçeklik yazılımları

·         Üç boyutlu coğrafi yazılımlar

Ofis yazılımları adından da anlaşılabileceği gibi ofis çalışanlarının üretkenliğini arttırmaya yönelik genel amaçlı yazılımlardır. Bu yazılımların içerisinde her tür yazışmaların yapılabilmesi için kelime işlemciler yer almaktadır. Ayrıca basit hesaplamaların yanı sıra karışık matematiksel, istatistiksel, finansal vb. hesaplamaları yapan, hatta bazı optimizasyon problemlerini çözen [bkz. Esen-2008] ve bunları raporlarla destekleyen elektronik tablo yazılımları da bu gruptadır. Çeşitli toplantılar, müşteri görüşmeleri vb. durumlarda yapılacak sunumları zenginleştiren ve kolaylaştıran sunum yazılımları ve çeşitli grafik tasarım yazılımlarını da bu gruba dâhil etmek gerekir. Bunların dışında küçük çaplı veri tabanı yönetimi yazılımları, ofis çalışanının kendi çalışmalarına göre ihtiyaç duyduğu verileri belli bir düzene göre saklamasını ve bunları enformasyona dönüştürebilmesini kolaylaştıran ofis yazılımlarındandır. Çalışanın herhangi bir projenin ilerleme sürecini takip edebilmesini sağlayan proje yönetimi yazılımlarına işler; sıralarına, beklenen tamamlanma sürelerine ve birbirleriyle olan bağlantılarına göre girilebilir ve buradan projenin yürütülmesi izlenebilir.

Ofis yazılımları her ne kadar genel amaçlı yazılımılar olsalar da çok özel amaçlara yönelik uygulamaları da olabilmektedir. Başka bir ifadeyle iyi bir ofis yazılımı kullanıcısı bunu kendisine göre özelleştirerek profesyonel bir araç yaratabilir. Öyle ki Shakespeare ve ark. [2006] MS Excel ofis yazılımını kullanarak sağlık alanında yapılan bilimsel araştırmalarda kullanılabilecek bir araç geliştirmişlerdir. Araştırmacılar örnek kütleler üzerinde uygulanan tedavilerin ana kütleyi ne ölçüde doğru temsil edebileceğini incelemek için ofis yazılımında çeşitli istatistiklerden yararlanmışlardır. Böylece bir ofis yazılımının bilimsel amaçlı çalışmalarda bile başarıyla kullanılabileceğini göstermişlerdir.

Görüntü, ses ve resim gibi farklı veri türlerini ele alan programlara çoklu ortam yazılımları denir. Eğitim alanında sıklıkla kullanılır. Bir öğrencinin daha etkileşimli çalışabilmesini sağlayan yazılımlar bunlardandır. Kimya çalışan bir öğrenciye laboratuar ortamının sağlanması zordur. Ancak bir kimyasal tepkime sesli ve görüntülü olarak canlandırılabilir. Aynı şekilde bir pilotun temel eğitimi çoklu ortam yazılımlarında uçağın canlandırılmasıyla yapılabilmektedir. Sunum programları aynı zamanda çoklu ortam yazılımlarıdır. Böylece sunumlar görüntü, resim ve seslerle zenginleştirilebilmektedir.

Grup yazılımları ile birbirinden farklı yerlerdeki kullanıcılar İnternet aracılığıyla aynı ortamda bir araya gelmektedirler. Bunların çoklu ortam özelliklerine de sahip oldukları sıklıkla gözlemlenir. Örneğin Kidrobot isimli işletme plastik oyuncak üretmektedir. Oyuncaklar altı farklı görüş açısından tasarlanmaktadır. Tasarımcılar Amerika Birleşik Devletleri’ nde bulunurken üretim Çin’ de gerçekleşmektedir. Ancak mühendisler grup yazılım aracılığıyla birlikte çalışabilmektedirler [Oz-2006].   

Sanal gerçeklik yazılımları daha az kullanım alanı bulan, nispeten güçlü bilgisayarlar gerektiren yazılımlardır. Bu yazılımları kullananlar aynı zamanda özel gözlük, eldiven ve kulaklık gibi donanımlara ihtiyaç duyarlar. Bazen üzerinde durulan bir hareket düzlemi de gerekebilmektedir.  Açıkça anlaşılabildiği gibi kullanıcı sanal gerçekliği yaşayabilmektedir. Üç boyutlu görüntülere temas edebilmekte ve sesleri duyabilmektedir. Özellikle inşaat, makine ve araçların tasarım-planlama maliyetlerine önemli faydalar sağlarlar.

Üç boyutlu coğrafi yazılımlar sanal gerçeklik yazılımlarına çok benzerler. Ancak ilave donanımlarla etkileşim sağlamak mümkün değildir. Örneğin bir şehri üç boyutlu olarak incelemek mümkünken, eldiven vasıtasıyla bir kapının kolu çevrilerek açılamaz. Özellikle küresel konumlandırma sistemleriyle desteklenerek kullanılmaları sonucunda insanların sanal olarak farklı coğrafyalarda dolaşabilmeleri mümkün olabilmektedir. Henüz gelişiminin başlarında olan bu tür yazılımlarla bazı şehirlerde ve üniversite kampüslerinde üç boyutlu olarak dolaşmak mümkündür [bkz. Geosim Systems Ltd.-2008].

9.3. Sistem Yazılımları
Sistem yazılımları rutin işlemleri yapan programlardır ve bunlar çoğunlukla donanımın yürütülmesini kapsamaktadır. Kullanıcı için sunulan ara yüzler, dosyalama ve bellek yönetimi gibi işler bu türdendir. Daha önce değinildiği gibi bir yazılımın depolama cihazlarına dosya (veya veri) saklaması zor bir iştir. Dolayısıyla bu tür işler için sistem yazılımlarından yararlanılır. Bununla birlikte özellikle günümüz görsel uygulama yazılımları için kullanıcı ara yüzlerinin oluşturulması da zordur. Bilindiği gibi bir pencere binlerce farklı renkteki görüntü öğesinin bir araya gelmesiyle oluşur. Bu nedenle uygulama yazılımının kullanıcıyı da tatmin edecek düzeydeki bu tür ara yüzleri sunabilmesi için programcıların uygulama yazılımının amacından saparak görsel unsurlara zaman harcamasına neden olacaktır. Uygulama yazılımlarının böyle rutin işlerle uğraşmayarak kendi belirli görevine odaklanabilmesi için sistem yazılımları ile yardımlaşması söz konusudur. Hemen belirtmek gerekir ki sistem yazılımlarını yalnızca uygulama yazılımları kullanmaz. Örneğin sabit disk üzerinde yer alan dosyalar için yapılan çeşitli yedekleme, bakım ve onarma işlemleri sistem yazılımları tarafından yapılır.  Her ne kadar bu işlemler günümüz işletim sistemlerinin çoğu tarafından yapılabiliyor olsa da bazen özel sistem programları kullanılabilmektedir. Çoğunlukla sistem yazılımıyla işletim sistemi karıştırılmaktadır. Bir işletim sistemi bir sistem yazılımıdır. Ancak her sistem yazılımı işletim sistemi değildir. Örneğin dışardan izinsiz müdahaleleri engellemek maksadıyla kullanılan güvenlik yazılımları bunlardandır. Ayrıca sabit disk üzerinde işletim sistemiyle yapılamayan işleri veya mevcut bazı işleri daha kolay yapabilmek için kullanılan yazılımlar da sistem yazılımı olarak adlandırılır.  

9.3.1. İşletim Sistemleri
İşletim sistemleri donanımı yürüten en temel yazılımlardır. Dolayısıyla bunlar en önemli sistem yazılımlarıdır. Bir işletim sistemi en temel görevleri yerine getirir. Klavyenin bir tuşuna basılmasıyla veya farenin hareket ettirilmesiyle yapılan girdi aslında bir sinyalden ibarettir. Bunu anlamak ve girdiyi ilgili uygulama yazılımına yönlendirmek işletim sisteminin görevidir. Benzer bir biçimde oluşan çıktıyı yazıcı veya ekran gibi çıktılara sinyaller biçiminde göndermek te işletim sisteminin görevidir. Açıkça görüldüğü gibi bilgisayar donanımıyla doğrudan iletişim halindedir. Donanıma daha yakın olabilmek için düşük seviyeli programlama dilleri kullanılır. Dolayısıyla işletim sistemleri çevirici dil ve C programlama diliyle geliştirilmektedir [Oz-2006].

Bir uygulama yazılımı nadiren donanıma doğrudan erişir. Genellikle uygulama yazılımlarının donanıma erişimi işletim sistemi vasıtasıyla olmaktadır. Şekil 1’ de bu durum temsil edilmektedir. Bunun da ötesinde günümüz işletim sistemlerinin çoğu çeşitli güvenlik sebepleriyle uygulama yazılımlarının doğrudan donanıma erişmesine izin vermezler.

 

 

Şekil 1 Uygulama yazılımları ve işletim sistemleri

Genel olarak günümüz işletim sistemlerinden beklenen temel özellikler şu şekilde sıralanabilir [Oz-2006]:

·         Kullanıcı ara yüzleri (User Interface),

·         Bellek tahsisi (memory allocation),

·         Tak ve kullan (plug and play),

·         Artan işletim sistemi hizmetleri.

Kullanıcı ara yüzleri bir bilgisayarla kullanıcı arasında iletişimi sağlayan unsurdur. Bunlar artık işletim sistemlerinin görselleşmesi nedeniyle grafik kullanıcı ara yüzleri (graphical user interface veya GUI) olarak ta adlandırılmaktadır. GUI’ ler pencereler, menüler ve düğmeler gibi kullanılması kolay görsel öğeler sunarlar. Eski işletim sistemleri komutların klavyeden yazılmasını gerektirmekteydi.

Bellek Tahsisi programların depolama cihazlarından iç belleğe yerleştirilmesini ve bunların ihtiyaç duydukları alanın düzenlenmesini kapsamaktadır. En çok bilinen işletim sistemlerinden Win32 ve win64 iç belleği iki parçaya ayırır: yığıt (stack) ve yığın (heap). Yığıt belleğe yüklenen programların adreslerinin ve dizi biçimindeki değişkenlerin başlangıç adreslerinin bulunduğu yerdir. Bununla birlikte her bir işlem için bir yığın kullanılır. Bunlar işlemin gerek duyacağı bellek havuzudur. Yığınlarda veriler sayfalar halinde tutulur. Eğer iç belleğin kapasitesi yetmezse anlık olarak ihtiyaç duyulmayan sayfalar sabit disk gibi depolama cihazlarında saklanır. Böylece depolama cihazlarının iç bellek gibi kullanılmasıyla sanal bellek elde edilmiş olur [bkz. Hart-2001].

Tak ve kullan özelliği bir donananım bileşeninin ilave edildiğinde işletim sistemi tarafından derhal tanınması ve kullanılabilmesini sağlar. Harici depolama cihazı, taşınabilir bellek veya yeni bir görüntü kartı gibi ilave donanım bileşenlerinin işletim sistemi tarafından kullanılabilmesi için genellikle cihazın üreticisinin sunmuş olduğu sürücü (driver) de gereklidir. Bir sürücü cihazı yürüten bir programdır. Dolayısıyla işletim sistemi söz konusu sürücüye zaten sahip olmalı veya Web üzerinden onu temin edilebilmelidir.

Artan işletim sistemi hizmetleri özellikle güvenlik ile ilgili sorunların artması sonrası ortaya çıkmıştır. Günümüzde pek çok işletim sistemi ağ üzerinden veri göndermeyi, veri almayı ve Web sayfalarındaki işlemleri daha fazla denetlemektedir. Ayrıca işletim sistemleri kullanıcı ve şifresi olmaksızın bir dosya üzerinde işlem yapılmasını engellemektedir. Bu hizmetler eskiden farklı programlar tarafından verilmekteydi.

İşletim sistemlerinin sayıları her geçen gün artmaktadır. Öyle ki bir grup programcı bir araya gelerek kendi işletim sistemlerini geliştirebilmektedirler. Ancak kuşkusuz ki bu işletim sistemlerinin hepsi kullanıcılar tarafından kabul görmemektedir. Günümüzde en fazla bilinen işletim sistemleri Tablo 1’ de gösterilmektedir.

Tablo 1 En çok bilinen işletim sistemleri

İsim

Geliştiren

Kullanıldığı Bilgisayar(lar)

Linux

Linus Torvalds ve diğer kişiler-şirketler

Kişisel bilgisayarlar, temel sunucular

Mac OS X

Apple Computer

Macintosh

MS-DOS

Microsoft

Kişisel bilgisayarlar

NetWare

Novell

Genellikle ağ sunucuları

OS/400

IBM

IBM AS/400

OS390

IBM

IBM Ana bilgisayarları

Palm OS

Palm

Elde tutulabilir bilgisayarlar

Solaris

Sun Microsystems

Sun ve diğer bilgisayarlar

UNIX

AT&T ve diğer yazılım şirketleri

IBM, Macintosh, Sun ve diğer bilgisayarlar

Windows 95, 98, Me, NT, 2000, XP, 2003, Vista

Microsoft

Kişisel bilgisayarlar

Windows CE

Microsoft

Elde tutulabilir bilgisayarlar

 

Günümüzde ortaya çıkan yeni bir işletim sistemi türü ise Web tabanlı işletim sistemidir (WebOS). Artık hemen her yerden İnternet erişimi mümkün olduğundan bu tür işletim sistemleri bir sunucuda bulunur ve standart bir işletim sistemi hizmetlerini tarayıcı üzerinden sağlamaktadır. Böylece tek ihtiyaç yerel bilgisayarın İnternet bağlantısının olmasıdır. Bunun dışında hiçbir CD, disk veya DVD aracılığıyla bilgisayara işletim sistemi, uygulama veya sürücü yükleme ihtiyacı ortadan kalkmaktadır. Ancak bu tür işletim sistemlerinde güvenlik sorunları artmaktadır ve henüz fazla kullanım örneği yoktur [bkz. Curran-2007].

Ayrıca sistem yazılımlarının yalnızca bilgisayar donanımını idare eden yazılımlar olduklarını düşünmek yanlış olur. Günümüzde birçok gelişmiş cihazın içerisinde sistem yazılımı bulunmaktadır. Bu tür cihazlara örnek olarak uçaklardan hemen herkesin evinde bulunan çamaşır makinelerine kadar örnekler verilebilir. Öyle ki bazı arabalarda söz konusu yazılımlar kritik durumlarda fren, vites ve motoru kontrol etmektedir. Bazılarında savrulmayı algıladığında gücü farklı tekerleklere dağıtmaktadır. Bu tür sistemler milyonlarla ifade edilen satırdan oluşan yazılımlar olabilmektedir [bkz. Bühler ve Wegener].  

9.4. Açık Kaynak Yazılımlar
Ticari amaçlı geliştirilen ve işletmelerde kullanılan yazılımların çok büyük bir kısmı bir bedel karşılığında satılmaktadır. Ancak her yazılımın bir bedeli olduğu çıkarımını yapmak yanlıştır. Bazı yazılımlar bedelsiz olarak elde edilebilir. Bu tür yazılımların hemen hepsi aynı zamanda açık kaynak yazılımlardır. Buna göre bir yazılımın geliştirildiği programlama dilindeki kaynak kodları da yazılımla birlikte temin edilebiliyorsa buna açık kaynak yazılım denilir. Görüldüğü gibi bedelsiz yazılımın açık kaynak olacağı söylenemeyeceği gibi açık kaynak bir yazılımın bedelsiz olduğunu da söylemek doğru olmayacaktır. Bazı yazılımlar özellikle belirli bir süre boyunca daha fazla kullanıcıya ulaşabilmek için bedelsiz temin edilebilir. Ancak bu tür yazılımlar daha sonra ücret karşılığında temin edilebilmektedir. Bazı yazılımlar ise yapılan sözleşme gereği alıcıya kaynak kodlarıyla birlikte teslim edilir. Kuşkusuz böyle bir sözleşme daha maliyetli olacaktır.

Aslında günümüzde açık kaynak yazılım dendiğinde İnternet aracılığıyla herkesin temin edebildiği ve kaynak kodları açık yazılımlar akla gelmektedir. Bu tür yazılımların en büyük avantajı herkes tarafından erişebildiği için daha fazla programcı tarafından kusurlarının bulunarak düzeltilebilmesidir. Programcıların bir bedel almaksızın bu tür gayretler içinde olmalarının nedeni şöhret sahibi olabilmek ve kişisel tatmindir. Örneğin Linux işletim sistemi başlangıçta Linus Torvalds adındaki bir öğrencinin kendi kullanımı için geliştirdiği bir işletim sistemiydi ve programcı bunun için hiçbir zaman bir bedel istememiştir. Bununla beraber sonraları çeşitli programcıların yapmış olduğu katkılarla çoğu ticari işletim sistemiyle kıyaslandığında daha az kusurlu bir hale gelmiştir. Öyle ki ilk zamanlarda günler itibariyle yeni yamalar İnternet aracılığıyla sunulmaktaydı. Böyle bir gelişim bir şirketin kendi bünyesinde yer alan sınırlı sayıdaki ekiple kıyaslanamayacak derecede yararlı olmaktadır. Her ülkeden, kültürden ve daha ötesi sınırsız sayıdaki bakış açısından katkılar yapılmaktadır. Ancak bu tür yazılımların dezavantajlı yönleri de vardır: her şeyden önce arkasında sözleşme yapılacak bir firma yoktur. Dolayısıyla dışardan bakım hizmeti almak mümkün olamadığı gibi bir garanti kapsamına da girmemektedirler. Her şeye rağmen günümüzde açık kaynak yazılım kullanımı hızla artmaktadır. Hatta bazı ülkelerde resmi kurumların açık kaynak yazılım kullanması kararları alınmaktadır.  

9.5. Yazılım Seçiminde Göz Önünde Bulundurulması Gereken Unsurlar
Juergens [1999] yazılımın, donanımla ve kullanıcıyla bütünleşmesinden sonra değiştirilebilmesinin neredeyse imkânsız olduğunu, dolayısıyla da çok önemli olduğunu savunmuştur. Bu sebeple yöneticilerin uygun yazılımı seçerken çok dikkatli olmaları gerekmektedir. Buna göre bir programdan ne beklendiği açıkça tanımlanmalıdır. Bu beklentiler iş gereksinimleri, kültürel gereksinimler ve performans gibi bileşenlerden meydana gelmektedir [Oz-2006].

Yazılım seçiminde etkili olan unsurlar, kurumsal kaynak planlama gibi büyük çaplı yazılımlar söz konusu olduğunda çok daha karmaşık bir hal almaktadır. Üstelik bu tür yazılımların fiyatları çok yüksek olduğundan hata toleransı da oldukça düşmektedir. Ayrıca yazılımın fayda-maliyet analizi yapılırken çoğu durumda maliyeti doğru belirlenememektedir. Analizler doğru yapılamama riskiyle karşı karşıya kalmaktadır [İlter-2007]. Buna rağmen yazılım seçiminde aşağıdaki unsurlar göz önünde bulundurulmalıdır:

·         İhtiyaçların karşılanma oranı,

·         Kullanmasını öğrenme süresi,

·         Kullanılan diğer yazılımlarla uyumluluk,

·         Satıcı firmaya olan güven,

·         Bakım ve teknik destek imkânları,

·         Maliyet.

 


Bölüm Özeti
Bu bölümde, ağırlıklı olarak enfprmasyon sistemlerinde çokça ararlanılan uygulama yazılımlarına yer verilmekle birlikte, özellikle sistem yazılımları ve açık kaynak yazılımlara da değinilmiştir.

 


Kaynakça
Bühler O., Wegener J., “Evolutionary functional testing”, Computers & Operations Research 35, 3144 – 3160, 2008.

Curran K., “WebOS - Moving the Operating System to the Web”, Multimedia Information & Technology 33 (3), 80, 2007.

Esen H. Ö., Yöneticiler için Bilgisayar Destekli Karar Modelleri, Çağlayan Kitabevi, 2008.

Geosim Systems Ltd., http://www.geosim.co.il, 2008.

Hart J. M., Win32 System Programming, Addison Wesley, İkinci baskı, 2001.

İlter H. K., “Bilgi Sistemleri Perspektifinden Kurumsal Kaynak Planlamasi: Etkiler ve Değerler”, İstanbul Ticaret Üniversitesi Sosyal Bilimler Dergisi 11, 1 – 20, 2007.

Juergens, M., Technical Infrastructure, Yayınlanmamıs sunum, Southern California Universitesi, 1999.

Oz E., Management Information Systems, Thomson, Beşinci baskı, 2006.

Shakespeare T. P., Gebski V. J., Thiagarajan A., Lu J., “Development of a spreadsheet for the calculation of new tools to improve the reporting of the results of medical research”, Medical Informatics and the Internet in Medicine 31(2), 121 – 127, 2006.

YÖNETİM BİLİŞİM SİSTEMLERİ
9. Yazılım - 2
Soru 1:
İşletim sistemleri yazılırken hangi diller kullanılır?

(Çoktan Seçmeli)


Düşük seviyeli diller


Yüksek seviyeli diller


Dördüncü nesil diller


Hiçbiri



Soru 2:
Hangisi günümüz işletim sistemlerinden beklenen temel özelliklerden birisi değildir?

(Çoktan Seçmeli)


Kullanıcı ara yüzleri.


Bellek tahsisi


Tak ve kullan


Hepsi de temel özelliklerdendir



Soru 3:
Hangisi bir uygulama yazılımı türü değildir?

(Çoktan Seçmeli)


Linux


Ofis yazılımları


Coklu ortam yazılımları


Hepsi uygulama yazılımı türüdür



Soru 4:
Bir kimyasal tepkimenin sesli ve görüntülü olarak canlandırılabildiği yazılım türü hangisidir?

(Çoktan Seçmeli)


Ofis yazılımları


Çoklu ortam yazılımları


Grup yazılımları


Hiçbirisi



Soru 5:
Derleyici ile yorumlayıcı arasındaki fark nedir?

(Çoktan Seçmeli)


Derleyici her komut için koddaki gereksiz yazımlar çıkarılıp standart hale dönüştürür, hata denetimi yapar ve makina koduna dönüştürür. Yorumlayıcı ise bunları tüm kodlar için yapar.


Yorumlayıcı her komut için koddaki gereksiz yazımlar çıkarılıp standart hale dönüştürür, hata denetimi yapar ve makina koduna dönüştürür. Derleyici ise bunları tüm kodlar için yapar.


Yorumlayıcı kodu optimize eder, derleyici ise makina koduna dönüştürür.


Hiçbiri



Soru 6:
Bir şehrin üç boyutlu olarak incelenebildiği yazılımlar hangi türdendir?

(Çoktan Seçmeli)


Grup Yazılımları


Çoklu ortam yazılımları


Ofis yazılımları


Hiçbiri



Soru 7:
Açık kaynak yazılım nedir?

(Çoktan Seçmeli)


Derlenmiş olarak temin edilen yazılımlardır.


Kaynak kodlarıyla temin edilen yazılımlardır.


Amaç kodlarıyla temin edilen yazılımlardır.


Hiçbiri



Soru 8:
Hangisi yazılım seçiminde göz önünde bulundurulması gereken unsurlardan değildir?

(Çoktan Seçmeli)


Desteklediği donanım


Kullanmasını öğrenme süresi


Satıcı firmaya olan güven


Hepsi göz önünde bulundurulması gereken unsurlardandır.



Soru 9:
Kaynak kod nedir?

(Çoktan Seçmeli)


Ücretsiz temin edilebilen herkese açık kod.


İşletim sisteminin temel kodları.


Üst seviyeli herhangi bir dilde yazılmış olan programın tercüme edilmemiş halidir.


Hiçbiri



Soru 10:
Sistem yazılımları aşağıdakilerden hangilerini yapabilir?

(Çoktan Seçmeli)


Diski yönetir


Rutin işleri yapar


a ve b


Hiçbiri



Soru 11:
Aşağıdakilerden hangisi yazılımlar hakkında doğru bir ifadedir?

(Çoktan Seçmeli)


Uygulama yazılımları donanımın çalışmasını sağlar.


Sistem yazılımları belirli amaçlar için geliştirilmiştir.


Sistem yazılımları olmadan uygulama yazılımları çalışabilir.


Uygulama yazılımları, sistem yazılımlarına talimat verebilir.


Kelime işlem yazılımları sistem yazılımlarına örnek olarak verilebilir.



Soru 12:
Bilgisayarların anlayabildiği tek dil olan makine diline, üst seviyeli dillerde yazılmış bir programın tercüme edilmesi hangi yöntemlerle gerçekleşir?

(Çoktan Seçmeli)


Derleme ve komut satırı


Derleme ve yorumlama


Kaynak kod ve amaç kod


Yorumlama ve işaretleme


Amaç kod ve yorumlayıcı



Soru 13:
Derleyicinin, kaynak kodu işleme yöntemiyle ilgili aşağıdakilerden hangisi doğrudur?

(Çoktan Seçmeli)


Her bir komut için ayrı ayrı işlem yapar.


Kaynak kodu tercüme etmeden çalıştırır.


Yazım hatalarını çalıştırma sırasında kontrol eder.


Telif hakkı koruması sağlamaz.


Kaynak kodu, anlaşılması zor amaç koda dönüştürür.



Soru 14:
Aşağıdaki yazılım türlerinden hangisi, ofis çalışanlarının üretkenliğini artırmaya yönelik genel amaçlı yazılımlar arasında yer almaz?

(Çoktan Seçmeli)


Kelime işlem yazılımları


Elektronik tablo yazılımları


Sanal gerçeklik yazılımları


Proje yönetimi yazılımları


Sunum yazılımları



Soru 15:
Grup yazılımlarının temel işlevi aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Kullanıcıların farklı yerlerden bir araya gelip iş birliği yapmalarını sağlamak


Bilimsel araştırmalarda kullanılabilecek araçlar geliştirmek


Üç boyutlu coğrafi görüntüleme sağlamak


Sanal ortamda kimyasal tepkimeler canlandırmak


Çok güçlü bilgisayarlar gerektiren tasarım yazılımları oluşturmak



Soru 16:
Aşağıdakilerden hangisi bir sistem yazılımının temel işlevlerinden biridir?

(Çoktan Seçmeli)


Görsel kullanıcı ara yüzlerinin tasarımını kolaylaştırmak


Elektronik tablo işlemlerini yürütmek


Sabit disk üzerinde dosya yedekleme ve onarma işlemleri yapmak


Kelime işlemci yazılımları geliştirmek


Sanal gerçeklik uygulamaları oluşturmak



Soru 17:
Aşağıdakilerden hangisi sistem yazılımı ile işletim sistemi arasındaki farkı en iyi açıklar?

(Çoktan Seçmeli)


Sistem yazılımı yalnızca işletim sistemi üzerinde çalışır.


Tüm sistem yazılımları bir işletim sistemi olmak zorundadır.


Sistem yazılımları yalnızca kullanıcı ara yüzlerini yönetir.


İşletim sistemleri, bir sistem yazılımı türüdür ancak tüm sistem yazılımları işletim sistemi değildir.


İşletim sistemleri yalnızca güvenlik yazılımlarını içerir.



Soru 18:
Aşağıdaki seçeneklerden hangisi işletim sisteminin temel görevlerinden biri değildir?

(Çoktan Seçmeli)


Yeni yazıcı modelleri geliştirmek


Girdileri ilgili uygulama yazılımlarına yönlendirmek


Bellek tahsisini yönetmek


Donanım ile uygulama yazılımları arasında köprü kurmak


Çıktıları yazıcı veya ekrana sinyaller biçiminde göndermek



Soru 19:
Web tabanlı işletim sistemlerinin (WebOS) avantajlarından biri aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Gelişmiş grafik kullanıcı ara yüzleri sunması


Bellek tahsisini daha verimli yönetmesi


İnternet bağlantısı olmadan çalışabilmesi


Güvenlik sorunlarının tamamen ortadan kalkması


Yerel bilgisayarda donanım sürücülerine ihtiyaç duyulmaması



Soru 20:
Aşağıdakilerden hangisi açık kaynak yazılımlarının bir avantajıdır?

(Çoktan Seçmeli)


Her zaman bedelsiz olmaları


Daha fazla programcı tarafından incelenip kusurlarının düzeltilebilmesi


Sözleşme yapılabilecek bir firma tarafından geliştirilmiş olmaları


Satış sonrası bakım ve destek garantisi sunmaları


Kullanıcıların sınırlı sayıda erişim hakkına sahip olmaları
