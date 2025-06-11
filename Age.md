Iga päeva lõpus kirjutab igaüks enda kohta päevikusse päeva peamise sündmuse, avastuse, kogemuse, nurjumise,..
koos mõttega, mida ta sellest õppis (vt eespool Kolbi mudelit).
See võib hõlmata:
- arenduse osa (tehnilisi oskusi, ...)
- meeskonnas toimetamist (koostööd, arutelusid, otsuseid, ...)
- rolle (enda rolliga toimetulek, rollis püsimist, ...)
- kliendisuhtlust 
- enda ja/või meeskonna tööharjumusi ja nende muutumist
- ...
- mida tegin kuidas läks ja mis homme paremini

# Esmaspäev 09.06

Väga enesekindlalt oli mul plaan ära õppida react.js, aga tuli ikkagi välja, et see on liiga aega nõudev ja minu enda läpakas ei läinud see üldsegi tööle ning jooksis kokku. Kuna ka tiimis veel 3 liiget ei ole react.js õppinud, siis jäi selle kasutamine ära. Umbes pool tänasest päevast läks selle peale kaotsi, mis tekitas minus suurt väsimust ja pinget.

Alustasin frontendi poolest lehtede ühendamisega 
* Testi koostaja vaates tegin korda sisselogimise lehe (login.html), ühtlustasin stiili, näiteks et nuppud oleksid samas stiilis.
* Kontrollisin nuppude töötamist sisselogimise ja registreerimise lehel, testi koostaja vaates avalehel, juhendilehel ning kontaktide lehel ning panin kõigele nende lehtedel data targetid ning ka pop-up targetid. Pop-upide ja nende targetite lisamine lehele oli üks uutest asjadest, mida ma õppisin.
* Hakkasin ka projekti repo kasutasid paremini organiseerima ja kindlat strukuuri looma.

Püsisin enda rollis, mis tähendab, et tegelesin frontendi poolega ning vastutasin dokumenteerimise eest. Meeskond ise oli ka oma rollides väga sees.

Meeskonnaga otsustasime kasutama hakkama Dockkerit, mille ma ka endale paigaldasin. Selle kaudu hakkan testima lehe toimimist - vajalik, kuna klient ega kool meile domeeni ei paku. See protsess oli pikk ja segane, kuid asi sai lõpuks tööle.

Mingil määral muutus keskkond, kus oma koodi kirjutan - muidu kirjutasin koodi GitHubi codespace's, kuid nüüd kolisin ümber GitHubi Desktoppi. 

Olen harjunud enda töö ajal umbes iga 1,5 tunni tagant 15-minutilisi pause tegema, aga täna sai tehtud ainult ühe 30-minutilise pausi, et lõunat süüa. 

Homme on mul isiklik plaan end andmebaasi ja frontendi ühendamisega tegeleda ning võiksin ka rohkem rahu säilitada, kui asjad ei tööta või ei õnnestu.

# Teisipäev 10.06

Täna tegelesin põhiliselt ainult css failide korrastamisega, mis tähendab, et ühtlustasin lehtede stiile ning eemaldasin suuremad kordused. See oli ka üks minu rollidest - ühtlustada veebilehe disaini. Samuti organiseerisin repos main-frontend kausta paremini - panin kõik HTMLi, CSSi, PHP ja scripti failid oma vastavatesse kaustadesse ning vastavalt muutsin ka kõikides failides failide vahelise ühenduse teekondi, et nupud ja muu kõik töötaks. 

Kuna me ei leppinud enne praktikat kokku, et kõik failid ja muu tuleb koostada inglise keeles, siis oli täna minu teha ka failide nimede muutmine eesti keelest inglise keelde. See võttis kohutavalt palju aega. Sven andis küll mulle soovituse kasutada frame worki, et ei peaks kogu seda õlesannet käsitsi teha, aga kuna ma ei ole seda õppinud, siis ma ei teinud seda. Frame worki õppimine oleks ka võtnud liiga kaua aega.

Põhiline mida ma täna õppisin:
* Tiimiga tuleks enne koodi kirjutamist kokku leppida, mis keeles failide nimed ja muu on, et ei peaks pärast ühtlustamisega tühja tööd tegema
* Mõistlik oleks ka juba projekti alguses failid õigetesse kaustadesse panna, et ei oleks vaja pärast tühja tööd teha
* Kui faili teekond on näiteks src="index.html", siis on vale kui kirjutan koodi "/index.hmtl", kuna siis ei leia arvuti neid faile üles :)

Põhiliselt tundsin, et tegin täna tühja tööd.

# Kolmapäev 11.06

Tänase päeva suur õppetund ja meeldetuletus oli, et on väga oluline mis järjekorras on HTML failis scriptidele ja CSS failidele viidatud. Scripti failide puhul kui järjekord on vale, siis ei pruugi asjad tööle minna. Näiteks selleks, et popup delete.js tööle läheks, peab olema HTMLis enne viidatud popuphelper.js-ile ja seejärel delete.js-le. CSS järjekordade puhul kirjutab kõige viimasena viidatud CSS fail üle eelnevalt viidatud CSS failide sisu.

Täna oli vaja ka kohaneda sellega, et üks tiimiliige lahkus, mul endale see suurt mõju ei avaldanud, aga oli vaja sellega seoses teisi aidata ja toetada.

Täna tegin:
* Tegin admini lehed korda - ühtlustasin stiili, lisasin konto koostamise nupu ning ühendasin oma vahel lehed
* Pop-upid admini lehtedele - kustuta konto ja muuda parool popupid
* Eemaldasin login lehelt üleliigsed funktsioonid näiteks 
* Üritasin css faile puhastada ja eemaldada kordused - lõpuni ei jõudnud
