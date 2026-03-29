# 6. Agilis fejlesztés: elmélet és valóság

Az előző fejezetben láttuk, hogyan alakítják a bizalom, a befolyás és az értékrendek a szervezeti döntéshozatalt. Most nézzük meg, milyen keretrendszerek között zajlik mindez a gyakorlatban -- vagyis hogyan működik (és hogyan nem működik) az agilis fejlesztés a valóságban. Mert az agilitás nem pusztán módszertan: politikai erőtér, amelyben a fejlesztők, a dizájnerek és az üzleti oldal érdekei folyamatosan ütköznek.

## Conway törvénye: a szervezet lenyomata a rendszeren

1967-ben Melvin Conway matematikus a Harvard Business Review-ba küldött be egy cikket, amelynek lényegi megállapítása azóta is tartja magát: minden szervezet, amely valamilyen rendszert tervez, szükségszerűen olyan rendszert fog tervezni, amely a szervezet kommunikációs struktúrájának másolata. A hivatalos matematikai kifejezéssel élve: a rendszerterv struktúrája izomorf a szervezet struktúrájához.

Ez elsőre elvontnak tűnhet, de nagyon is konkrét következményei vannak. Ha egy szervezetnek négy alszervezete és négy terméktulajdonosa (product owner) van, akkor a rendszernek valószínűleg négy modulja lesz. Ha öt programozó ír egy fordítóprogramot, akkor valószínűleg egy négy-öt szakaszos fordítóprogram születik -- ahogy ezt úgy is megfogalmazták, hogy ha n embernek COBOL-fordítót kell írnia, az n-1 lépéses lesz, mert valakinek menedzsert kell játszania.

> **Megjegyzés:** Conway törvénye nem puszta megfigyelés -- matematikai képletekkel alátámasztott, az elmúlt 40-50 évben komolyan kutatott összefüggés. A rendszerterv struktúrája szükségszerűen követi a szervezet kommunikációs struktúráját.

Ennek két gyakorlati következménye van. Elfogadhatjuk, hogy ez így van, és ennek megfelelően próbálunk tervezni -- vagy megpróbáljuk szándékosan alakítani a kommunikációs struktúrát. Ez utóbbi a menedzsmentelmélet szempontjából a járhatóbb út: amikor rendszert akarok építeni, ki kell találnom, milyen struktúrájú rendszert szeretnék, majd egy ahhoz illő szervezetet kell építenem. De a hétköznapibb megoldás is működik: szándékosan kapcsolatokat teremteni más csapatokkal, elmenni velük kávézni, sörözni, vagy egyszerűen beleszólni a szervezet felépítésébe.

## Függőségek kezelése agilis szervezetekben

Amikor agilis projektmenedzsmentet (Agile project management) vezetünk be egy informatikai vállalkozásnál, és megpróbáljuk kialakítani a közös feladatkezelést, nagyon gyakran abba futunk bele, hogy a munkatársak nem a klasszikus „teendő -- munka -- kész" nézetet szeretnék látni. Mindig bevesznek egy új listát: „függőben, valakire vár". Valaki berakná munkába a feladatot, de közli, hogy ahhoz kéne a munkatársak listája, vagy valamilyen más inputra vár -- és visszarakja a „valakire vár" státuszba.

Az agilis módszertanban erre a problémára a sprint (sprint) a válasz. A termékelmaradásból (product backlog) a sprintelmaradásba (sprint backlog) elvileg csak olyan elem kerülhet, ami már nem vár senkire -- ami teljesíti az úgynevezett „készenlét definíciója" (definition of ready) követelményeit.

### Mit jelent a „definition of ready"?

A készenlét definíciója változó, de tipikusan ilyeneket tartalmaz: van drótváz, megvan az összes feltöltendő adat, elfogadták a drótvázat, végleges a szövegezés, megvan a tesztforgatókönyv, listázva vannak a mezőtípusok, le van írva minden gombról, hogy mit csinál, és a képernyők közötti összefüggés (flow) ismert. A UX-esnek bizonyos szempontból az a dolga, hogy mindezt elkészítse.

> **Tipp:** Ha terméktulajdonosként dolgozol, neked kutyakötelességed a „valakire vár" listát a lehető leginkább üresen tartani. Tartsd két-három „kész" feladatot pufferben, amit bármikor át tudsz húzni a sprintbe, ha valami akadályba ütközik.

### Miért buknak el a közös projektek?

Conway törvénye itt is érvényesül. Ha egy közös szolgáltatás -- például egy tervezési rendszer (design system) -- egy másik csapat feladata, akkor a mi csapatunk függőben fog rá várni. Vagy konfliktusok alakulnak ki abban, hogyan oldják meg. Hirtelen létrejön egy ad hoc szervezet: mondjuk hetente összeálló dizájnerekből és frontend fejlesztőkből álló csapat, amely nem fix szervezeti egység, de mégis egy újabb dolog, amire várni kell.

> **Figyelem!** Ha közös szolgáltatást -- például design systemet -- szeretnél létrehozni agilis környezetben, meg kell oldanod, hogy a csapatoknak ne kelljen egymásra várniuk, vagy olyan érdekelteket kell keresned, akiknek más okból megéri ez a várakozás.

## Az Agile nem a valóság

„Hamis állításból bármi következhet" -- ezt az arisztotelészi mondatot a 20. században Karl Popper filozófus és szociológus emelte a tudomány középpontjába. Popper szerint tudományos állításnak csak azt tekinthetjük, ami megcáfolható. A horoszkóp például nem ilyen: ha bejött, amit írt, látod, megmondta a horoszkóp; ha nem jött be, nem hittél benne eléggé. Ismerős ez az Agile környékéről?

### Az Agile Manifesztó és a Scrum ellentmondásai

Az agilis szoftverfejlesztés (Agile software development) a 80-as évek végéről, a Chrysler bérszámfejtő rendszerének (CCC) projektjéből nőtt ki. A CCC projekt bebukott, soha nem került élesbe. Megalkotói szerint a menedzsment tehetett róla; a menedzsment és több dolgozó szerint viszont a termék használhatatlan volt. A használhatóság és az Agile tehát nem mindig vannak jó viszonyban egymással.

Az Agile Manifesztó (Agile Manifesto) négy értéket fogalmaz meg:

- Egyének és kölcsönhatások folyamatok és eszközök helyett
- Működő szoftver kiterjedt dokumentáció helyett
- Ügyfél-együttműködés szerződés-egyeztetés helyett
- Reagálás a változásra tervkövetés helyett

Csakhogy a Scrum -- amely az agilitás legelterjedtebb megvalósítása -- pontosan ezek ellenkezőjét csinálja. A Scrum egy folyamat- és eszközkészlet, kötelező meetingekkel. Nem az egyénről szól. Cserébe a működőképes dokumentáció egy részét a szervezetek jelentős része eldobta. A felhasználói kézikönyvek eltűnésének örülhetünk, de a rendes specifikáció és az architektúraterv hiányának már nem feltétlenül. A 90-es évek szlogenje lényegében ez volt: „Eddig se csináltuk, most már mondjuk ki, hogy nem is fogjuk."

> **A gyakorlatból:** Hogy mennyire működik együtt az üzleti oldal és a fejlesztőcsapat, azt leginkább a köztük lévő szervezeti viszony politikája határozza meg. Ha a politikai helyzet úgy kívánja, iszonyatos szerződés-egyeztetésekbe torkollhatnak a beszélgetések -- ezt a társadalmi szerződés (social contract) fogja eldönteni, nem az, hogy „agilisak vagyunk-e".

### Az agilis elvek kritikája

Nézzük végig az Agile alapelveit, és vessük össze a valósággal:

**„Az elsődleges prioritás az ügyféligények kielégítése korai és folyamatos értékes szoftver szállításával."** -- Egy fejlesztőcsapatnak politikailag nem ez az érdeke. Az Agile-t általában a belső motiváció és a morál megtartásáért vezetik be, és ilyenkor tulajdonképpen egy kívánságlista jön a fejlesztőktől.

**„Üdvözöljük a változó követelményeket, még a fejlesztés kései stádiumaiban is."** -- A fejlesztőnek nem érdeke a változás, főleg nem érdeke a változó követelmény. Ezért vannak egyáltalán UX-esek a szervezetekben: hogy azok a változások, amelyek elkerülhetetlenek, minél inkább a prototípusokon történjenek meg, ne a fejlesztési folyamat során.

**„Működő szoftver szállítása minél sűrűbben."** -- Ezzel nincs vita, de nagyon gyakran az adott szoftvert, amit kiadnak, úgy is hagyják. Az iteráció is tulajdonképpen kivonult a tervezésbe: a UX-esek leiterálják a használhatósági teszttel, megmondják, mit kell lefejleszteni, a fejlesztők egyszer lefejlesztik, és soha többé nem nyúlnak hozzá.

> **Megjegyzés:** A legtöbb agilis szoftver azért gyenge használhatóságú, mert teljesíti a funkcionális követelményeit -- és ezzel már „működővé" válik. Ez leginkább egy orosz gyárból kézi erővel kilökött traktorra hasonlít, amelynek ott helyben leesnek a kerekei, de a gyárból kigurult, és minden alkatrésze megvan.

**„A projekteket motivált egyének köré építjük."** -- A szervezetek nem így működnek. Egy szervezet attól válik fenntarthatóvá, hogy nem egyének, hanem szerepek köré van építve. Ha valaki távozik -- külföldre költözik, elüti a villamos --, másnap jöhet egy új ember ugyanabba a szerepbe, és fél év múlva ugyanott leszünk. Ha nem így lenne, a szervezetek nem tudnának felskálázódni százas, ezres nagyságrendbe.

**„A face-to-face beszélgetés a leghatékonyabb információátadás."** -- Nem igaz általánosan. Nagyon az információtól függ: rengeteg információ van, amelyet hatékonyan írásban lehet átadni. Információja válogatja, hogy egyesével, csapatszinten, élőben vagy írásban érdemes megosztani.

**„A legjobb architektúrák, követelmények és tervek az önszerveződő csapatokból jönnek."** -- Nem igaz. 1994 óta a CHAOS Report (Chaos Report) azt mutatja, hogy a működő követelmények és tervek elsődleges mérőszáma a felhasználókkal -- nem ügyfelekkel, felhasználókkal -- való interakció gyakorisága és sűrűsége.

### Az ember nem gomba

A Scrum szerint nincsenek alcsoportok, nincsenek titulusok, és a felelősség az egész fejlesztőcsapatra mint egységre hárul. Amennyiben mindez igaz lenne, az ember egy gomba lenne -- ez ugyanis a telepes szerkezetű élőlények jellemzője.

Az antropológia egyik elsődleges szabálya, hogy az emberi szervezetek -- az emberek csoportjai -- ugyanúgy épülnek fel, mint az ember szervezete. Ugyan kezdetben „őssejtek" vannak, tehát mindenki egyforma, de hamar kialakulnak a szervek. Ha egy rakás klónt beküldenénk egy fejlesztőtanfolyamra, elvégeznék a Scrum-tanfolyamot, majd nekik adnánk egy szoftvert, előbb-utóbb akkor is kialakulna a tesztelési, üzleti elemzési és egyéb alcsoport. Kialakulnának a titulusok, és kialakulnának a célfeladatok.

> **Figyelem!** Ha azzal találkozol, hogy egy szervezetre azt mondják, nem követi elég pontosan a Scrumot, vagy nem elég agilis, és ezért vannak szervezeti problémái -- ne ijedj meg. Ezek eleve elérhetetlen dolgok. Az agilitás antropológiai és politikai szempontból értelmezhetetlen: a fejlesztők politikai érdekei nem egyeznek az agilitásban lefektetett érdekekkel, a Scrum működése pedig nem egyezik az antropológiában megismert emberi alapműködéssel.

## Mitől sikeres egy projekt valójában? A CHAOS Report

Ha nem az agilitástól lesz sikeres egy projekt, akkor mitől? 1994 óta minden évben (vagy kijelölt években) elkészül a CHAOS Report (Chaos Report) jelentés, amely a szoftverprojektek sikerét és kudarcát vizsgálja tudományos módszerekkel.

### A kudarc okai

A jelentés a következő okokat azonosítja, amelyek miatt egy projekt elbukhat:

**Nem teljesek a követelmények.** Ez a legfontosabb ok. Ha nem tudjuk, mit kell lefejleszteni, és csak a határidő előtt egy nappal derül ki, könnyen kifutunk az időből vagy a pénzből. Az agilitás megpróbálja feloldani, de nem feltétlenül sikeresen. A UX ezen úgy segít, hogy segíti definiálni a követelményrendszert, és egy megfelelő kutatás esetén ez a követelményrendszer követni fogja, mire van ténylegesen szüksége a piacnak.

**Nincsenek bevonva a felhasználók.** Ez a második legerősebb indok. A 9241-210-es folyamatszabvány (process standard) előírja, hogy a felhasználók folyamatosan legyenek bevonva a fejlesztés során. Attól lesz az egész User Experience Design és nem csak „design", hogy van adatunk -- lehetőleg közvetlen, objektív és kvalitatív adatunk -- arról, mire van szüksége a felhasználónak.

**Alulméretezett büdzsé.** Ezzel nehéz mit kezdeni, de a UX olcsóbban megmondja, mit kell csinálni, és abból könnyebb kiszámolni a fejlesztési büdzsét. Jó esetben a projekt költségvetésének 10%-a tervezés, ideális esetben 20%.

> **Tipp:** Ha a projekt költségvetésének legalább 10%-át tervezésre fordítod, az segít pontosabban belőni a teljes büdzsét. Ideális esetben 20%, de az azért már tényleg az ideális eset.

**Nincs valós felhasználói input.** Majd a menedzser megmondja, a PM megmondja, a PO megmondja -- de ha ezek nem valós piaci tapasztalatokból, terepkutatásból, interjúkból és számokból érkeznek, hanem sztereotípiák vagy a PO saját kis elképzelése a világról, az problémássá teheti a projektet.

**Nem teljes a specifikáció.** Nem definiáljuk elég jól a szélsőséges helyzeteket. Egy klasszikus példa a mobil: a mobilokon folyamatosan elmegy az internet, és erre terveznünk kell. A programozók számára tiszta specifikációt kell leadni.

**Sokat változik a specifikáció menet közben.** Bármit is mond az Agile, ez problémát okoz. A sprintek úgy próbálják kezelni, hogy nem fejlesztenek le olyat, aminek a specifikációja nem végleges -- de ehhez az kell, hogy a változások a tervezési folyamatban fussanak le, egy iteratív, lehetőleg felhasználói tesztekkel iteráló tervezési folyamatban.

### A siker titka

A CHAOS Report szerint a projekt leginkább attól lesz sikeres, ha bevonjuk a felhasználókat -- legalább a prototípus szakaszra, de alapvetően a teljes fejlesztésbe. Nyilvánvalóan kell a felsővezetői támogatás is, és az, hogy mindenki számára tiszták legyenek a követelmények. Ezt mondja 26 éve a CHAOS Report.

### A komplexitás és a döntési késleltetés

A jelentés bevezetett egy új fogalmat is: minél komplexebb egy projekt, annál valószínűtlenebb a sikere. A komplexitást pontrendszerben mérik:

- Mennyire homogén a felhasználói bázis? Ha heterogén: egy pont.
- Hány helyen van a fejlesztőcsapat? Ha több helyen: egy pont.
- Hány helyen vannak azok, akiket a fejlesztőcsapat megkérdez, ha nem tudják a választ? Ha több helyen: egy pont.
- Hány nem kooperáló csapat van, akikkel mégis dolgozni kell? Két pont.
- Hány nem kooperáló érdekelt van? Három pont.
- Mennyire nagy a projekt szkópja? Egy pont.
- Mennyire tiszta, hogy mi a minimum követelmény? Egy pont.
- Mennyire ködösek a követelmények (fuzziness)? Egy pont.
- Mennyire diverzek és sokoldalúak a célok? Két pont.
- Mennyire innovatív a fejlesztés? Három pont.

> **Megjegyzés:** Az agilitás valójában sikeresebb projekteket eredményez -- de nem azért, mert agilis, hanem mert alacsony a döntési késleltetése. Ha van egy kérdés, amiben dönteni kell, az agilis szervezet hamarabb dönt, mint a nem agilis. A CHAOS Report szerint ez az egyik elsődleges sikerességi faktor.

## A szoftverfejlesztés folyamatai és eszközei

Az informatika alapfolyamatai ötlépcsősek: specifikáció, tervezés, fejlesztés, tesztelés és üzemeltetés. Magyarul: mit csinálunk, hogyan csináljuk, megcsináljuk, megnézzük, hogy úgy jó-e, majd működtetjük. Elvi szinten minden informatikai rendszerben ezek a lépések szükségesek, méghozzá ebben a sorrendben. A kérdés az, hogy mekkora fókusszal, milyen sűrűséggel és milyen granularitásban: a teljes szoftvert tervezem-e meg, vagy egy mezőt, amit most kitalálok, és rögtön megtervezem.

Ami ebből általában hiányzik, az a „miért". Miért csinálom azt, amit? És miért úgy, ahogy? Ennek kezelése az informatikában a követelményelemzés (requirements engineering) feladata.

### Logikai és fizikai terv

Az informatikában létezik két szintű terv. A logikai terv -- körülbelül úgy, mint a drótváz -- nem foglalkozik bizonyos technikai paraméterekkel, hivatalosan platformfüggetlen modellnek (platform independent model) is hívják. A fizikai terv -- mint a tényleges, teljes képernyőterv (mockup) -- már foglalkozik a konkrét platformmal: Windows, mobil vagy bármi más.

A technikai szűkítő tényezőket (technical constraints) a fizikai modellekbe szokás rakni. A technikai limiteket általában az architektúradokumentum tartalmazza -- bár agilis környezetben nagyon ritkán írják meg. A piaci korlátokat a specifikáció tartalmazza, a logikai korlátokat pedig a rendszerterv.

### A három alaprendszer

Az informatikában általában három rendszerben dolgoznak a csapattagok:

**Verziókezelő rendszer (version control system).** A lényege, hogy ha valamiről meggondolom magam vagy rosszul csináltam, vissza tudjak lépni, és vissza tudjam keresni a változásokat. Ma szinte kizárólag a Git nevű rendszert használják erre.

**Feladatkezelő rendszer (project management system).** Tipikusan Jira, Asana vagy Redmine -- egyfelől tartalmazza a követelményeket, másfelől azt, hogy kinek mit kell megcsinálnia.

**Tudásmenedzsment rendszer (knowledge management system).** Leírja a miérteket, leírja, hogyan vannak a dolgok, tartalmazza a menet közbeni dokumentumokat. Ha valami nem derülne ki a forráskódból, vagy szükség van telepítési leírásokra, ide lehet fordulni. Tipikusan egy Wiki: Confluence a Jira-világban, SharePoint a Microsoft-világban, vagy a DevOps Wiki.

### A dizájner eszközrendszere

A dizájnnak mindig vannak -- vagy jó esetben egy UX-dizájnnak vannak -- prototípusai. Ezekre jó esetben van egy pontalapú visszajelzési rendszer (point feedback system), amelyben nem csak úgy lehet kommentelni a képernyőt, hanem a képernyő adott pontját ki lehet jelölni. Szerencsésebb lenne, ha ez rögtön a feladatkezelőbe menne, de általában sajnos nem megy.

Az átadásnak a prototípus csak egy része. Mellette van egy szöveges dokumentum -- tipikusan a wikin --, amely leírja az adatstruktúrákat, a követelményeket és a működést. Az informatika ugyanis mindig különválasztja a struktúrát (milyen adatok vannak, például mit jelent a „cím": irányítószám, település, közterület neve, házszám, lépcsőház, ajtószám, vagy egyetlen hatalmas blokk) és a működést (menteni lehet-e, újat hozzáadni, törölni lehet-e, kinek van joga törölni, és hogyan működnek ezek a műveletek).

> **A gyakorlatból:** Az átadási módszert érdemes tudatosan kialakítani. Láttam már kikapcsolható rétegeket a képernyőterveken, külön dokumentációs rendszert a kommentek típusozásával, fejlesztői átadórendszert (például Zeplin), és olyat is -- mi is így csináljuk --, hogy a prototípus mellett egy szöveges dokumentum leírja az adatstruktúrákat és a működést.

## Összefoglalás

Az agilis fejlesztés messze nem az az egyszerű „csodamódszer", amilyennek sokan beállítják. Conway törvénye szerint a rendszer mindig a szervezet tükre lesz -- ezt nem lehet megkerülni, csak tudatosan alakítani. Az Agile Manifesztó számos elve ütközik a szervezetek valós működésével, az antropológiai alapokkal és a fejlesztők politikai érdekeivel. A CHAOS Report évtizedek óta azt mutatja, hogy a projektek sikerét nem az agilitás önmagában határozza meg, hanem a teljes követelmények, a felhasználók bevonása és az alacsony döntési késleltetés. A szoftverfejlesztés alapfolyamatai -- specifikáció, tervezés, fejlesztés, tesztelés, üzemeltetés -- sorrendjükben változatlanok; a kérdés csupán az, milyen fókusszal és granularitásban hajtjuk őket végre.

## Ellenőrző kérdések

- Mi Conway törvénye, és hogyan befolyásolja egy szoftver felépítését?
- Miért mondhatjuk, hogy az Agile Manifesztó elvei és a Scrum gyakorlata ellentmondásban vannak egymással?
- A CHAOS Report szerint melyek a projektkudarc legfontosabb okai, és hogyan segíthet a UX ezek megelőzésében?
- Miért nem elég a „működő szoftver" mint sikerességi mérce, és mi a szerepe a döntési késleltetésnek a projektek sikerében?
