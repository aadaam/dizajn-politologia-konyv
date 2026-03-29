# 4. Informatikai szervezetek és a dizájner szerepei

Az előző fejezetben a tárgyalás művészetét jártuk körbe -- hogyan képviseld az érdekeidet, hogyan érvelj, hogyan találj közös nevezőt. De a tárgyalás mindig valamilyen szervezeti környezetben történik. Ahhoz, hogy hatékonyan navigálj ebben a környezetben, ismerned kell az informatikai szervezetek felépítését, a szerepeket és azokat az értékrendszereket, amelyek a döntéseket meghatározzák. Ebben a fejezetben ezeket járjuk körbe.

## Miért foglalkozzunk a szervezetekkel?

Az eddigiekben arról beszéltünk, hogy az érdekelteket egyesével ismerjük meg -- interjúzzuk le őket, keressük meg a közös érdekeiket, és ne a szervezeti szerepük alapján kategorizáljunk. Minden ember más és más. Akkor miért érdekes nekünk mégis maga a szervezet?

Több okból is. Az egyik, hogy a szervezet kommunikációs struktúrája -- a tényleges, informális kommunikációs struktúrája -- nagyon meghatározza, hogyan tudsz közlekedni a szervezetben. A másik, hogy a szervezeti szerepek hatnak ránk. Hatnak úgy, hogy mi mit gondolunk a saját szerepünkről, mit gondolunk a feladatunknak. Hatnak úgy is, hogy a főnökünk mit gondol a mi szerepünkről, mit vár el tőlünk. És hatnak ránk úgy is, hogy mások mit gondolnak a szerepünk alapján arról, hogy mi mit csinálunk.

Mi hiába nézzük meg az egyéneket egyesével -- ettől még a többiek minket a szerepünkkel fognak azonosítani, ahogy interjú hiányában mi is ezt tennénk. Meg kell ismerkednünk az informatika klasszikus szerepeivel, ezen belül a dizájn és a UX szerepével. Meg kell ismerkednünk az informatikai szervezetek tipikus hiedelmeivel, ceremóniáival, értékeivel. Ezek fognak ugyanis befolyásolni döntéseket -- az emberek értékrendszer szerint döntenek, és ha értéket nem tudunk kínálni, nem jutunk előre.

> **Megjegyzés:** A szervezeti szerep olyan erős szűrő, hogy amíg valaki nem ismer téged személyesen, addig az eddigi tapasztalatai alapján ítéli meg, mit csinál egy UX-es. Ha eddig csak „grafikus dizájnerrel" találkozott, tőled is csak rajzolást fog várni.

## A UX-es tipikus szerepei

Kezdjük veled. Mi a te szereped a szervezetedben? Ennek az egyik forrása a munkaköri leírásod -- ez mindig kötelezően van, vagy egy szerződés, hogyha vállalkozóként dolgozol. Ez határozza meg, hogy amikor kiírták a pozíciódat, mit gondoltak arról, mi a te szereped. Tartalmaz feladatokat, célokat, értékelési módszereket. Mikor vagy jó? Mikor érzi azt a főnököd -- vagy aki a fizetést adja --, hogy hasznos vagy? Mit várnak tőled?

### A Pónya-modell: a UX-es feladatainak mélysége

A UX-es szerepét általánosan az úgynevezett UX érettségi modellekkel (UX maturity model) szokták ábrázolni. De sokkal hasznosabb, ha egy teljesen más modellből indulunk ki. A Pónya Judit-féle modell eredetileg nem pontosan erre készült, de kitűnően alkalmazható annak megértésére, milyen mélységben veszel részt a tervezésben.

A modell lényege, hogy felülről lefelé haladva megállapíthatod, meddig terjed a te hatásköröd a szervezetben:

- **Grafikai tervezés:** Abban mindenki egyetért, hogy ezt dizájner végzi.
- **Felülettervezés, navigáció:** Jó esetben ezt is hagyják a dizájnernek -- bár nagy rendszereknél nagyon sokszor nem engedik a navigációs rendszert felülírni.
- **Információs architektúra:** Hogy mi legyen a gombfelirat, milyen mezők legyenek -- ez már kérdés, hogy te irányítod-e.
- **Követelmények (requirements):** Mondhatod-e, hogy legyen egy plusz mező, legyen egy checkbox, legyen más a felirat? Fogalmazhatsz-e meg követelményeket a rendszerrel szemben?
- **Tervezési stratégia:** Mondhatod-e azt, hogy mi legyen maga a rendszer?

Ez határozza meg leginkább, hogy rólad az emberek -- amíg nem ismernek személyesen -- mit gondolnak. Nem UX-esekről általában, hanem rólad konkrétan. Ha az illető soha nem találkozott UX stratégával, vagy olyan dizájnerrel, aki információs architektúrával foglalkozik, akkor a te feladatodnak is csak a grafikai tervezést fogja gondolni.

> **Figyelem!** Ha valaki úgy gondolja, hogy a te feladatod csak a grafika, akkor nem fog örülni, ha a követelményekbe beleszólsz. Hasonlóan téged is zavar, ha egy termékmenedzser (product manager) az arculatba akar beleszólni. Mindig tudd, hol húzódik a határ a kollégáid fejében.

### Az ISO 9241 és a valódi UX

Ha tényleg UX-et csinálunk, annak hat pontja kell hogy teljesüljön -- ezt az ISO 9241 szabvány rögzíti:

1. A felhasználók környezetük és feladataik explicit, objektív megértésén alapul. Ebben te részt veszel-e? Interjúzol-e, tesztelsz-e, ismered-e az adatokat?
2. A felhasználók a tervezés és a fejlesztés alatt végig be vannak vonva. Találkozol-e felhasználókkal? Van-e használhatósági teszt (usability test) a munkádnak?
3. A dizájn mozgatórugója és finomítása felhasználói kiértékelésen alapul -- leginkább használhatósági teszt, néha A/B teszt, és nem valamiféle elvont beszélgetés arról, hogy „szerintünk a felhasználók milyenek".
4. A folyamat iteratív. Lehet-e újra és újra átmenni a dizájnokon, ahogy a használhatósági tesztekből kiderülnek az eredmények?
5. A dizájn lefedi a teljes felhasználói élményt. Lehet-e túlmenni a képernyőn, a szoftveren? Lehet-e arra gondolni, milyen kontextusban használják?
6. A tervezőcsapat multidiszciplináris, és több perspektívát magába foglal. Nem mi vagyunk egyedül a tervezőcsapat.

> **Megjegyzés:** Ez az ISO szabvány adja meg azt a választ, hogy mitől lesz valami „UX". A UX stratégia (UX strategy) ezzel azonosítja, hogy egy szervezet mennyire UX-orientált.

### A feladatok megosztása a szervezetben

A gyakorlatban ezeket a feladatokat megosztjuk. Általában van egy üzleti elemző (business analyst) vagy domain szakértő (domain expert), akié a követelmények és a kutatás egy része. A termékmenedzserek (product manager) jobb esetben a struktúráig mennek fel, a tervezési stratégia az ő feladatuk szokott lenni.

Az értéklánc (value chain) azt határozza meg, hogy a szoftverből hogyan lesz termék -- és te ebben hol veszel részt. Részt veszel-e az alapkutatásban? Részt veszel-e a termékmenedzsmentben, hogy kitaláljátok, mi a termék? Vagy csak a fejlesztésben veszel részt? Részt veszel-e a termék ellenőrzésében? Ez nagyban befolyásolja a te pozíciódat.

> **Tipp:** Gondolkodj el arról, hogy te mit látsz a saját szervezetednek, a főnököd mit lát, a munkaköri leírásodban mi van -- és a többiek szerint mi a te szereped. Ez a négy perspektíva ritkán esik egybe.

## Junior, medior, senior: a szintek jelentése

Sokszor kérdezik: „Én már senior vagyok?" -- vagy: „Szerinted kiléptem már a junior dizájner szerepből?" Tisztázzuk, mit is jelentenek ezek a fogalmak, és nem csak a dizájner világban, hanem egy fejlesztőnél is. Mások mit gondolnak arról, mit jelent, ha valakinek azt látják a titulusában, hogy junior, senior, esetleg lead, principal vagy director?

### Gyakornok (intern)

A gyakornok egy menedzser számára az, aki még több pénzt visz, mint amennyit hoz. Ez a gyakornok egyszerű definíciója. A gyakornokot vagy nem fizetik, vagy becsületből fizetik. Alapvetően azért van ott, mert kicsit segít, de nem feltétlenül ért ahhoz a területhez, amit várnak tőle. A gyakornok mindenképpen egy fizetésbeli jelölés.

### Junior

A junior a Pareto-elv szerint az idő 20 százaléka alatt elérhető feladatok 80 százalékát képes megoldani önállóan. A junior tisztában van a feladattal és meg tudja oldani. A juniornak egy területe jó, kettőben még fejlődésre szorul, és alapvetően abban a folyamatban dolgozik, amit a csapat kitalált -- bizonyos lépéseket old meg. Mondjuk megrajzol egy képernyőt. Fejlődési iránya a szakmáján belüli fejlődés.

A juniortól soha nem lehet elvárás, hogy szakmai iránymutatás nélkül működjön.

### Medior

A medior az, akit oda lehet rakni a „gyártósorra". Ha egy szervezetben már tisztázva vannak a feladatok, be lehet rakni, és önállóan végzi a munkát. Ha valaki, aki ért az adott területhez, megmondja, hogy mit kell megcsinálni, a medior megcsinálja. Nem feltétlenül várnak tőle kreatív ötleteket, de amit kell, azt elvégzi.

A medior már beleszól a meetingbe, két területen is ott van. Míg a junior a szakmáján belül akar jobb lenni, addig a mediornak már a kommunikációs és prezentációs készségeit kell javítania ahhoz, hogy senior lehessen. A medior meglévő folyamatrendszerben képes egy részkomponenst megépíteni.

### Senior

A senior az, akire már rá lehet bízni embereket -- rá lehet bízni a juniorokat. El tudja magyarázni azt, amit épp csinál. Ez nagyon fontos. A senior másik definíciója: amennyiben nincs kialakítva a folyamat, ki tudja alakítani.

Ezért keresnek általában cégekhez új dizájnerként senior dizájnert: egy olyan embert keresnek, aki képes kialakítani a folyamatokat. Egy medior nem feltétlenül képes erre -- ő be tud menni egy olyan cégbe, ahol van ilyen feladatkör, van aki tisztában van azzal, hogy mit várnak ettől a szereptől, és képes ezt végrehajtani. Egy senior viszont egy ködös szerepben is képes kialakítani a saját működését, akkor is, ha egyedül van.

Egy területhez nagyon ért, kettőhöz ért. Amiben fejlődnie kell: más területek megértése, workshopfacilitálás, stratégia, empátia és elhivatottság.

> **A gyakorlatból:** Cégek azért keresnek senior dizájnert első dizájnernek, mert nekik olyan emberre van szükségük, aki nemcsak a feladatot tudja megoldani, hanem a folyamatot is felépíti -- amiben aztán a juniorok és mediorok dolgozhatnak.

### Lead és principal

A principal dizájner (principal designer) szakmailag nagyon magasan van, de nem menedzser. A saját szakterületét nagyon jól érti. A Zalando, a Spotify és még néhány társaság definíciója szerint a principal dizájner nem azonos a „head of" pozícióval -- a head of inkább menedzseri irányú, aki segíti a mediorokat, juniorokat és egy kicsit a seniorokat. A principal egy adott területnek hatalmas szakértője.

A lead dizájner (lead designer) is hasonló a principalhoz: egy területet nagyon ért, komplex szakmai kérdésekben őt érdemes megkeresni. Tőle már mindenképpen elvárt, hogy összefüggésében lássa a világot -- ne csak a saját területéhez értsen, hanem a kapcsolódó területeket is nagyon jól átlássa.

### Design director

A dizájnigazgató (design director) -- amit nem szabad összekeverni az art directorral -- már stratégiai tanácsokat ad, és a vezetőséget, tehát CEO- és alelnöki (vice president) szinten szolgálja ki a szervezetet.

> **Megjegyzés:** Az Org Design for Design Orgs című könyv kitűnő áttekintést ad ezekről a szintekről. A lényeg: ahogy feljebb mész, úgy tolódik a fókusz a szakmai végrehajtástól a folyamatépítésen át a stratégia felé.

## Szervezetek és folyamatok felépítése

### A klasszikus szervezetmenedzsment modell

A klasszikus szervezetmenedzsment elmélet szerint a szervezetet a cégalapító tulajdonos képviseli. Ebből is látszik, hogy ez az elmélet az iparosodás kezdetén jelent meg -- például Fordnál már biztosak lehetünk benne, hogy az alapító tulajdonos nem él. Ennek egyébként a forrásai még mélyebbre, a római patriarchális társadalomhoz vezetnek, ahol a házat a családfő képviselte, és tulajdonképpen mindenki ennek a kiterjesztése.

A klasszikus modell nem feltétlenül állja meg a helyét, ugyanakkor ismernünk érdemes, hiszen sok döntést máig ez alapján hoznak meg.

### Feladatlebontás és delegálás

A modell lényege: van az alapító tulajdonos, aki egy személyben kitalálja a céget. Mondjuk autót akar csinálni. Ahhoz felsorolja, mit kell megcsinálnia -- ezek a feladatok. Kell kerekeket csinálni, kell motort csinálni, mert addig nem lesz autó. Ezeket a feladatokat részekre bontja -- ezt úgy hívják, hogy feladatlebontási struktúra (Work Breakdown Structure, WBS) --, amíg nem lesz belőlük egyszerű feladat.

Egyedül nem tudja megcsinálni az autót, ezt ő is sejti, hiszen nincs ennyi ideje. Egy feladattal három dolgot tehet:

1. **Megcsinálja** -- de minden feladatot nem tud megcsinálni.
2. **Hátrébb sorolja** (depriorizálja) -- ezzel most nem foglalkozik.
3. **Delegálja** -- megkér valaki mást, hogy csinálja meg.

A delegálásnak is három lehetősége van:

- **Automatizálja**, tehát a számítógépet kéri meg. Például rábízhatod egy hírlevélküldő szoftverre, amelyben kijelölöd a közönséget és egy gombnyomással küldöd.
- **Belső munkatársra bízza**, akinek a motivációit kontrollálod.
- **Külső cégre bízza** (outsourcing).

> **A gyakorlatból:** Gondolj a főzés analógiájára. Elmehetsz étterembe (teljes kiszervezés), vehetsz készételt (félkész szolgáltatás), vehetsz feldolgozott húst és magad főzöl, vagy akár felnevelted a szójababot az erkélyeden. A kérdés mindig az, hogy a szolgáltatásnak milyen szintjét veszed meg kívülről, és mit csinálsz magad. Egy szervezetben ugyanez a logika működik minden feladatra.

### A szervezeti felépítés ábra

A klasszikus szervezeti felépítés ábra arról szól, hogy van a vezérigazgató (CEO), és ő a cég -- de nem mindent csinál maga, hanem egyes feladatokat kiadott. A marketinget a marketingigazgatónak, a napi feladatokat az operatív igazgatónak (COO), az eladást a sales igazgatónak. Ezek sem csinálják meg önmaguk: a marketingigazgató kiadta az online marketinget a helyettesnek, a kreatív direktornak a reklámokat -- és ezek tovább osztják a feladatot.

### Sorrendek, függőségek és a Gantt-ábra

Egy autó gyártásában sorrendek és függőségek vannak. Mikor kezdődik a marketing? Lehet, hogy akkor, amikor kész az autó -- de általában nem, hiszen tervek kellenek, hogyan fog kinézni az autó. Erről szól a Gantt-ábra (Gantt chart), amely a függőségeket definiálja.

Amikor delegálunk, elmondjuk, mit szeretnénk, mik a paraméterek, majd ellenőrizzük. A feladatokat folyamatokba szervezzük: a függő feladatok alkotnak egy folyamatot, és ezekhez határidőket rendelünk. Ha karácsonyra kész kell lenni, hogy meg tudják venni az emberek, akkor már a Black Friday napján piacon kell lenni. Addigra kész kell lenni a marketingnek, de ahhoz kell az autó -- és így megyünk visszafelé.

### Miért nem működik ez tökéletesen?

Mindenki tudja, hogy ez nem a valódi valóság. Ennek ellenére ez a vezető modell arról, hogyan működik egy szervezet. A folyamatok sosem egyirányúak, és gyakran kollaboratív hatások vannak.

Ez a dizájnban érvényesül a leginkább, mert abba mindenki bele akar szólni. Nem lehet a dizájnt az elejére rakni, mert a fejlesztő szól, hogy nem tudja megtenni. Ha a végére rakjuk, akkor érezzük, hogy gondolkodás nélkül lett lefejlesztve. Nem lehet a feladatokat könnyen mozgatni, és ez a modell nem kezeli a kollaborációt. Itt mindenkinek megvan a kis feladata, amiről eldönti, hogy megcsinálja-e.

> **Figyelem!** A klasszikus szervezeti modell nem kezel kollaborációt -- márpedig a dizájn jellegéből adódóan kollaboratív. Ez állandó súrlódást okoz a dizájnerek és a szervezet többi része között. Ha megérted ezt a feszültséget, jobban tudsz navigálni benne.

### Büdzsé, költségvetés és mozgástér

A feladat elvégzése értékteremtés, amiért általában fizetség jár. A részlegvezetők kapnak egy büdzsét (budget), ami a feladat ellátásához kell. Egy érett cégnél, ahol az alapító nem él, a vezető megkap egy meghatározott fizetést, és a költségvetést kategóriákra osztják: ennyi emberre, ennyi szoftverre költhető.

Tipikusan létszámkeretet (headcount) adnak ki -- hány embere lehet valakinek. A fizetéseket központi rendszer lövi be: fizetési sávokat rendelnek a titulusokhoz. Egy senior dizájner ennyi és ennyi között keres. Informatikai cégeknél van műszaki keret, amiből laptopot vagy új monitort vehetsz.

Változó, hogy adnak-e büdzsét és mire -- ez adja meg a mozgásteredet. Minden évben vita van a büdzsé méretéről. A részlegek mindig jelentenek költséget, és jó esetben hozzájárulnak a profithoz -- de ezt nagyon nehéz mérni. A kontrolling szól a költségekről: mi a költséghely (cost center) és mi a profitközpont (profit center). Próbálják összeszedni, mi mennyibe került.

> **Tipp:** A szervezeti felépítés ábra mögötti logika egyszerű: a vezető képviseli a céget, ő találja ki, milyen feladatokra van szükség. Ezeket alfeladatokra bontják, az alfeladatok sorrendje a folyamat, az alfeladatokat delegálják felelősökkel, határidőket és költségeket rendelnek hozzá, valamint a nyereséget is hozzá tudják csatolni. Ezért létezik a szervezeti felépítés ábra.

## Összefoglalás

A szervezeti szerep meghatározza, hogyan látnak téged a kollégáid -- akkor is, ha te egyedileg többre vagy képes. A UX-es feladatainak mélysége szervezetenként változik: van, ahol csak a grafikát várják tőled, és van, ahol a teljes tervezési stratégia a te kezedben van. A junior, medior, senior szintek nemcsak fizetési sávokat jelölnek, hanem a szakmai önállóság, a folyamatépítési képesség és a stratégiai gondolkodás fokozatait is. A szervezetek a klasszikus feladatlebontási és delegálási logika szerint épülnek fel, de a dizájn jellegéből adódóan nem illik ebbe a lineáris modellbe -- és ha ezt megérted, hatékonyabban tudsz navigálni a szervezeten belül.

## Ellenőrző kérdések

1. A Pónya-modell szerint milyen szintjei vannak a UX-es feladatainak, és te a saját szervezetedben melyik szintekig jutsz el?
2. Mi a lényegi különbség egy medior és egy senior dizájner között, és miért keresnek cégek első dizájnerként általában seniort?
3. A klasszikus szervezeti modell miért kezeli nehezen a dizájn kollaboratív jellegét?
