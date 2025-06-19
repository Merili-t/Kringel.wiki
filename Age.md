# Kokkuvõte suvepraktikast

Minu jaoks oli kõige olulisem sündmus, kui me saime 12.06 tagasisidet ühelt ülikooli IT-mehelt, kes rääkis meile kui oluline on meeskonnas koostöö ja omavaheline suhtlus. See aitas mul mõista, et kui koostöö on halb, siis ei tule ka meie projektist midagi välja. Oma vahel on vaja pidevalt suhelda, et me saaksime kõik õigesti aru, milline peab meie rakendus välja nägema, millised peavad olema selle funktsioonid, milline peab olema kasutajaliides ning milline peab olema andmebaas. Kui mingi projekti osa jääb lonkama ja ei ole korrektselt ülesehitatud, mõjutab see kogu projekti. Kui keegi meeskonnas ei tee piisavalt koostööd ja ei suhtle teistega, on raske ülejäänud liikmetel parandada vigu ja saada funktsioonid efektiivselt tööle ilma liigse ajakaotusega. Rakenduse töötamise vigu peame lahendama koos ning tuleb kaotada mõtteviis "Mina seda koodijuppi ei kirjutanud, tekkinud viga ei ole minu probleem ja loodan, et keegi teine parandab selle ära". Kui leian vea, siis annan seda kogu meeskonnale teada, et saaksime sellele lahenduse leida.

Koostöö ja omavaheline suhtlus on ka üks peamiseid asju, mida ma õppisin. Minu jaoks oli ka uus teadmine API ühendused ning kuidas neid teha. Ma ilmselt seda päris selgeks selle lühikese ajaga veel ei saanud, aga ma nüüd enam vähem mõistan kust kuidas mingeid andmeid andmebaasist kätte saada. Üks kõige olulisemaid asju, mida ma õppisin on see kui vähe ma tegelikult oskan ja veebilehe tegemisest tean.

Kogu praktika andis hea algse ettekujutuse, milline hakkab tulevikus välja nägema projekti tegemine ning meeskonnavaheline koostöö. Suhtlemine liikmetega mängib palju olulisemat rolli kui ma arvasin.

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

# Neljapäev 12.06
Päeva alguses üritasin endale selgeks teha API ühendused ning lisasin tekstisisu juhendite lehtedele. Sveni koostatud näidete põhjal enam vähem sain struktuuri selgeks, mille järel hakkasin Dockeri kaudu andmebaasi täiendama, et saaksin API ühendused koodi kirja panna. Selleni ma ei jõudnud, kuna siis tuli meile abiks üks ülikooli IT-kutt, kes aitas meil erroreid lahendada. Temalt saime aga tagasisidet, et meie kood ei ole ilus ning kui me samamoodi jätkame on meie rakendus töökõlbmatu. Tema rääkis, et meil oleks olnud targem ikkagi mõnda raamistikku frontendis kasutada, aga nüüd on selleks hilja, sest see on väga aega nõudev tegevus juba ja me enam ei jõua sellega tegeleda. Samuti rääkis ta ka, et me peaksime rohkem üksteisega suhtlema, et suuri erroreid vältida ning kui tekibki error, siis tuleb seda kogu meeskonnale rääkida mitte lootma, et keegi, kes selle koodiosa kirjutas, lahendab selle ära  Ausalt öeldes ma pärast seda ei teinud enam midagi, kuna Sven peab enne saama backendi poole korda, et ma saaks midagi edasi teha - API ühendusi - ja me koodi muuta. 

Tänane õppetund:
- Meeskonnas on kohutavalt oluline koostöö ja omavaheline suhtlus. Ma ise arvasin, et meil on hea koostöö, aga tuleb välja, et tegelikult see nii hea ei ole. 
- Samuti tuleb ka jälgida, et ühel nupul ei ole kogemata kaks eventListeneri või muud sarnast funktsiooni. Ühel me nupul oli pandud HTMLi data-target ja js failis oli ka sellel üks eventListener, mis tekitas suure errori kui rakendust testisime.

# Reede 13.06
Täna ma esialgu üritasin arusaada kuidas meil nüüd parandatud backend töötab ja kuidas andmebaasi ühendused toimivad. Katsusin ka pikalt Testi koostamises panna tööle küsimuse lisamise nupp - see võttis mul kohutavalt kaua aega, kuna teiste arvutites see "Lisa" nupp töötas, aga mul mitte ja ma otsisin seda errorit väga kaua. Lõpuks tuli välja, et minu arvuti nõudis, et siin: <script type="module" src="../script/testCreation.js"></script> oleks kirjas scripti type, muidu skript tööle ei läinud. Kui Lisa nupp sai korda ei saanud ma oma arvutis testida kas "Lisa" ja "Lisa küsimus" töötavad, kuna mul ei olnud enda arvutis mingil põhjusel access lubatud ja seda miks ma välja ei nuputanud. Palusin Triinul enda nuppe testida, aga kuna tal oli ka omi asju vaja teha, võttis testimine oma aja. Päeva lõpus tegin ka veel stiili ühtlustamist natuke.

Täna õppisin, et kui skripti fail on moodul, siis peab kindlasti skriptile viitamisel lisama skripti tüübi.

# Esmaspäev 16.06
Täna oli selline tunne, et ma ei teinud väga midagi, kuna ükski mu ülesanne ei saanud täielikult valmis. Tekkis igasugu probleeme API ühendustega, millest ma tegelikult üldse aru ei saa, kuna koolis pole me seda otseselt õppinud ja mul endal pole olnud aega, et see endale rahulikult selgeks teha. Päeva alguses tegin ka stiililised parandused kõik testis vaates, mis hiljem läks mingite commitide käigus kaotsi - tekitas minus frustatsiooni, sest pidin sama asja uuesti tegema.

Täna õppisin, et backendi ja frontendi ühendamine ei ole tegelikult üldse nii lihtne kui paistab. Samuti sain aru kui mahukas see projekt tegelikult on, et kui vahepeal tekkis juba tunne, et asi on peaaegu valmis tuli välja, et palju on veel ees. 

Homme katsun asja rahulikumalt võtta ja rohkem keskenduda, et saaks paremini aru API ühendustest ja muudest erroritest, mis mul töökäigus tekivad. Ei anna alla kui asjad ei tööta :)

Endale on ka vahel vaja meelde tuletada, et see on alles mu esimese kursuse lõpp ja see on okei kui kõik esimese korraga tööle ei lähe ja ma asjadest aru ei saa. Kogu selle protsess eesmärk ongi õppimise ja kogemuse saamine.

# Teisipäev 17.06
Täna oli parem töötada. Ma sain oma ülesannetega palju paremini hakkama ja sain erroreid parandatud. Parandasin ära Õpilaste juhendi, mis neile kuvatakse enne testi lahendamise alustamist. Seal oli viga testi aegadega - nimelt andmebaasis oli nt, et test on avatud kella 10:35-st, kuid seal lehel oli, et see on avatud kella 13:35-st. Viga tulenes sellest, et studentGuide.js-is lisas testi avamise ajale lokaalse ajavööndi juurde. Selle parandamiseks muutsin veidi testi detailides aja salvestamise formaati. Tegin ka väikseid stiili parandusi. Lisasin ka allTest vaatele tänase kuupäeva kuvamise. Testisin ka veidi testi lahendamise toimumist, aga seal oli back-end erroreid, mida ma ise ei oska parandada.

Täna tekkis pidevalt igasugu erroreid ja kui ma midagi ära lahendasin ja korda sain, siis läks varem töötanud funktsioon katki.

# Kolmapäev 18.06
Täna tegelesin testi koostamisel lisa nupu parandamisega, selle popupil oli ära kadunud stiil ning lisa uus plokk nupp ei töötanud. Ploki lisamise nupu sain tööle enam vähem ning andmed salvestusid andmebaasi, kuid andmebaasist tagasi front-endi ei õnnestunud saada järgmise ploki numbrit - seda ma lõpuks parandatud ei saanud ning ülesanne läks edasi Triinule katsetamiseks, kuna mul võttis see kohutavalt palju aega juba. Hiljem alustasin rakenduse põhjaliku testimisega ning selle dokumentatsiooniga.  

# Neljapäev 19.06
Täna tegelesin terve päeva rakenduse testimisega ja osade vigade parandamisega. Samuti parandasin testi eelvaate lehe, kus plokkide indikaatorite ringid olid vales kohas ning tegin õigesti töötavaks "Lõpeta testi koostamise" nupu. Koos Sveniga parandasime ja testisime uue ploki lisamise funktsiooni. Testimine võttis ootamatult rohkem aega, kuna ma ei ole seda nii väga korrektselt varem teinud. 

Täna veidi õppisin kuidas oma rakendust testida, aga kuna ma testimise kursust ei ole võtnud, siis ma seda päris õigesti ei teinud. Nii lühikese ajaga ma seda ei jõudnud rohkem õppida ning uurida, kuidas seda korrektselt teha ja mida täpselt dokumentatsiooni kirja panna.

Mulle lisandus siis ka uus roll - testija, mille võtsin üle grupist lahkunud kursusekaaslaselt.