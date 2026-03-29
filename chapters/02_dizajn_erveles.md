# 2. Dizájnérvelés és dizájnkritika

Az előző fejezetben megismerted a különböző érdekelt feleket és perszonáikat -- azt, hogy kinek milyen motivációi és céljai vannak a tervezési folyamatban. Most egy lépéssel továbbmegyünk: nemcsak a saját dizájnunk mellett kell tudnunk érvelni, hanem mások munkájáról is konstruktív véleményt kell mondanunk. Legyen szó egy dizájnstúdió javaslatáról, egy kolléga kérdéséről, egy érdekelt fél által küldött screenshotról, egy InVision- vagy Marvel-dokumentumról, esetleg a fejlesztők kész megoldásáról -- a kritika adása a dizájner mindennapjainak része.

## Minden a célokról szól

Egy rövid emlékeztető: UX-ben minden a célokról szól. Nem létezik „abszolút felhasználói élmény (user experience)". A Netpincér és a Tinder felhasználói élménye közül melyik a jobb? Az attól függ, mit szeretnél csinálni. Ha ételhez szeretnél jutni, a Tinder erre rendkívül kényelmetlen. Nem igazán lehet beállítani, hogy milyen nemű vagy korú futárokkal szeretnél találkozni, más paramétereket sem tudsz megadni a futárokon -- kicsit lutri, hogy milyen futár fogja kihozni az ételedet. Ráadásul nem is feltétlen az étel lenne a lényeg.

Persze mindkettővel lehet mindkettőt: egy kollégám mesélte, hogy megvolt a futár száma, és visszahívta. Tinderen is írhatsz mindenkinek, aki visszajelöl, hogy küldjön neked pizzát erre a címre -- előbb-utóbb valószínűleg küldenek is. De nem erre használjuk ezeket az alkalmazásokat.

A lényeg az, hogy a felhasználói élményed attól függ, mit szeretnél elérni. A szükségleteid követik a céljaidat, és az, amit csinálsz, elsősorban attól függ, mit érzel szükségletednek.

## A különböző szereplők céljai

Te sem vagy független a saját céljaidtól -- erről már sokat beszéltünk, amikor a saját perszonád felírásáról volt szó. De gondold végig, mennyire mások az egyes szereplők céljai:

- A **felhasználó** gyorsan akar fizetni, le akarja tudni a feladatát, minél gyorsabban túl akar esni rajta.
- A **fejlesztő** mentális kihívást keres, fenntartható architektúrát szeretne építeni. Lehetőleg egyszer akarja megcsinálni a dolgot -- bármennyire is nem ezt mondja ki az Agile. Őt az érdekli, hogyan lesz valami univerzális, mert minél több univerzális komponenst tartalmaz a rendszer, annál gyorsabban tud újabb elemeket hozzáépíteni.
- A **dizájnernek** vannak portfóliócéljai, esztétikai céljai, karriercéljai -- amik a többieknek esetleg nincsenek.

> **Megjegyzés:** A szükségletek cselekedetekre és kérdésekre bátorítanak minket. A cselekedeteket funkciók elégítik ki egy felületen, a kérdéseket pedig információk válaszolják meg. A kérdéseket információs szükségletnek (information need) is hívjuk.

Vannak biológiai szükségleteink, amelyekkel a kognitív pszichológia foglalkozik, és vannak funkcionális szükségleteink az adott feladattal kapcsolatban.

## A jó kritika az információt döntéshez köti

Minden egyes feliratnál kérdéses, hogy milyen kérdésre válaszol. De nemcsak ez a kérdés -- egy picit tovább kell menni. Vegyünk egy irányítópultot (dashboard): látod rajta, hogy mondjuk 300 nyitott feladat (task) van jelenleg a rendszerben. Rendben, de milyen döntést segít meghozni ez az információ? Mit teszel vele?

Alapvetően egy döntés lehet valós döntés -- a való világban hozott döntés --, vagy navigációs döntés, amelyben ellapoztok erről a képernyőről. A kérdés mindig az: a válasz ismerete hogyan változtat a viselkedéseden?

> **Figyelem!** Ha egy irányítópulton lévő információ nem változtat a felhasználó viselkedésén, akkor az az információ nem feltétlen való oda. Főleg irányítópultoknál ez az egyik legfontosabb kérdés.

## A kritika háromféle lehet

A kritikát mindig a célokhoz viszonyítjuk. Alapvetően háromfajta kritikát különböztetünk meg:

### Reaktív kritika

„Úristen, az unokaöcsém jobbat rajzolt!" -- ez nyilvánvalóan nem javasolt. Ez érzelmi reakció, amiben semmi konstruktív nincs.

### Megoldásorientált kritika

Ez az, amire sokan hajlamosak vagyunk: rögtön a megoldásunkkal kezdünk. „Jobb lenne, ha azok a gombok rádiógombok (radio button) helyett inkább lenyitható menük (dropdown) lennének." Lehet javaslatot adni, de soha ne javaslattal kezdd.

### Célorientált kritika

Ehelyett legyél célorientált. Ha az a cél, hogy a felhasználó kiválasszon egy elemet, és legalább nyolc elem van, akkor gondold végig a konkrét feladatot: ha a felhasználó ritkán változtatja meg az értéket, a rendszer alapvetően jól állítja be, és a felhasználó tisztában van az elemkészlettel, akkor érdemesebb lenyitható menüt használni, mert kevesebb helyet foglal, és a felhasználó pontosan ismeri azokat az eseteket, amikor módosítani akarja.

> **A gyakorlatból:** Ha az a cél, hogy a felhasználó végiggondolja, érdemes-e valamit kifizetnie, és ehhez látni akarjuk a bankszámlaegyenlegét, akkor azt nem a többi információ közé kell rejteni, mert ott csak elveszik.

## A dizájnkritika négy lépése

Alapvetően dizájnkritikát négy lépésben adunk:

1. **Kijelentjük, mi a dizájn célja.** Mit gondolunk, ezzel a dizájnnal éppen mit akar elérni a tervező?
2. **Egyetértünk a célban.** Ha ebben egyetértünk, akkor megnézzük, milyen elemek hivatottak ezt a konkrét célt elérni.
3. **Megjelöljük a problémás elemeket.** Ezért használunk olyan eszközöket, amelyeken ki lehet jelölni az adott elemeket -- például InVision vagy Marvel --, mindig egy konkrét pontra mutatunk: ezekkel van gond ezen cél tekintetében.
4. **Megindokoljuk, miért nem hatékonyak.** Természetesen indokolni kell, hogy miért gondoljuk ezeket az elemeket nem hatékonynak az adott cél elérésében.

> **Tipp:** A cél mindig meghatároz egy koordináta-rendszert, és abban lehet valami jó vagy rossz. Ha nincs kitűzött cél, nincs mihez képest értékelni -- tehát mindig kezdd a cél kimondásával.

## A másik döntése legtöbbször szándékos

Azt is tudnod kell, hogy a másik döntése legtöbbször szándékos. Nem mindig -- például egy programozó tipográfiai döntései nem feltétlen azok --, de nagyon sokszor igen.

Ami fontos: ne feltételezz. Ne feltételezd se azt, hogy szándékos, se azt, hogy nem szándékos. Ehelyett kérdezd meg: „Miért így van? Mi az oka annak, hogy ez ilyen?" Ha kapsz választ, akkor mondhatod ki, hogy téged ez miért zavar, vagy miért gondolod, hogy a felhasználót zavarni fogja.

> **Figyelem!** Lehetséges, hogy valami csak téged zavar. Ezt nagyon jól kell tudni. A személyes ízlésed és a felhasználói szükségletek között éles különbséget kell tenned.

## Kutatás nélkül nincs kritika

Honnan tudjuk, mi a felhasználó célja? Rendkívül sokat kell kutatni. Vagy van kutatásod, vagy csinálni kell. Példaként: a Stratnál az a jellemző, hogy legalább öt alapinterjú van projektenként -- addig nem kezdenek el semmit lerajzolni. Majd minden egyes modulnak három használhatósági tesztköre van, és azokban is felvegyülnek interjúelemek. Ez viszonylag megszokott az iparban.

Ez alapján ülünk a tárgyalóasztalnál: mindannyian ismerjük a felhasználó viselkedését, és ennek alapján tudunk érveket felsorakoztatni.

> **Tipp:** Érdemes kutatni. Kutatás nélkül a kritikád nem több személyes véleménynél, és a tárgyalóasztalnál mindig az nyer, akinek adatai vannak.

## Milyen célok mentén kritizálunk?

Milyen célok lehetnek? Három fő szempont:

- **Üzleti célok (business goals):** Mit akar elérni az üzlet? Sok vevőt, könnyű használatot, jó értékesítést -- ez az elsődleges.
- **Felhasználói célok és kontextus:** Mit akar a felhasználó, mi az ő célja, milyen helyzetben használja a terméket?
- **Dizájnalapelvek (design principles):** Ezek mindig a leggyengébb érvek, de azért fontosak -- egy dizájn mennyire felel meg az általános tervezési alapelveknek.

### Kontextus, amire nem gondolunk

Nagyon sokszor olyan szempontból kell kritizálnod dizájnokat, amire az adott tervező -- legyen fejlesztő vagy dizájner -- nem gondolt. Tipikusan ilyen az akadálymentesség (accessibility): nem gondolta végig, hogyan használja egy színtévesztő a szoftvert. Színtévesztőből nagyon sok van. Kevesebb van erősen gyengénlátóból, de az is fontos felhasználói szempont, és a gyengénlátóból is többféle van -- nem mindenki teljesen vak.

Van, hogy a dizájn nem célban rossz, hanem a kontextushoz nem passzol jól. Ilyen például, amikor a felhasználó családos, és a tervezésnél ezt nem vették figyelembe.

### Képernyő kontra feladatfolyamat

Nagyon gyakran hajlamos egy dizájner csak az adott képernyőben gondolkodni. Az érdekelt felet viszont az érdekli, hogy az adott feladat szempontjából hogyan stimmel a feladatfolyamat (flow). Ez a különbség a részletek és a nagy kép között -- és mindkettőt figyelembe kell venni a kritikában.

## Összefoglalás

A dizájnkritika nem ízlés kérdése, hanem célok kérdése. Mindig a felhasználói, üzleti és tervezési célokhoz kell viszonyítanunk az értékelésünket. A konstruktív kritika négy lépésből áll: megállapítjuk a célt, azonosítjuk a releváns elemeket, megjelöljük a problémásakat, és megindokoljuk az álláspontunkat. Soha ne kezdj reaktív érzelmekkel vagy kész megoldással -- kérdezd meg, miért született az adott döntés, és válaszd el a személyes ízlésedet a felhasználó valós szükségleteitől. Kutatás nélkül pedig nincs hiteles kritika.

## Ellenőrző kérdések

1. Milyen háromféle kritikát különböztetünk meg, és miért a célorientált a javasolt?
2. Sorold fel a dizájnkritika négy lépését, és magyarázd el, miért fontos a sorrend!
3. Miért fontos különbséget tenni a személyes ízlésed és a felhasználó szükségletei között, amikor kritikát adsz?
