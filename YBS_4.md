YÖNETİM BİLİŞİM SİSTEMLERİ
11. Uz İletişim ve Ağ Sistemleri - 2
11. Uz İletişim ve Ağ Sistemleri - 2



Birlikte Düşünelim
 
1.       Kablodan bir seferde yalnızca bir verinin geçmesiyle Ethernet protokolünün mücadeleci bir protokol olarak ifade edilmesi arasında bir ilişki olabilir mi?

2.       Eş zamanlı uydular ile alçak yörüngeli uyduları kıyaslayarak avantaj ve dezavantajlarını açıklayınız.

3.       Kablosuz yerel ağ ile Wi Fi arasındaki fark nedir?

 

 


Başlamadan Önce
 
Ağ sistemlerinin değerlendirilebilmesi için yöneticilerin ağ sistemlerinin bileşenlerini güçleri bakımından değerlendirebilmeleri gerekir. Bu nedenle öncelikle iletim hızının nasıl ölçüldüğünü gösteren bant genişliği ve ağdaki iletim gücüne doğrudan etki eden ağ araçları bu bölümde ele alınacaktır. Birbirine bağlanan bilgisayarların esasen bir ağı oluşturduğunu söyleyebiliriz. Hatta bilgisayardan çok ağ cihazları demek daha doğru olacaktır. Fakat ağı oluşturan söz konusu cihazların sayısı, birbirine bağlanış şekli ve kullanılan teknoloji çeşitlilik gösterecektir. İşte bu çeşitliliğe bağlı olarak ortaya çıkan ağ türleri yine bu bölümde incelenecektir.

 

 

Giriş
Uz iletişim konusunda veri iletiminin hızını temsil eden bant genişliği kavramı son derece önemlidir. Bant genişliği, bir iletim ortamının ya da haberleşme kanalının kapasitesini ifade etmek için kullanılır. Başka bir deyişle bir kanal üzerinde taşınabilecek en fazla frekansa sahip sinyal, kanalın bant genişliğidir. Bant genişliği ne kadar büyükse, belli bir süre içinde aktarılabilecek verinin hacmi de o kadar büyük olur. Veri iletişim kaynaklarındaki veri oranının bit/saniye cinsinden ölçülmesine denir.

11.1. Bant Genişliği ve Ağ Araçları
Çoğu insan BT’ den, nasıl işlediğine dair en ufak bir fikri olmaksızın yararlanır ve bundan da keyif alır. Ancak yüksek eğitimli insanlar için böyle bir çıkarım yapılamamaktadır. Bu gurupta yer alanlar kullandıkları BT’ ni genel hatlarıyla anlamaya ihtiyaç duyarlar. Bunlardan birisi de kuşkusuz ki yöneticiler olacaktır.

Uz iletişim ve bilgisayar ağlarından bahsedildiğinde ilk olarak bant genişliğini tanımlamak gerekir. Bilindiği gibi iletişim telefon teli, televizyon kablosu veya radyo dalgası gibi sinyali taşıyan fiziksel ortamlarda iletilir. Buna göre bant genişliği birim zamanda iletilen veri cinsinden ölçülür ve verinin ne kadar hızlı iletildiğini veren bir göstergedir. Daha önce de değinildiği gibi bilgisayarlar arasındaki iletişim sayısal olduğu için söz konusu gösterge birim zamanda (saniyede) iletilen bit sayısı olarak kullanılır. Bu nedenle bant genişliği bazen iletim hızı (transmission rate) olarak ta isimlendirilmektedir. Saniyedeki bit sayısı anlamına gelen İngilizce “bits per second” teriminin kısaltması olan bps en küçük bant genişliği birimini vermektedir. Buna göre Tablo 1 diğer birimleri göstermektedir.

Tablo 1 Bant genişliği ölçü birimleri

Birim

bps Türünden Karşılığı

Kbps

1.024


Mbps

1.048.576

(1.024 Kbps)

Gbps

1.073.741.824

(1.024 Mbps)

Tbps

1.099.511.627.776

(1.024 Gbps)

 

Özellikle geniş ağlar [bkz. Ayrıt 11.2.3] gibi bazı ağ türlerinde ağ hizmeti veren firmalardan hat kiralanır. Bu hatların kira bedelleri genellikle iki temele göre belirlenir: kapasite temelli ücretlendirme ve kullanım temelli ücretlendirme. Kapasite temelli ücretlendirmede hizmet veren firma bant genişliğine göre sabit bir ücret belirlerken, diğerinde kullanım miktarına göre ücretlendirir. Bunlara ilaveten Guan ve ark. [2008] ortaya ilgi çekici bir fikir atmışlardır. Araştırmacılar diğer ücretlendirmelere göre herkese eşit hizmet verildiğini ve hizmet verici firmanın kaynakları çok yoğun olduğunda herkesin de bundan eşit etkileneceğini savunmuşlardır. Oysa araştırmacıların önerdikleri müzayede yöntemine göre daha fazla bant genişliğine, daha fazla ücret ödemeyi kabul edenlere böyle durumlarda öncelik tanınmaktadır. Aslında araştırmacılar bu yaklaşımla hizmet veren firmanın kazançlarını maksimize etmektedirler. Müzayede yöntemine göre müşterinin temel ücreti, ücret hassasiyeti katsayısı ve en az bant genişliği talebi bilgileri, müşterinin yoğun durumlarda öncelikli olmasını sağlamaktadır. Temel ücret en az bant genişliği için müşterinin ödemek istediği ücret iken, ücret hassasiyeti katsayısı müşterinin en az bant genişliğinin artırılmasında ödemek istediği ilave ücreti temsil etmektedir.

Bir iletişim ortamında bir seferde yalnızca bir veri aktarılabiliyorsa bunlara ana bant (baseband) denir. Telefon teli üzerinden veri aktarımını sağlayan çevirmeli (dial-up) bağlantılar ve Ethernet bilgisayar ağı bağlantıları örnek olarak verilebilir. Öte yandan bir seferde birden fazla farklı verinin aktarılabildiği iletişim ortamlarına geniş bant (broadband) denir. Kablolu televizyon, sayısal abone hattı (digital subscriber line veya DSL), optik-lif (fiber-optic) kablolar ve çoğu kablosuz bağlantı bunlara örnek olarak verilebilir. Kısaca geniş bant çok daha hızlı veri aktarımını sağlamaktadır. Bu sebeple yüklü miktardaki verinin kısa sürede aktarılmasının gerekli olduğu her yerde bu ortamlar tercih edilir.

Bilgisayar ağlarında veri, çeşitli araçlarla aktarılmaktadır. Bu araçlar kablolar gibi elle tutulabilir veya radyo dalgaları gibi elle tutulamaz olabilirler. Veri aktarımı için birçok araç olmakla beraber her geçen gün yenileri de ortaya çıkmaktadır. Örneğin son yıllarda elektrik kablo şebekesinden de yararlanılmaya başlanmıştır.

11.1.1. İki Damarlı (Twisted Pair) Kablo
İki damarlı kabloların ismi, elektromanyetik karışmaları engellemek için birbirinden ayrılmış bakır tellerin iki hat içinde yer almasından gelmektedir. Bunlar hem bilgisayar ağlarında hem de telefon ağlarında kullanılabilmektedirler. Bilgisayarlara Şekil 1’ de görüldüğü gibi RJ-45 girişinden bağlanırlar. Bunlar RJ-11 telefon girişine çok benzer ancak biraz daha geniştirler. Örneksel (analog) iletim[6] için düşünülmüşlerse de sayısal iletim için de kullanılmaktadırlar [Gökçen-2005]. Kurulumlarının ve bakımlarının kolaylığı ile düşük maliyetli olmaları nedenleriyle, özellikle yerel ağlarda bağlantı için en fazla tercih edilen yöntem olmaktadırlar. Bunların da kendi aralarında iki türü vardır: kaplamalı ve kaplamasız iki damarlı kablolar. Kaplamalı kablolar diğerlerine kıyasla elektromanyetik karışıklık veya kirliliğin daha az olmasını sağlamaktadır. Bunların genellikle bant genişliği 100 Mbps’ dir. Ancak çok küçük bir ihtimalle 10 Mbps olanlarına da rastlamak mümkündür. Özellikle elektriksel kirliliğin yüksek olduğu üretim alanlarında kaplamalı iki damarlı kablo kullanımı oldukça yaygındır [Rabiee-1999].

 

 

Şekil 1 İki damarlı kabloların RJ-45 girişi

11.1.2. Eşeksenli (Coaxial) Kablo
Eşeksenli kablolar TV kablosu veya yalnızca “kablo” olarak ta adlandırılabilmektedir. Bunun sebebi kuşkusuz televizyon yayını aktarımında yaygın olarak kullanılmalarıdır. Ancak günümüzde maliyetlerdeki azalmalarla İnternet’ e bağlanmak için de tercih edilen bir yöntem haline gelmiştir. Buna rağmen eşeksenli kablolar, iki damarlı kablolara kıyasla daha pahalı fakat elektriksel kirliliğe karşı yalıtımda daha başarılıdır. Ayrıca bant genişliği de daha fazladır. Öyle ki 200 Mbps’ ye kadar çıkabilirler [Gökçen-2005]. Bunlar aktardıkları sinyalin türüne göre üç gruba ayrılırlar:  Ana bant, geniş bant ve taşıyıcı bant eşeksenli kablolar.

Ana bant eşeksenli kablolar iki damarlı kablolar gibi sayısal sinyalleri aktarırlar. Bunlar daha çok Ethernet kablosu olarak bilinirler. Çünkü ilk olarak Ethernet ağlarında kullanılmışlardır. Geniş bant ve taşıyıcı bant kablolar örneksel sinyalleri aktarırılar. Bu sebeple bir modem; göndermeden önce sayısal veriyi örneksel veriye, almadan önce de örneksel veriyi sayısal veriye dönüştürür. Bunun sebebi; örneksel verinin çok daha uzun mesafelere, elektriksel kirlilikten etkilenmeksizin ve sinyalde bozulma olmaksızın aktarılabilmesidir. Geniş bant birden çok farklı örneksel veriyi aktarabilmektedir. Özellikle televizyon şirketleri aynı anda farklı TV kanallarının verilerini aktarabilmek için geniş bant eşeksenli kablo kullanırlar. Bu sebeple taşıyıcı kablolar geniş bant kablolara göre daha ucuzdurlar [Rabiee-1999].

 

 

Şekil 2 Eşeksenli kablo örneği

11.1.3. Optik-lif Kablolar
Optik-lif kablolar adından da anlaşıldığı gibi bit’ leri temsil etmek için elektrik yerine ışıktan yararlanır. Başka bir ifadeyle kabloda ışık aktarılır. Alıcı ışık ya da ışıksız sürelere göre gelen verinin bir ya da sıfır olduğunu belirler. Bu kablolar cam-elyaf iplikçiklerden meydana gelmektedir. Işık, kızılötesi olduğu gibi görülebilen ışık ta olabilmektedir. Gerek elektromanyetik gerekse radyo frekanslarındaki karışmalar, tabiatıyla bu kablo türlerinde görülmemektedir. Ayrıca bu tür kablolar çok uzun mesafelere çok hızlı veri aktarabilirler. Bant genişlikleri bir kaç Tbps’ ye kadar çıkabilmektedir [Oz-2006]. Gerek kurulumuyla bakımının zorluğu ve maliyeti, gerekse de optik-lif kablonun malzeme maliyeti, iki damarlı veya eşeksenli kablolarla kıyaslanamayacak ölçüde yüksektir [Rabiee-1999].

 

 

Şekil 3 Optik-lif kablo örneği

11.1.4. Radyo ve Uydu İletimi
Radyo frekansı teknolojileri radyo dalgalarını kullanarak havada veya uzayda veriyi taşırlar. Günümüzde kablosuz bağlılık (wireless fidelity veya Wi-Fi) ve mavi diş (bluetooth) gibi çok tercih edilen ağ yapılandırma biçimleri bu türdendirler. Bunlar özellikle YA’ larda daha fazla tercih edilirler. Bununla beraber mikrodalgalar çok uzağa sorunsuz olarak veri iletimini sağlarlar. Öyle ki binlerce kilometre uzaktaki uydulara veriler bu şekilde gönderilir. Dünyanın bir ucundan diğer ucuna veri iletebilmek günümüzde uydular sayesinde son derece kolaylaşmıştır. Örneğin pek çok binanın çatısında çanak antenler görülmektedir. Bu antenler uydudan gelen mikrodalga sinyalleri okurlar. Ancak antenler uygun açıyla uyduya dönük olmak zorundadırlar. Bazı ülkelerde daha sorunsuz veri elde edebilmek için tepelere veya çok yüksek binalara toplu çanak antenler yerleştirildiği görülmektedir. Bunun nedeni söz konusu radyo dalgalarının hava koşullarından etkilenebilmesidir. Örneğin bulutlu, yağmurlu veya karlı havalarda sorunlar olabilmektedir. Her ne kadar uzayla kara arasında iletişim varmış gibi görünse de doğrusu kara ile kara arasında iletişim vardır. Çünkü veri karadan uyduya gönderilir ve karadan aynı veri alınır.

İki uydu türü vardır. Bunlar eş zamanlı yörüngeli uydular (geostationary veya GEO) ve alçak yörünge uyduları (low earth orbit veya LEO) olarak adlandırılır. Eş zamanlı yörüngeli uydular 35.784 km yükseklikte yörüngeye oturduğunda yeri sabit kalır. Başka bir ifadeyle antenler bir defaya mahsus uydunun bulunduğu açıya göre konumlandırıldıktan sonra bir daha müdahale etmeye gerek kalmaz. Fakat bu tür uydular daha uzak mesafede olduklarından 2 – 3 saniyelik gecikme süreleri ortaya çıkmaktadır. Bu aslında televizyon programlarında sıkça rastlanan etkileşimli durumlar için sorun yaratmaktadır. Örneğin sunucu başka bir yerdeki katılımcıya soru sorduğunda, soru 2 – 3 saniye sonra yerine ulaşmaktadır. Bu sorunu alçak yörünge uyduları çözmektedir. Bunlar yaklaşık 800 – 1000 km yüksekliğe yerleşirler. Ancak o yüksekteki bir uydunun dünyanın dönmesine bağlı olarak açısı sürekli değişecektir. Kesintisiz bir iletişimin sağlanabilmesi için alçak yörüngeli uydulardan birden fazla olması gerekmektedir [bkz. Oz-2006].

11.1.5. Elektrik Kabloları
Elektrik kabloları bilindiği gibi en eski bağlantı biçimidir. Ancak bu bağlantıda herhangi bir veri taşınmaz. Bir noktadan başka bir noktaya kullanım maksadıyla elektrik bağlantısı kurulmaktadır. Fakat son yıllarda elektrik kablo şebekesi yalnızca elektrik ihtiyacını gidermek için değil, aynı zamanda veri iletimini sağlamak için de kullanılmaktadır. Amerika Birleşik Devletleri gibi BT’ de ileri ülkelerde kullanılan bu yöntemle veri elektrik dürtüleri biçiminde iletilir. Bu durum kullanım amaçlı elektriğin, veri taşıyan elektrikten ayrılması zorluğunu taşımaktadır. Ancak mühendisler bu zorluğun üstesinden gelebilmişlerdir. En önemli avantajı hemen her yere elektrik taşındığından yüksek bulunabilirliğidir. Geniş bant veri taşımacılığı için çok uygun bir yöntemdir. Tablo 2’ de görüldüğü gibi bulunabilirlik ve bant genişliği ölçütleri dikkate alındığında en iyi araç elektrik kabloları olmaktadır. Ancak elektromanyetik karışıklığa açık olma ölçütüne göre pek tercih edilebilir değildir.

Tablo 2 Ağ araçları

Araç

Bulunabilirlik

Bant Genişliği

Elektromanyetik Karışıklığa Açık Olma

İki damarlı kablo

Yüksek

Düşük – orta

Yüksek

Eş eksenli kablo

Yüksek

Yüksek

Düşük

Optik-lif kablo

Orta

Çok yüksek

Böyle bir sorun yok

Radyo dalgaları

Yüksek

Orta – Yüksek

Düşük (Fakat radyo frekansları karışıklığı olabilmektedir)

Mikrodalgalar

Düşük

Yüksek

Düşük

Elektrik kabloları

Çok yüksek

Yüksek

Yüksek

 

11.2. Ağ Türleri
Veri iletimi, daha önce anlatılmış olan araçlar vasıtasıyla, birbirine bağlı aygıtların bir araya gelerek oluşturduğu topluluk içerisinde gerçekleşir. Böyle bir amaçla oluşan aygıt topluluğu tabiatıyla ağ olmaktadır. Ancak unutmamak gerekir ki bu aygıtlar yalnızca bilgisayarlar değildir. Her ne kadar bazen aygıt yerine bilgisayar kullanılıyor olsa da bir ağ üzerinde çeşitli aygıtlar veri iletir ve alır. Bu nedenle aslında bir bilgisayar ağından bahsedildiğinde, veri iletebilen birbirine bağlı aygıtların temsil edildiği anlaşılmalıdır.

Bilgisayar ağları kendi içlerinde temel olarak üç gruba ayrılırlar. Ancak bazı yazarlar dördüncü bir türü de dâhil etmektedirler. Buna göre söz konusu bilgisayar ağı türleri yerel ağ, metropolit ağ (Metropolitan area network veya MAN), Geniş ağ (Wide area network veya WAN) ve kişisel ağlardır (Personal area network veya PAN) [Oz-2006].

11.2.1. Yerel Ağ
Bunlar birden fazla bilgisayar, yazıcı ve diğer bilgisayar donanımının, bir veya birkaç ofis için birbirine bağlandığı ağ türleridir. Gerektiğinde birkaç ofisin ötesine gidilerek bir bina dâhilinde de yerel ağ kurulmaktadır. En fazla 5-6 kilometre çaplı bir alan dahilinde birden fazla bina da birbiriyle bağlanabilmektedir [Oz-2006]. 

Genellikle işletmelerde veya evde birden fazla bilgisayarın birbiriyle bağlanmasında kullanılır. Ağlarda hemen her zaman bir merkezi bilgisayar çeşitli dosyaların, programların, veritabanının, e-posta’ ların vb. paylaşımını sağlamak için bulundurulur. Bu bilgisayara sunucu denilmektedir. Sunucu aynı zamanda bilgisayarlar arasındaki veri akışını da kontrol eder. Böylece yerel ağ üzerindeki bilgisayarlar birbirlerinin yazıcı ve tarayıcı gibi donanımlarını da kullanabilmektedirler. Hatta söz konusu donanımların doğrudan (bir bilgisayarın aracılığı olmaksızın) ağa bağlı olduğu da görülmektedir.

Yerel ağları kendi içerisinde iki ana başlık altında toplamak mümkündür: kablolu yerel ağlar (KYA) ve kablosuz yerel ağlar (KZYA). Bunlardan KZYA, özellikle kablosuz iletişim teknolojisindeki maliyetlerin hızla düşmesi ve bant genişliklerinin neredeyse kablolu iletişimi yakalamış olması nedeniyle sıklıkla tercih edilmektedir. Bunun en önemli nedeni ise kurulum kolaylığıdır. Bilindiği gibi KYA kurulumu için ağdaki tüm aygıtlara kablo bağlantısının çekilmesi gereklidir. Böyle bir süreç fazlasıyla çekiç-matkap işi gerektirmektedir. Hem uzun sürmekte hem de çevreye gürültü ve toz gibi rahatsızlık vermektedir. Söz konusu durum KZYA için geçerli değildir. Ayrıca KZYA’ larda taşınabilir bir bilgisayar kapsam içindeki herhangi bir yere götürülebilir ve orada ağa bağlı olarak çalışılabilir. Bu nedenle ölçeklenirlikleri oldukça yüksektir. Ölçeklenirlik bir ağın kolaylıkla genişletilebilmesi anlamını taşımaktadır [Oz-2006]. Başka bir ifadeyle kolaylıkla yeni bir aygıt ağa dâhil olabilmektedir. Bununla beraber KZYA’ ların güvenlik zafiyetleri vardır. Her ne kadar günümüz şifreleme teknolojileri çok gelişmiş olsa da hala çok düşük bir risk söz konusu olabilmektedir. Oysa KYA’ da ağa dışarıdan sızılabilmesi imkânsızdır.

Bunlara rağmen KYA kurulumu aslında basittir ve pek çok organizasyon bu tür bağlantıyı da kullanmaktadır. KZYA’ larda bant genişliği ortalama 54 Mbps civarında iken KYA’ larda 100 Mbps’ nin altına pek düşmemektedir. Hemen hatırlatmak gerekir ki KYA’ larda seçilecek kablo hususunda esneklik söz konusudur [bkz. Çölkesen-2006]. Buna rağmen iki damarlı kablolara daha fazlı rastlandığı söylenebilir. 

11.2.2. Metropolit Ağ
Metropolit ağlar genellikle bir şehir ya da büyük bir bölgede yer alan birden fazla yerel ağı birbirine bağlamak için kullanılır. Bazı yazarlar bu tür ağları “kampüs ağ” olarak isimlendirmektedir [bkz. Çölkesen-2006].  Bu tür ağlar 50 kilometre çaplı bir alanı kapsarlar. Uzun mesafeler söz konusu olduğu için daha çok optik-lif kablo kullanıldığı görülmektedir. Ancak metropolit ağların, çok fazla örneğine rastlanmasa da kablosuz bağlanması mümkündür. Aslında Şekil 4’ te görüldüğü gibi burada karma bir yapı olacaktır. Çünkü ağın ana omurgası metropolit ağdır. Başka bir ifadeyle optik-lif kablo kullanılmalıdır. Ancak omurgaya bağlı yerel ağlar vardır ki bunlarda iki damarlı kablo kullanılabilir.

 

 

Şekil 4 Metropolit ağ uygulaması

11.2.3. Geniş Ağ
Geniş ağlar 50 kilometrenin üzerindeki alanlarda bağlantı sağlamak maksadıyla kullanılır. Bunlar genellikle bayiler veya tedarikçiler gibi organizasyon dışındaki unsurlarla iletişim sağlamak için oluşturulurlar. Birden fazla yerel ağın ve metropolit ağın bir araya gelmesi söz konusudur. Geniş ağların genel ve özel amaçlı olduğu haller vardır. Genel amaçlı bir geniş ağa herhangi bir kişi erişebilirken, özel amaçlı ağlara belirli kişiler erişebilmektedir. Organizasyonların oluşturduğu geniş ağlar tabiatıyla özel amaçlı ağlardır. En güzel genel amaçlı geniş ağ örneği ise İnternet’ tir. Böyle uzak mesafeler için genellikle organizasyonlar kendi hatlarını kurmak yerine işletme dışından hizmet alırlar. Söz konusu hizmet hat kiralama biçimindedir ve ikiye ayrılır: genel taşıyıcılar ve değer katkılı ağlar (value-added network veya VAN).

Genel taşıyıcılar herkesin rahatlıkla çevirmeli bağlantı ile bağlanabildiği telefon hatları ve kiralık hatlardır. Hat kiralamada mesafe, kullanım süresi ve bant genişliği kira maliyetini belirler.  Dolayısıyla yönetici bu unsurları dikkate alarak uygun tercihi yapmak durumundadır.

Değer katkılı ağlar ise geliştirilmiş ağlardır. Bunlar özellikle işle ilgili elektronik veri değişimi (electronic data interchange veya EDI) için kullanılır ve özel standartlarla taşınan verinin güvenliği sağlanır. Böylece daha güvenilir bir veri iletişimi sağlanmış olmaktadır. Ancak günümüzde değer katkılı ağların maliyetlerinin fazla oluşu İnternet hizmet sağlayıcılarının (Internet service provider veya ISP) daha fazla tercih edilmesine neden olmaktadır. Şekil 5’ da örnek bir geniş ağ uygulaması görülmektedir [bkz. Çölkesen-2006].

 

 

Şekil 5 Geniş ağ uygulaması

Hemen belirtmek gerekir ki geniş ağ ile bir yerel ağ veya bir metropolit ağ bir başka merkeze (yerel ağ, metropolit ağ, hatta bir sunucu olabilir) bağlanmaktadır. Bu merkez oldukça uzaktadır. Söz konusu merkeze bağlanan tek bir makine olduğunda ise buna uzak bağlantı (remote connection) denir [Çölkesen-2006]. Burada bant genişliği daha düşük olabilmektedir. Örneğin günümüzde evinden İnternet’ e bağlanan kullanıcılar uzak bağlantı yapmaktadırlar.

11.2.4. Kişisel Ağ
Kişisel ağlar elde tutulabilir bilgisayarları hedefleyen bir veya iki kişi arasında iletişim sağlayan kablosuz ağlardır. Bant genişliği düşükle orta arasında değişmektedir ve mesafeleri çok kısıtlıdır (yaklaşık 10 m). Bilindiği gibi cep telefonlarının büyük bir kısmı günümüzde elde tutulabilir bilgisayar grubuna girmektedir. Böyle bir durumda iki cep telefonu arasında kablosuz bağlantı aracılığıyla veri iletimi sağlanabilir. Ardından bu veriler başka bir bilgisayara aktarılabilir [Oz-2006].

 


Bölüm Özeti
Bu bölümde bir ağın gücünün en önemli göstergesi olan bant genişliği incelenmiştir. Bant genişliğine doğrudan etki eden ve ağın yapılandırılmasında kullanılan ağ araçları ele alınmıştır. Daha çok ağdaki cihazların birbirine olan uzaklığı ve konumlarına bağlı olarak çeşitlenen ağ türleri de incelenmiştir.

 


Kaynakça
Çölkesen R., Network TCP/IP UNIX El Kitabı, Papatya Yayınları, Dördüncü baskı, 2006.

Gökçen H., Yönetim Bilgi Sistemleri, EPİ Yayınları, 2005.

Guan Y., Yang W., Owen H., Blough D. M., “A pricing approach for bandwidth allocation in differentiated service networks”, Computers & Operations Research 35, 3769 – 3786, 2008.

Oz E., Management Information Systems, Thomson, Beşinci baskı, 2006.

Rabiee M. M., “Local Area Network (LAN) in Manufacturing”, Journal of Industrial Technology 25, 1-6, 1999YÖNETİM BİLİŞİM SİSTEMLERİ
11. Uz İletişim ve Ağ Sistemleri - 2
Soru 1:
Bant genişliği nedir?

(Çoktan Seçmeli)


Frekans aralığıdır.


Saniyede iletilen bit cinsinden veri miktarıdır.


Ağa dahil olabilecek cihaz kapasitesidir.


Hiçbiri.



Soru 2:
Verinin ışıkla temsil edildiği ve bant genişliği Tbps’ lara kadar çıkan kablo türü hangisidir?

(Çoktan Seçmeli)


Ana bant eş eksenli kablo


Elektrik kablosu


Optik-lif kablo


Hiçbiri



Soru 3:
Eş zamanlı yörüngeli uydular (GEO) ve alçak yörünge uydular (LEO) arasındaki fark nedir?

(Çoktan Seçmeli)


GEO 800-1000 km yüksekliğe yerleştirilirken LEO 35.784 km yüksekliktedir.


GEO 35.784 km yüksekliğe yerleştirilirken LEO 800-1000 km yüksekliktedir.


LEO’ ların mesafe iletiminde 2-3 saniyelik gecikme yaşaması mümkünken GEO’ larda böyle bir durum olmaz.


Hiçbiri



Soru 4:
Gbps = ..... Kbps

(Çoktan Seçmeli)


1 / 1024


1024 * 1024


1 / (1024 * 1024)


Hiçbiri



Soru 5:
Ölçeklenirlik nedir?

(Çoktan Seçmeli)


Bir ağın kolaylıkla genişletilebilmesidir.


Bant genişliğinin doğru ölçilebilmesidir.


En yüksek bant genişliğidir.


Hiçbiri



Soru 6:
kilometre çaplı bir alanı kapsayabilen büyüklükteki ağlara ne ad verilir?

(Çoktan Seçmeli)


Yerel ağ


Metropolit ağ


Geniş ağ


Hiçbiri



Soru 7:
Değer katkılı ağ nedir?

(Çoktan Seçmeli)


Herkesin rahatlıkla çevirmeli bağlantı ile bağlanabildiği telefon hatları ve kiralık hatlardır.


Özellikle işle ilgili elektronik veri değişimi (EDI) için kullanılan ve özel standartlarla taşınan verinin güvenliğinin sağlandığı ağlardır.


Bir tür metropolit ağdır.


Hiçbiri.



Soru 8:
Elektromanyetik karışmaları engellemek için birbirinden ayrılmış bakır tellerin kullanıldığı kablolara ne ad verilir?

(Çoktan Seçmeli)


İki damarlı kablo


Eş eksenli kablo


Optik-lif kablo


Hiçbiri



Soru 9:
Hangisi televizyon yayını aktarımında yaygın olarak kullanılan, ancak günümüzde maliyetlerdeki azalmalarla İnternet’ e bağlanmak için de tercih edilen kablo türüdür?

(Çoktan Seçmeli)


Optik-lif kablo


İki damarlı kablo


Elektrik kablosu


Hiçbiri



Soru 10:
Hangisi elektromanyetik karışıklığa açık olma ölçütüne göre en az tercih edilir?

(Çoktan Seçmeli)


Eş eksenli kablo


Radyo dalgaları


Microdalgalar


Hepsi tercih edilir.



Soru 11:
Aşağıdakilerden hangisi "bant genişliği" terimini en iyi tanımlamaktadır?

(Çoktan Seçmeli)


Verinin doğruluğunu artıran bir teknoloji


Yüksek frekansta çalışan iletişim cihazı


Sadece radyo dalgalarıyla veri iletimi yapan bir yöntem


Ağ bağlantısı türlerini sınıflandıran bir ölçüt


Birim zamanda iletilen veri miktarı



Soru 12:
Aşağıdakilerden hangisi iki damarlı kabloların avantajlarından biri değildir?

(Çoktan Seçmeli)


Kurulum ve bakım kolaylığı


Düşük maliyetli olmaları


Yüksek bant genişliği sunmaları


Sadece örneksel iletim için kullanılabilmeleri


Elektromanyetik karışıklığı azaltabilmeleri



Soru 13:
Aşağıdakilerden hangisi eşeksenli kabloların özelliklerinden biri değildir?

(Çoktan Seçmeli)


Elektriksel kirliliğe karşı iyi bir yalıtım sağlamaları


Bant genişliğinin 200 Mbps’ye kadar çıkabilmesi


Sadece sayısal sinyal aktarımı yapmaları


İnternet bağlantısı için de kullanılabilmeleri


İlk olarak Ethernet ağlarında kullanılmış olmaları



Soru 14:
Optik-lif kablolar için aşağıdaki ifadelerden hangisi yanlıştır?

(Çoktan Seçmeli)


Kurulum ve bakım maliyetleri düşüktür.


Veri aktarımı için ışık kullanırlar.


Elektromanyetik karışmalardan etkilenmezler.


Bant genişlikleri birkaç Tbps’ye kadar ulaşabilir.


Çok uzun mesafelere hızlı veri aktarabilirler.



Soru 15:
Aşağıdakilerden hangisi eş zamanlı yörüngeli (GEO) uyduların bir dezavantajıdır?

(Çoktan Seçmeli)


Sürekli açı değişikliğine ihtiyaç duymaları


Kurulum maliyetlerinin yüksek olması


Veri iletiminde 2-3 saniyelik gecikmelere neden olmaları


Hava koşullarından etkilenmeleri


Yörünge yüksekliklerinin düşük olması



Soru 16:
Aşağıdakilerden hangisi elektrik kablolarıyla veri iletiminin bir avantajıdır?

(Çoktan Seçmeli)


Elektromanyetik karışıklığa dirençli olmaları


Veri iletimi için özel altyapı gerektirmemeleri


Sadece kullanım amaçlı elektrik taşımaları


Düşük bant genişliği sağlamaları


Veriyi optik ışık kullanarak taşımaları



Soru 17:
Aşağıdakilerden hangisi bilgisayar ağı türlerinden biri değildir?

(Çoktan Seçmeli)


Uydu ağı (SAN)


Yerel ağ (LAN)


Geniş ağ (WAN)


Kişisel ağ (PAN)


Metropolit ağ (MAN)



Soru 18:
Aşağıdakilerden hangisi kablosuz yerel ağların (KZYA) kablolu yerel ağlara (KYA) göre bir avantajıdır?

(Çoktan Seçmeli)


Daha yüksek bant genişliği sağlamaları


Kolay taşınabilirlik ve kurulum kolaylığı sunmaları


Dışarıdan sızılmanın imkânsız olması


Daha az güvenlik zafiyeti bulunması


Kablo seçimi konusunda esneklik sağlamaları



Soru 19:
Aşağıdakilerden hangisi metropolit ağların (MAN) özelliklerinden biri değildir?

(Çoktan Seçmeli)


Genellikle bir şehir veya büyük bir bölgede birden fazla yerel ağı birbirine bağlar.


50 kilometre çaplı bir alanı kapsar.


Uzun mesafeler için optik-lif kablolar kullanılır.


Ana omurga genellikle optik-lif kablodan yapılır.


Kablosuz bağlantılar kullanılmaz.



Soru 20:
Geniş ağlar hakkında aşağıdaki ifadelerden hangisi yanlıştır?

(Çoktan Seçmeli)


50 kilometrenin üzerindeki alanlarda bağlantı sağlamak için kullanılır.


Genellikle bayiler veya tedarikçilerle iletişim sağlamak amacıyla oluşturulurlar.


Genel taşıyıcılar telefon hatları ve kiralık hatlardan oluşur.


Organizasyonların oluşturduğu geniş ağlar her bireye açıktır.


Değer katkılı ağlar, güvenli veri iletişimi sağlamak için özel standartlarla çalışır.
