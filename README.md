# ⛏️ CepKraft — Mobil Blok Dünyası Oyunu

Telefonda tarayıcıdan çalışan, **kurulum gerektirmeyen**, Minecraft tarzı bir voksel oyunu.
Tek bir `index.html` dosyası — kütüphane yok, bağımlılık yok, telifli materyal yok.

> ⚠️ **Dürüst not:** Bu, gerçek Minecraft'ın kopyası **değildir**. Minecraft, Mojang/Microsoft'a ait kapalı
> kaynaklı ve telif haklı bir oyundur. CepKraft, benzer oyun hissini veren **tamamen orijinal** bir oyundur.

## 🎮 Nasıl oynanır?

1. Bu depoda **GitHub Pages**'i aç: depo ayarları → *Pages* → *Deploy from a branch* → `main`.
2. `https://<kullanıcı-adın>.github.io/<depo-adı>/` adresini telefonda aç, mod seç, oyna!
3. Alternatif: `index.html`'i indirip herhangi bir tarayıcıda aç.

### Kontroller

| Eylem | Mobil | Bilgisayar |
|---|---|---|
| Yürüme | Sol tarafta kaydır (joystick) | `W` `A` `S` `D` |
| Bakınma | Sağ tarafta kaydır | Fare |
| Blok koy / yemek ye / canlıya vur | Kısa dokun | Sağ tık (vurmak: sol tık) |
| Blok kırma | Basılı tut | Sol tık (basılı tut) |
| Zıplama / uçuş (yaratıcı) | ⤒ / çift dokun | `Boşluk` / çift bas |
| Koşu kilidi (sürekli koşu aç/kapa) | Sol üstte 🏃 tuşu | Sol üstte 🏃 tuşu |
| Ayarlar | ☰ (7 sekmeli Minecraft düzeni) | ☰ |
| Envanter & Üretim | 🎒 | `E` |
| Sohbet & Komutlar | 💬 | `T` veya `/` |
| Blok seçme | Envanter çubuğuna dokun | `1`–`9` |

## ✨ Özellikler

### Dünya
- 📏 **Minecraft'taki yükseklik sınırı: -64 → 319** (384 blok yükseklik). Bedrock -64'te, gökyüzü sınırı 319, deniz seviyesi 62. Derin kayrak & elmas dipte, dağlar 150'ye çıkar. Performans için sadece dolu katmanlar işlenir (`maxY` optimizasyonu) + FPS otomatik ayarı
- 🌊 **Deniz biyomları**: Okyanus, Derin Okyanus, Sıcak Okyanus (kumlu + mercan), Soğuk Okyanus, Donmuş Okyanus (buz yüzeyli); su altında **kelp ormanları, deniz çayırı, mercan blokları**
- 🐟 **10 deniz canlısı**: Morina, Somon, Balon Balığı, Tropik Balık, Mürekkep Balığı, **Parlak Mürekkep** (ışık saçar), **Yunus**, Deniz Kaplumbağası, **Muhafız** (lazer atar), **Boğulmuş** — hepsi suda 3B yüzer, karada çırpınır
- 🏛️ **Yapılar** (Minecraft benzeri, biyoma özel): Çöl Tapınağı (piramit + gizli TNT'li hazine odası), Orman Tapınağı, Cadı Kulübesi, İglo, Yağmacı Karolu, Harabe Portal, Batık Gemi/Okyanus Harabesi, **Okyanus Anıtı** (prizmarin + muhafızlar) — mevcut köy/stronghold/zindan/maden/kule/nether kalesi/bastion'a ek
- 🌍 Sonsuz, prosedürel dünya, **26 biyomla** (21 kara + 5 deniz): Ova, Orman, Huş Ormanı, Koyu Orman, Çiçekli Orman, Kiraz Korusu, Yağmur Ormanı, Savan, Bataklık, Mantar Tarlası, Çöl, Çorak Topraklar (terakota katmanlı platolar), Tayga, Karlı Tayga, Karlı Ova, Buz Dikenleri, Dağlar, Kumsal + **3 özel biyom**: Kristal Vadisi ✨ (parlayan kristaller), Gökkuşağı Tepeleri 🌈 (renkli beton katmanları), Obsidyen Çorak 🌑 (lav gölleri ve magma)
- 🕳️ **Mağaralar** ve derinliğe göre **8 cevher türü** (kömür, demir, bakır, altın, lapis, kızıltaş, elmas, zümrüt — taş **ve derin kayrak** varyantlarıyla)
- 🌳 8 ağaç türü (meşe, ladin, huş, kiraz…), çiçekler, mantarlar, şeker kamışı, kaktüsler
- 🌅 Gündüz/gece döngüsü, sis, sesler

### ~140 blok
Taş ailesi (granit, diyorit, andezit, derin kayrak, tüf, kalsit, obsidyen…), 11 ağacın kütük/soyulmuş kütük/tahta/yaprak formları (Kızıl ve Çarpık dahil), Nether blokları (netherrack, ruh kumu, magma, bazalt, kara taş, ışık taşı…), End blokları (end taşı, purpur), maden blokları, **16 renkte yün + beton + terakota + cam**, TNT (patlar! 🧨), meşaleler, fenerler ve daha fazlası.

### Oyun modları
- 🏗️ **Yaratıcı**: sınırsız blok, uçuş, anında kırma
- ⚔️ **Hayatta Kalma**: can, düşme hasarı, blok sertliği ve **kazma kademeleri** (tahta → taş → demir → elmas → netherite), kırılan bloklar envantere düşer

### Boyutlar 🌋
- 🔥 **Nether**: dev mağara ağları, lav denizleri, ışık taşı kümeleri, kuvars/altın cevheri, antik enkaz, nylium bölgeleri — **Nether Portalı** ile geç (6 obsidyen, üretimden)
- 🌌 **End**: boşlukta süzülen end taşı adaları, obsidyen sütunlar — **End Portalı** ile geç (6 obsidyen + 2 elmas)
- Portalın üstünde ~1 saniye dur, geçiş olur; varış noktasına dönüş portalı otomatik kurulur. `/dim` komutu da var.

### Ekipman 🛡
- ⚒️ **Dayanıklılık**: aletler ve zırhlar gerçek Minecraft değerleriyle yıpranır (tahta 59, taş 131, demir 250, altın 32, elmas 1561, netherite 2031; zırhlar da kendi değerleriyle) — gözlerde renkli dayanıklılık çubuğu
- 🦺 **Zırh giyme**: deri/zincir/demir/altın/elmas/netherite kask-göğüslük-pantolon-bot; koruma puanı hasarı azaltır (en fazla %80)
- 🤚 **2. el (off-hand)**: envanterden eşya koy — **meşale/fener 2. eldeyken çevreni aydınlatır** (mağarada gerçekten işe yarar!)
- ✨ **Ölümsüzlük Totemi**: 2. eldeyken ölümcül hasardan kurtarır

### Ses & Animasyon 🔊
- **Malzeme-bazlı sesler**: toprak/kum (kürek), taş, ahşap (balta), **cam kırılması** (gürültü), yaprak, maden/metal, yün — her biri ayrı. Adım, item toplama/atma, yemek, portal, ateş, patlama, alet kırılma sesleri; üst üste binmeyi sınırlayan ses havuzu; **ses seviyesi kaydırıcısı**
- Eldeki blok **3D** görünür ve vururken sallanır; kırarken el titrer; yürürken salınım; canlılarda eklemli yürüyüş

### Işık & Cam 💡
- 🔦 **Gerçek nokta ışığı**: yere/duvara konan **meşale, ışıktaşı, fener, deniz feneri, portal** çevresini gerçekten aydınlatır (7 blok yarıçap, mesh'e gömülü). Elde meşale taşıyınca da yakın çevre parlar. Mağara ve gece artık karanlık
- 🪟 **Saydam cam**: cam ve 16 renkli cam arkasındaki dünyayı gösterir; ayrı yarı-saydam çizim geçişi (doğru derinlik sırası), siyah/pembe/bozuk görünmez

### Sistemler
- 🎒 **36 gözlü envanter**, eşya taşıma, yığınlama; **envanterden dışarı sürükleyip yere atma** (veya `Q`); atılan/kırılan eşyalar **dünyada dönen 3D obje** olur, yaklaşınca otomatik toplanır (envanter doluysa yerde kalır)
- 🛠️ **Üretim (craft)**: aletler, kılıçlar, zırhlar, fırın, sandık, meşale, çakmak taşı+çelik, ateş topu, Kadim Göz, kebap, mercimek çorbası… (gelişmiş tarifler çalışma masası ister)
- 🔥 **Fırın**: cevher eritme, yemek pişirme, yakıt sistemi · 📦 **Sandık**: yere koy/depola; dünya sandıkları ganimet içerir
- 🌾 **Tarım**: **çapa** ile toprağı sür, suya yakınsa nemlenir, **mercimek tohumu** ek → filiz → bitki → hasat; mercimek çorbası & **kebap** (açlık + az can)
- ⚔️ **Kritik vuruş**: düşerken vur → +%50 hasar, altın parçacık + özel ses · 🔥 **Ateş topu** (crosshair yönüne uçar, çarpınca patlar) · 🔥 **Çakmak taşı ve çelik** (yanabilir blokları tutuşturur, kontrollü ateş yayılımı, obsidyen çerçevede Nether portalı açar)
- 🏰 **Yapılar** (chunk-uyumlu, deterministik): yeraltı **stronghold + portal odası**, köyler, zindanlar (kafesli), maden galerileri, kuleler; **Kadim Göz** havaya atılınca portal odasının yönünü gösterir
- 🐷 **12 canlı**: domuz, inek, koyun, tavuk, kurt, köylü, zombi, **ok atan iskelet**, örümcek, **ışınlanan enderman**, zıplayan balçık, creeper (hepsi eklemli 3D + yapay zeka)
- 🍗 **Açlık sistemi**, su altında nefes/boğulma · 🔥 **Yanma**: ekranın **sadece alt kısmında** alev animasyonu (görüşü kapatmaz), suya girince söner
- ✨ **Partiküller**: blok kırma (blok renginde), patlama, mob ölümü, enderman/portal, yeme, kritik vuruş
- 🎮 **Çok Oyunculu Co-op (6 haneli oda kodu)**: "Oda Kur" → 6 haneli kod → arkadaş kodu girip **aynı dünyaya katılır**; hareket, blok kır/koy, item düşür/al, sohbet ve **skin** senkronize; oyuncu çıkıp girse de oda bozulmaz; aracı sunucu engellenirse manuel kod yedeği
- 🧍 **Skin yükleme**: kendi PNG skinini yükle (Java 64×64 / eski 64×32 uyumlu), doğru bölgelere maplenir, **ince/kalın kol** seçeneği; hatalıysa özgün varsayılan skin
- 🎨 **Doku paketi**: Ayarlar → **🎨 Kaynaklar** sekmesinden Minecraft `.zip` paketi veya tek tek PNG yükle; eksik doku varsa varsayılan kalır, çökmez, oyun içinden sıfırlanır
- 🖼️ **Ayrı eşya silüetleri**: kova, kemik, kâğıt, kitap, harita, tüy, çakmaktaşı, deri, eyer, ip, ok, yay, makas, olta, pusula, saat, vagon, tekne, deniz kabuğu, göz, gözyaşı, kristal, ekmek, balık, et, havuç, patates, şişe… her biri kendi şeklinde (alet ve zırh kademeleri Minecraft'taki gibi bilerek ortak şekil)
- 💾 **Kayıt iki parçalı**: **oyuncu** (envanter, zırh, 2. el, can, açlık, mod) cihaza ait — hangi dünyada olursan ol seninle gelir; **dünya** (konum, sandıklar, saat, kurallar) tohuma ait. Böylece **çok oyunculu odaya girip çıkınca eşyalar kaybolmaz** ve odadan çıkınca **kendi dünyana** dönersin. Eski tek parçalı kayıtlar ilk açılışta otomatik taşınır

### 🌟 Efektler (/effect)
30 efekt: Hız, Yavaşlık, Acele, Güç, Zayıflık, Zıplama Desteği, Yenilenme, Zehir, Soldurma, Direnç, Ateş Direnci, Su Soluma, **Gece Görüşü**, Görünmezlik, Körlük, **Can Artışı**, Emme, Doygunluk, Havalanma, Yavaş Düşme, Bulantı, Açlık, Anında Can/Hasar… `/effect night_vision 60 1`, `/effect clear`

### ⚙️ Ayarlar — Minecraft düzeninde
☰ tuşu **Minecraft'ın ayar ekranıyla aynı yapıda**, 7 sekmeli tam ekran bir panel açar (arayüz modernleştirildi). Her seçenek gerçekten bir şeyi değiştirir:

- **🎬 Grafik**: Grafikler (Hızlı/Güzel/Muhteşem), Görüş Mesafesi (2–24 chunk + Otomatik), **Simülasyon Mesafesi**, **Azami Kare Hızı**, **Parlaklık**, **Arayüz Ölçeği**, **Yumuşak Işıklandırma**, Bulutlar, **Partiküller** (Tümü/Azaltılmış/En Az), **Varlık Gölgeleri**, **Varlık Görüş Mesafesi**, Görüş Alanı (FOV), Görüş Sallanması, **İşlem Çekirdeği**, **Görüş Dışını Atla**, Tam Ekran, Otomatik Optimizasyon
- **🔊 Ses**: Ana Ses, Müzik, Bloklar, Düşman Canlılar, Dost Canlılar, Ortam, Altyazılar — Minecraft'taki ses kanallarının aynısı
- **🎮 Kontroller**: **Fare Hassasiyeti**, **Dokunmatik Hassasiyeti**, **Dikey Ekseni Ters Çevir**, **Otomatik Zıplama**, Koşu Kilidi, Tuşları Taşı
- **💬 Sohbet**: Sohbet aç/kapa, **Yazı Boyutu**, **Arka Plan Saydamlığı**
- **♿ Erişilebilirlik**: Hasar Eğimi, Bozulma Efektleri, **Görüş Açısı Efektleri** (koşarken/su altında FOV değişimi — %0'da tamamen kapanır), **Yüksek Kontrast**, Altyazılar
- **🎲 Oyun**: **Zorluk** (Barışçıl/Kolay/Normal/Zor — hasarı 0/×0.5/×1/×1.5 ölçekler, Barışçıl'da düşman doğmaz), **Koordinatları Göster**, Çok Oyunculu, Yeni Dünya
- **🎨 Kaynaklar**: Skin yükle + kol tipi, Minecraft doku paketi (.zip) yükle & sıfırla

> Sekmeler dar ekranda alt satıra sarar — hepsi görünür, hiçbiri kaydırma arkasında kalmaz.

### 🍏 iPad / iPhone (Safari) uyumu
- 🔒 **Çift dokunma yakınlaştırması kapalı**: Safari iOS 10'dan beri `user-scalable=no` ve `maximum-scale`'i **yok sayar**. Zıplama tuşuna hızlı hızlı basmak çift dokunma sanılıp sayfayı büyütüyor, zoom jesti süren dokunuşu iptal ettiği için **joystick takılı kalıyordu**. Çözüm: `touch-action` her dokunulabilir öğede açıkça ayarlı (`touch-action` kalıtsal değildir — html/body'ye yazmak yetmiyor), iOS'a özel `gesturestart/change/end` (pinch) ve `dblclick` engelleniyor, çift dokunma penceresindeki ikinci `touchend` iptal ediliyor. Ayarlar paneli, kaydırma alanları ve metin girişleri hariç tutuldu ki menü ve klavye çalışmaya devam etsin. Zoom yine olursa dokunma durumu sıfırlanıp sayfa başa çekiliyor
- 🎛️ Tam ekran ve fare kilidi için WebKit ön ekli yedekler; ses kullanıcı dokunuşunda başlatılır (`AudioContext.resume`)
- ⚡ M serisi çiplerde performans sorunu yok; HD doku paketleri (64x/128x) rahat çalışır

### 💬 Komut sistemi
`/give <eşya> [adet]` · `/summon <canlı> [adet]` · `/effect <efekt> [sn] [seviye]` · `/tick rate <n>` / `/tick freeze|unfreeze` · `/gamemode <c|s>` · `/dim <overworld|nether|end>` · `/gamerule <kural> <true|false>` · `/time set <day|night|0-24000>` · `/tp <x y z>` · `/seed` · `/kill` · `/heal` · `/clear` · `/help`

### 💁‍♀️ Jenny — yol arkadaşı
- Her yeni dünyada **doğduğun yerin yakınında Jenny'nin evi** hazır gelir; çevresinde inekler, koyunlar, domuzlar, tavuklar, tavşan ve at dolaşır
- Sohbete `/jenny ev` yazarak evi bulunduğun yere de kurabilirsin: baktığın yöne, kapısı sana dönük, **kiraz çatılı, çitli bahçeli bir ev** kurulur ve Jenny içinde doğar (yatak, sandık, çalışma masası, fırın, kitaplık, fener, pembe halı, ön bahçede çiçekler)
- Kahverengi at kuyruklu saç, kırmızı kazak, kot pantolon, bot; yaklaşınca **el sallar**
- Ona **dokun** (vurulmaz, hasar almaz) → konuşma paneli: 💬 Sohbet · 👣 Takip et · ✋ Bekle · 🏠 Evine dön · 🎁 Hediye et
- Hediye: çiçek, elma, ekmek, altın elma, elmas, zümrüt → **dostluk kalpleri** dolar; her 2 kalpte Jenny de sana hediye verir
- Takip ederken geride kalırsa ya da kapıda takılırsa yanına ışınlanır; durumu ve evi kayıtlıdır
- Komutlar: `/jenny gel`, `/jenny bekle`, `/jenny eve`, `/jenny ev` (evi buraya yeniden kur)

### 🛠️ Java tarzı üretim
- Envanterde **2×2**, Çalışma Masası'nda **3×3** üretim ızgarası; tarifler Java'daki dizilimle (kazma, balta, kürek, kılıç, zırh, kapı, merdiven, sandık, fırın…), yatayda ayna çevrilebilir
- Eşyayı seç → ızgara gözüne dokun (her dokunuş 1 tane koyar) → sonuca dokun = üret, **Tümü** = elindekiyle olabildiğince üret
- **📖 Tarif Kitabı**: tarife dokun, malzemeler ızgaraya kendiliğinden dizilsin
- Envanterde eşyayı seçip **boş bir yere dokun** → o yığın yere atılır

### 🔥 Java tarzı fırın & ⚗️ demleme standı
- **Fırın**: her fırının kendi *giriş*, *yakıt* ve *çıktı* gözü var; alev göstergesi ve ilerleme oku; bir eşya 10 sn'de pişer, **sen uzaktayken de** pişirmeye devam eder
- Yakıtlar Java sürelerinde: kömür/odun kömürü 8 eşya, kömür bloğu 80, lav kovası 100 (boş kova geri kalır), alev çubuğu 12, kütük/tahta 1,5, çubuk 0,5…
- **Demleme standı**: 3 şişe gözü + malzeme gözü + alev tozu yakıtı (1 toz = 20 demleme), 20 sn'de demler; su şişesi + nether siğili → tuhaf iksir → + malzeme → iksir → + barut → sıçrayan; mayalı örümcek gözüyle zayıflık/yavaşlık/görünmezlik
- Fırın ya da stand kırılınca içindekiler yere düşer, hepsi dünya kaydına yazılır

### 🌤️ Grafik
- **Gerçek güneş gölgeleri**: bloklar ve ağaçlar günün saatine göre yere gölge düşürür (gölge haritası)
- **Su yansımaları**: dalgalanan su gökyüzünü yansıtır, güneşte parlar
- **3D eldeki eşya**: aletler ve eşyalar Minecraft gibi kalınlıklı çizilir; yarım blok, basamak, çit, yatak gerçek şekliyle görünür
- **Sade ayarlar**: tek bir *Grafik Kalitesi* seçimi (Pil Tasarrufu / Dengeli / Güzel / Muhteşem) + Görüş Mesafesi, Gölgeler, Su Yansımaları, Parlaklık, FOV; diğerleri *Gelişmiş Ayarlar*'da
- **Oksijen barı**: su altında 10 baloncuk (15 sn), biter ise boğulma hasarı

### 🧪 İksir & Demleme
- **Demleme standı** (paneli) → Su şişesi + Nether siğili = Tuhaf İksir, üzerine malzeme = iksir. **12 iksir**: Şifa, Yenilenme, Hız, Zıplama, Güç, Ateş Direnci, Gece Görüşü, Su Soluma, Zehir, Zayıflık, Yavaşlık, Görünmezlik
- İçince efekt uygular + cam şişe iade; **sıçrayan iksir** (barut ekle) crosshair yönüne atılır, çarpınca alan etkisi

### 🔴 Kızıltaş (Redstone)
- **Şalter, kızıltaş teli, kızıltaş meşalesi, kızıltaş lambası, elektrikli ray** — gerçek güç yayılımı (15 blok BFS). Şalter aç → tel yanar → lamba yanar; elektrikli ray vagonu hızlandırır

### 🛒 Ulaşım
- **Vagon** (rayda hızlanır) ve **tekne** (suda yüzer) — yerleştir, dokunarak bin, joystickle sür, zıpla ile in. Ray ve elektrikli ray blokları

### 🐉 Ender Ejderhası
- End boyutuna girince **boss savaşı**: ada merkezinde uçan, dalış saldırıları yapan kanatlı ejderha, üstte **boss sağlık çubuğu**, ölünce patlama + Ejderha Yumurtası ganimeti. `/summon ender_dragon` ile de çağrılır

### 🔥 Nether içeriği
- 🏰 **Nether Kalesi**: nether tuğlasından köprü/koridorlar, kesişimde **blaze kafesi** (blaze + wither iskeleti doğurur), siğil bahçesi ve ganimet sandığı
- 🖤 **Bastion Kalıntısı**: kara taştan dev yapı, köşe kuleleri, **altın ganimet blokları** ve **piglinler** (piglin + piglin zorbası)
- 🔥 **Blaze**: havada süzülür, ateş topu atar, alev çubuğu düşürür (→ alev tozu → demleme)
- 💀 **Wither İskeleti**: uzun kara iskelet, vurunca **Soldurma** efekti bulaştırır, kafatası düşürür
- 🐷 **Piglin** (nötr, altın düşürür) ve **Piglin Zorbası** (saldırgan)
- Bu canlılar hem yapılarda hem Nether'de rastgele doğar; `/summon blaze|wither_skeleton|piglin` ile de çağrılır

### 🎮 Çok oyunculu — mob senkronu
- Artık **canlılar da senkronize**: ev sahibi otoriter (mob yapay zekasını çalıştırır ve durumlarını yayınlar), misafirler aynı mobları görür; misafir bir mob'a vurunca ev sahibine iletilir. Araçlar da senkron
- **Oda kodu dayanıklılığı**: birden çok ücretsiz sinyal aynası (biri engellenirse diğeri), teklif yeniden yayını; ağ tamamen engelliyse manuel kod yedeği

### 🧱 1.8.9 klasikleri
1.8.9'un simge içerikleri eklendi (mevcut 1.21 içeriğinin üstüne):
- **Bloklar**: cilalı granit/diyorit/andezit, kırmızı kumtaşı, sıkışmış buz, balçık bloku, ıslak sünger, yontma kuvars & kuvars sütun, mantar blokları & sapı, böcekli taş, bariyer, komut bloku, nota bloku, müzik kutusu, büyü masası, örs, işaret feneri, kazan, ender sandığı, tuzaklı sandık, huni, fırlatıcı, bırakıcı, piston & yapışkan piston, gün ışığı sensörü
- **Bitkiler**: örümcek ağı, sarmaşık, merdiven, nilüfer, uzun ot, büyük eğreltiotu, ayçiçeği, leylak, gül çalısı, şakayık
- **Gerçek ekinler**: buğday, havuç, patates (tohum → dikim → olgunlaşma → hasat); mercimek de aynı sisteme taşındı
- **Canlılar (18)**: tavşan, mantar inek, yaban kedisi, yarasa, at, eşek, katır, zombi köylü, mağara örümceği, gümüş böceği, ender böceği, magma küpü, cadı, ghast, demir golem, kar golemi, yaşlı muhafız, **Wither**
- **Eşyalar (36)**: yay, kova/su/lav/süt kovası, makas, olta, kar topu, yumurta, kemik tozu, kase, mantar çorbası, tavşan güveci, kâğıt, kitap, pusula, saat, harita, eyer, tasma, isim etiketi, kil topu, tuğla, tecrübe şişesi ve daha fazlası — tarifleriyle birlikte

### ⚡ 24 chunk performansı
Uzak görüşte asıl yük chunk **sayısı** değil, kare başına yapılan iş ve çizim çağrısıdır. Bunlar için:

- 🖥️ **GPU (donanım hızlandırma)**: bağlam **WebGL2** olarak ve `powerPreference: high-performance` ile alınır (yoksa WebGL1'e düşer). Ayarlar → Grafik'te çalıştığın **GPU adı ve API sürümü** görünür
- 🧊 **Blok yüzü kırpma (GPU `CULL_FACE`)**: bloğun sana bakmayan yüzleri GPU'da hiç rasterleştirilmez. Bunun için altı yüzün sarım yönü tutarlı hale getirildi (dışarıdan CCW); bitkiler çift taraflı basılır, su ve canlılar kırpma dışı tutulur
- 🚫 **Komşu yüz kırpma (CPU)**: iki tam küp arasındaki gizli yüzler mesh'e hiç girmez (şekilli bloklar komşusunun yüzünü kapatmaz)
- 🧱 **Bölümlü (sub-chunk) mesh**: chunk 16 bloklu dikey bölümlere ayrıldı. Blok koyunca 384 blok yüksekliğin tamamı değil yalnızca o bölüm yeniden örülür. Ölçüm: **tek remesh 45 ms → 0.8 ms (56x)**, blok koyarken en kötü kare **85 ms → 21 ms**. Bölümler ayrıca dikeyde de frustum ile kırpılır
- ⚡ **Komşu blok okuması hızlandırıldı**: mesh örerken chunk içi komşular `getBlock` (Map araması + string anahtar) yerine doğrudan chunk dizisinden okunur
- 👁 **Görüş piramidi (frustum) kırpma**: kameranın görmediği chunk'lar hiç çizilmez. Ölçüm: 24 chunk'ta **438 → 63 çizim çağrısı (%86 azalma)**
- ⭕ **Daire biçimli mesafe kırpma**: sisin arkasında kalan köşe chunk'ları atlanır
- 🧵 **VAO (vertex array object)**: chunk başına 4 öznitelik çağrısı yerine tek bağlama
- ⏱️ **Kare bütçeli chunk işi**: "kaç chunk" yerine "kaç milisaniye" sınırlanır — chunk'lar geç gelebilir ama **kare hızı düşmez, takılma olmaz**
- 📍 **Mesafeye göre sıralı kuyruk**: önce oyuncunun çevresi üretilip örülür
- ⚙️ **İşlem Çekirdeği ayarı** (Ayarlar → Grafik): chunk üretimi ve güncellemesi için kare başına ayrılan iş bütçesini belirler. *Otomatik* cihazın çekirdek sayısına göre seçer. Ölçüm: 1 çekirdek 127 chunk / 4 sn, 8 çekirdek 257 chunk / 4 sn
- 🚶 Otomatik zıplama artık yalnızca **basamakla aşılamayan** engelde tetikleniyor (yarım blok/merdiven/halıda gereksiz sıçrama yoktu)

### 📐 Şekil & çarpışma sistemi
Küp olmayan bloklar için tam bir **kutu (AABB) sistemi** eklendi: her blok `[x0,y0,z0,x1,y1,z1]` kutularıyla tanımlanır, mesh üreticisi ve çarpışma aynı kutuları kullanır.
- 🧱 **Yarım bloklar**: 15 malzeme (6 ağaç + taş, parke, taş tuğlası, kumtaşı, kırmızı kumtaşı, tuğla, nether tuğlası, kuvars, purpur) — üst/alt yarı, tıkladığın yüze göre otomatik
- 🪜 **Merdivenler**: aynı 15 malzeme, **4 yöne** bakış açısına göre + üst/alt yarı (malzeme başına 8 varyant)
- 🚶 **Otomatik basamak çıkma**: yarım blok, merdiven ve kar katmanına **zıplamadan** çıkılır (0.6 blok, Minecraft ile aynı)
- 🚧 **Çit & çit kapısı**: komşu çit/bloklara **kendiliğinden bağlanır**; kapı tıklayınca açılıp kapanır
- 🪟 **Cam panel (16 renk dahil) & demir korkuluk**: komşuya göre bağlanan ince paneller
- 🚪 **Kapılar** (6 ağaç + demir): iki blok yüksek, iki eksen, açık/kapalı — tıklayınca **iki yarısı birlikte** döner
- 🪟 **Kapaklar (trapdoor)**: alt/üst yerleşim + açık/kapalı
- 🛏️ **Yatak** (ayak + baş), 🧶 **16 renk karo halı** (1/16 yükseklik), ❄️ **kar katmanı** (8 kademe)
- ⚙️ **Piston itme mekaniği**: kızıltaşla güç verilince **12 bloğa kadar** zinciri iter; bedrock gibi kırılmaz bloklar iteklenmez



### 🎨 Doku paketi (Minecraft resource pack uyumlu)
Ayarlar → *Doku paketi*'nden **kendi** Minecraft doku paketini (`.zip`) doğrudan yükleyebilirsin.

- 📦 **Standart klasör yapısı okunur**: `assets/minecraft/textures/block/…` ve `…/item/…` (1.13 öncesi `blocks/` + `items/` çoğul adları da desteklenir). `gui/`, `entity/`, `painting/` gibi klasörler yoksayılır
- 🕰️ **Sürüm gözetmez**: 1.13'te tüm doku dosyaları yeniden adlandırıldı. Hem **modern (1.13 → 26.2)** hem de **1.8.9 dönemi** adlar tanınır — `grass_top`/`grass_block_top`, `log_oak`/`oak_log`, `planks_oak`/`oak_planks`, `wool_colored_silver`/`light_gray_wool`, `porkchop_raw`/`porkchop`, `wood_sword`/`wooden_sword`, `dye_powder_blue`/`lapis_lazuli` … hangisi varsa o kullanılır
- 🏷️ **Blok ve eşya kimlikleri Minecraft ile birebir aynı** (`grass_block`, `oak_log`, `crimson_stem`, `nether_wart_block`, `diamond_pickaxe`, `ender_eye` …) — paketteki dosya adları doğrudan tutar
- 🧩 **Yüz eşlemesi doğru yapılır**: Minecraft'ta dosya adı çoğu zaman blok adından farklıdır. `grass_block` → üst `grass_block_top`, yan `grass_block_side`, alt `dirt`; `oak_log` → yan `oak_log`, üst `oak_log_top`; `furnace` → `furnace_front`/`furnace_side`/`furnace_top`; ayrıca `snow`→kar bloğu, `magma`→magma bloğu, `redstone_dust_line0`→kızıltaş teli gibi ad farkları çözülür
- 🎞️ **Animasyonlu dokular**: `water_still`, `lava_still`, `fire_0`, `nether_portal` gibi dikey şeritlerden **ilk kare** otomatik alınır (şerit ezilmez)
- 🔍 **HD paket desteği**: 32x / 64x / 128x paketlerde atlas otomatik olarak o çözünürlüğe çıkar — doku kalitesi düşmez. Pakette olmayan bloklar prosedürel görünümünü korur
- ♻️ *Sıfırla* ile her şey varsayılan prosedürel dokulara döner
- 🖼️ Tek tek `.png` de yükleyebilirsin (dosya adı blok/eşya kimliği olmalı, örn. `stone.png`)

> Oyun hiçbir Minecraft dosyası ile gelmez; yüklediğin paket yalnızca senin cihazında kullanılır.

## 🚫 Henüz olmayanlar
Tam gökkubbe (güneş/ay sprite'ı), sesli sohbet.

> ⚖️ **Telif:** Oyun hiçbir Minecraft dokusu, sesi, logosu, ismi veya telifli dosyası içermez — tüm görseller çalışma anında prosedürel üretilir. İstersen **kendi** skin ve doku paketini yükleyebilirsin.

## 🛠️ Teknik
Saf JavaScript + WebGL. Dokular çalışma anında prosedürel üretilir. Chunk tabanlı dünya (16×64×16), yüz ayıklamalı mesh, `localStorage` kaydı.

## Java tarzı büyü masası, tecrübe (XP) ve örs
- **Tecrübe:** Hotbar'ın üstünde yeşil XP çubuğu ve seviye numarası var. Seviye eğrisi Java ile aynı (2L+7 / 5L−38 / 9L−158).
  - XP kaynakları: mob öldürmek, cevher kazmak (kömür, elmas, zümrüt, lapis, kızıltaş, kuvars), fırından ürün almak, Tecrübe Şişesi.
  - Ölünce XP sıfırlanır (envanteri koru açık değilse).
- **Büyü masası:** üstteki göze eşya ya da kitap, alttaki göze lapis konur. 3 teklif çıkar.
  - Teklif seviyeleri Java'daki kitaplık formülüyle hesaplanır: en fazla 15 kitaplık, masadan 2 blok uzakta ve arası boş olmalı.
  - Her teklifte ipucu büyüsü ve galaktik yazı görünür. Bedeli 1/2/3 lapis ve 1/2/3 seviyedir.
- **Büyüler (Java güç aralıkları ve ağırlıklarıyla):**

  | Büyü | Etkisi |
  |---|---|
  | Keskinlik | ek hasar |
  | Savurma | daha güçlü geri tepme |
  | Alev | vurulan mobu yakar |
  | Yağma | daha fazla ganimet |
  | Verimlilik | daha hızlı kazma |
  | İpeksi Dokunuş | bloğun kendisi düşer |
  | Servet | daha fazla cevher düşer |
  | Kırılmazlık | eşya daha geç yıpranır |
  | Koruma | daha az hasar |
  | Tüy Gibi Düşüş | daha az düşme hasarı |
  | Solunum | su altında daha uzun nefes |

- Büyülü eşyaların gözünde mor parıltı var. Eşyayı seçince büyüleri yazılır. Büyüler sandıkta, yere atınca ve geri alınca korunur.
- **Örs:** eşya + büyülü kitap ile büyü aktarılır. İki aynı eşya birleştirilince onarılır ve büyüleri birleşir. Bedel seviye ile ödenir.

## Yeni eklenenler (eksik listesi)

### Çalışan eşyalar
- **Yay:** dokununca ok atar; ne kadar uzun gerilirse o kadar güçlü atar.
- **Kovalar:** su ve lav alınır, dökülür; inekten süt sağılır.
- **Olta:** şamandıra batınca çek; balık, çöp veya hazine çıkar.
- **Makas:** koyun kırkılır, yaprak ve yün kesilir.
- **Yatak:** gece uyunur ve doğma noktası olur. 3 gece uyumazsan fantomlar gelir.
- **Fidanlar:** ağaca dönüşür; kemik tozu büyütür.
- **Pusula, saat ve harita:** ekranın köşesinde gösterilir.
- **Bloklar:** nota bloğu, pikap (6 özgün plak), kazan, fener, huni, fırlatıcı ve ender sandığı.

### Canlılar
- **Köylü ticareti:** meslekler ve seviye atlama.
- **Çiftleştirme:** yavrular doğar.
- **Evcilleştirme:** kurt, kedi ve papağan.
- **Yeni moblar:** kedi, papağan, tilki, keçi, lama, panda, kutup ayısı, kurbağa, aksolotl, arı ve fantom.

### Dünya
- **Akışkanlar:** akan su ve lav. İkisi buluşunca taş, kırık taş veya obsidyen oluşur.
- **Hava durumu:** yağmur, kar ve fırtına; yıldırım düşer. Komut: `/hava`.
- **Yaprak çürümesi:** kütükten uzak kalan yapraklar çürür.

### Kızıltaş
Tekrarlayıcı (1–4 tik gecikme), karşılaştırıcı (karşılaştırma ve çıkarma kipi, sandık doluluğunu okur), gözlemci ve taş düğme.

### İş istasyonları
- **Tütsüleyici:** yalnızca yiyecek pişirir, 2 kat hızlı.
- **Maden fırını:** yalnızca cevher ve metal eritir, 2 kat hızlı.
- **Demirci masası:** elmas eşyayı netherite'e çevirir; büyüler korunur.
- **Bileği taşı:** büyüleri siler ve XP verir; eşya onarır.
- **Taş kesici:** taştan yarım blok, merdiven ve tuğla keser.
- **Dokuma tezgâhı:** sancak boyar.
- **Kompostlayıcı:** bitkileri kemik tozuna çevirir.
- **Boya ve sancak:** 16 boya ve 16 sancak.

### Dekor
- **Tabela:** üzerine yazı yazılır.
- **Eşya çerçevesi:** içine eşya konur ve döndürülür.
- **Tablo:** 6 resimden biri.
- **Zırh standı:** zırh giydirilir veya oyuncunun zırhıyla takas edilir.
- **Varil:** sandık gibi eşya saklar.
- **Shulker kutusu:** kırınca içindekilerle birlikte düşer.

### Savaş eşyaları
- **Kalkan:** ✋ tuşu basılı tutulunca (PC'de sağ tık basılı) kalkar ve önden gelen vuruş ve okları engeller. Kalkan kalkıkken yavaş yürürsün.
- **Elytra:** havadayken zıplayınca süzülürsün. Havai fişek hızlandırır.
- **Üç dişli mızrak:** yakın dövüşte kullanılır veya fırlatılır. Sadakat büyüsüyle geri döner.
- **Arbalet:** önce doldurulur, sonra güçlü ok atar. Çoklu Atış ve Hızlı Doldurma büyüleri var.

### Oyun sistemleri
- **Başarımlar:** 5 kategoride 38 başarım. Açılınca bildirim çıkar; liste menüdeki 🏆 sekmesinde.
- **Çoklu dünya:** başlangıç ekranındaki **Dünyalar** düğmesinden dünya oluşturulur (ad ve tohum), seçilir, yeniden adlandırılır veya silinir. Her dünyanın envanteri ayrı tutulur.
- **Java açlık sistemi:**
  - Doygunluk ve tükenme var.
  - Tokluk tamken hızlı, 18 ve üstündeyken yavaş iyileşilir.
  - Tokluk 6 ve altındayken koşulamaz.
  - Yiyeceklerin doygunluk değerleri Java ile aynıdır.

### Kontroller
- **✋ Etkileşim tuşu:** kapı ve sandık açar, hayvan besler, yemek yer, eşya kullanır. Kalkan elindeyse basılı tutunca kalkan kalkar.
- **Tuş düzenleme:**
  - Sürüklenen tuş artık parmağın altında kalır, yana kaymaz.
  - Bir tuşa dokununca üstteki çubuktan sadece o tuşun boyutunu %50–220 arasında ayarlayabilirsin.
  - Koşu tuşu ve ✋ tuşu da taşınabilir.

### Pistonlar
- **6 yön:** Piston koyulduğu anda Java'daki gibi oyuncuya bakar. Yukarıdan koyarsan aşağı, aşağıdan koyarsan yukarı, yandan koyarsan sana doğru iter.
- **Uzanma:** Güç gelince en fazla 12 bloğu iter ve önüne piston başı çıkar. Önündeki bitki veya su kırılır.
- **Geri çekilme:** Güç kesilince piston başı geri çekilir. Yapışkan piston önündeki bloğu da geri çeker.
- **Güç alma:** Piston ön yüzünden güç almaz. Diğer 5 yüzündeki şalter, düğme, kızıltaş ya da tekrarlayıcıyla çalışır.

## Son eklenenler: Deneme Odaları'ndan 26.3'e

### Yapılar ve keşif
- **Deneme odaları:** deneme çağırıcısı, kasa ve anahtar. Canlılar: esinti, bataklık iskeleti. Eşyalar: rüzgâr yükü, topuz (Yoğunluk ve Rüzgâr Patlaması büyüleri).
- **Derin karanlık:** antik şehir; sculk, sensör, çığlıkçı ve katalizör; titreşim sistemi; Gözcü (Warden). Ayrıca karanlık etkisi, yankı parçası ve kurtarma pusulası.
- **Baskınlar:** yağmacı, savunucu, çağırıcı, vex ve yıkıcı. Kaptan, uğursuz şişe ve Kötü Alamet; dalga dalga baskın, Köyün Kahramanı indirimi, devriyeler ve yağmacı karakolu.
- **End:** End şehirleri, End gemisi (elytra), shulker, End geçidi ve koro bitkisi.
- **Arkeoloji:** fırça, şüpheli kum/çakıl, 20 çömlek parçası, süslü çömlek, sniffer, meşale çiçeği, ibrik bitkisi, patika harabesi ve çöl kuyusu.
- **Batık gemiler:** gövde şekli, farklı ahşap türleri, ters ve kırık çeşitleri, 3 sandık türü. Hazine haritası seni gömülü hazineye (Denizin Kalbi) götürür.
- **Okyanus harabeleri:** soğuk (taş tuğla) ve sıcak (kumtaşı); küçük, büyük ve kümeler halinde.
- **Orman Konağı:** 3 katlı köşk ve 12 oda, savunucular ve çağırıcılar.
- **Maden galerileri:** ana koridor ve yan kollar, destekler, raylar, ağlar, sandıklı vagonlar, mağara örümceği kafesleri.
- **Ametist jeodu ve Yemyeşil Mağara:** yosun, açelya, damla yaprağı, parlayan meyveler.

### Canlılar ve köylüler
- **Nether canlıları:** hoglin, zoglin, lav yürüyücü, zombi piglin; piglin takası. Eyerle at, domuz ve lav yürüyücüye binilir.
- **Diğer yeni canlılar:** deve, armadillo (kurt zırhı), allay, kurbağa ve iribaş, gezgin tüccar, mutlu ghast (uçarak binilir), bakır golem, demir golem.
- **Köylüler:**
  - İş istasyonu sahiplenir, meslek değiştirir, gece yatağa gidip uyur.
  - Zombi köylüyü zombileştirir. Zayıflık iksiri ve altın elmayla iyileştirilir; iyileşen köylü kalıcı indirim verir.

### Bloklar ve eşyalar
- **Bakır ailesi:** 4 evre oksitlenme, mumlama ve kazıma; bakır alet ve zırh.
- **Diğer bloklar:** arı yuvası ve kovanı, bal; mum, katran cam, toz kar, paratoner, dürbün.
- **Süslü depolama ve donanım:** asma tabela, oymalı kitaplık, raf, bohça, keçi boynuzları, at zırhları, zincir.
- **Kızıltaş:** zanaatkâr, algılayıcı ve etkinleştirici ray; sandıklı, hunili ve TNT'li vagon.
- **Doğma noktası:** doğma çapası ve mıknatıs taşı.
- **Zırh süsleri:** 18 şablon, 10 malzeme, netherite yükseltme şablonu.
- **Sancak desenleri:** 24 desen ve 9 desen eşyası. Havai fişek yıldızları ve uçuş süreli roketler.
- **Parlak eşya çerçevesi** ve **deniz turşusu**.
- **Soluk Bahçe:** soluk meşe ailesi, göz çiçekleri, gıcırtı kalbi ve gıcırtı canavarı (bakınca donar), reçine.

### Oyun sistemleri
- **Tarif kitabı:** arama, "yapabildiklerim" süzgeci ve tek dokunuşla ızgarayı doldurma.
- **Haritalar:**
  - Sancak işaretleri koyulur.
  - Haritacı masasında uzaklaştırılır (1:2–1:8), kopyalanır ve kilitlenir.

### 26.1 – 26.3 güncellemeleri
- **26.1:**
  - Yavrular ebeveynini izler ve sekerek oynar.
  - **Altın karahindiba** yavrunun büyümesini durdurur ya da yeniden başlatır.
  - İsim etiketi kâğıt ve demir parçasıyla üretilir.
  - Taş kesicide taş kırık taşa, derin kayrak kırık derin kayrağa dönüşür.
- **26.2 — Kükürt mağaraları:**
  - Kükürt bloku, tuğlası ve kristali.
  - Zehirli gaz bacaları.
  - **Kükürt küpü** bloğu içine çeker; makasla bıraktırılır.
  - Kükürt tozundan barut ve sarı boya yapılır.
- **26.3 — Benekli Orman:**
  - Sonbahar yaprakları (kızıl, turuncu, sarı), yaprak döküntüsü, kırmızı çalı, raf mantarı.
  - **Kavak** ağaç ailesi: kütük, tahta, kapı, çit, fidan.
- **26.3 — Kamplar ve yeni bloklar:**
  - 16 renk **yün yarım blok ve basamak**.
  - **Terk edilmiş kamplar:** çadır, sönmüş kamp ateşi ve varil. Varilde en yakın Orman Konağı'nı gösteren **kâşif haritası** çıkabilir.
  - **Minderler** (16 renk): dokununca oturursun, yürüyünce kalkarsın.
  - **Saman yatak:** gece uyutur ama doğma noktası ayarlamaz ve sabah dağılır.
  - **Kamp ateşi:** sönmüşü çakmakla yakılır.
