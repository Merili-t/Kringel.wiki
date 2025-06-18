## ESMASPÄEV 09.06.2025 -- sissejuhatus

Arenduse osa:
Algne plaan oli õppida selgeks react ja teha siiani valminud js ja html failid sellega vastavalt ümber. See paraku osutus liiga keeruliseks ning seega langetasime otsuse, et see jääb mõneks teiseks projektiks, et mitte liigselt aega kulutada.Hakkasime siis tegelema hoopis front-end ja back-end ühendustele. See osutus arvatust oluliselt keerulisemaks ja võttis pea terve ülejäänud päeva.
Õppisin:
- dockerit kasutama
- looma andmebaasi ühendusi vastavalt kontekstile (mingil määral)
- natuke reacti, kuid mitte piisavalt, et kasutada

Meeskonnas toimetamisest:
Kui algne plaan oli minna siianiselt javaScriptilt üle reactile siis kuna neli viiest meeskonnaliikmest seda varasemalt õppinud polnud langetasime ühiselt otsuse,et see on siiski liiga keeruline ning jääme ikkagi algse plaani juurde. Arutatud sai igasuguseid asju ning koos ehitasime ka andmebaasi ning tegelesime selle ühendusega (lõpuks sai suure vaevaga sisselogimise ühendus enam-vähem loodud, juhhuuu!). 

Rollid:
Merili oli kindlalt edasi meeskonna juhi positsioonis ja nagu arvata jaotusime üsna kiirelt suundade järgi frontendi ja backendi poolteks. Ühed tegelesid siis vastavalt loodud html koodide ühendamise jms-ga ning teised andmebaasiehituse ja ühendamisega.

Kliendisuhtlust:
Merili saatis kliendile ühe kirja selle osas, et jääb siis plaan anda lõpus üle kood ja nad tegelevad domeeni jms-ga ise.

Tööharjumused ja nende muutumine:
Hetkel veel vara harjumusi hinnata, palju öelda ei oska... Lisette jäi harjumuspäraselt hiljaks ja suhtles natuke vähe, tema tegevuste osas on teistel meil veidi segadust. 

----------------------------------------------------------------------------------------------------------------------------

## TEISIPÄEV 10.06.2025 -- Ühenduste üritused

Arenduse osa:
Eesmärk oli võimalikult palju andmebaasiühendusi toimima saada, eelkõige login, createAccount ja paroolivahetus. Paroolivahetuse otsustasime muuta hoopis admin-lehe teemaks, kus siis vastavalt adminkonto saab kõiki kontosid hallata. Selle disain sai samuti valmis tehtud, kuid veel mitte teistega ühendatud.Palju sai ümber tehtud ka failihaldust ning sellele vastavalt erroreid lahendatud. Ettevalmistused said tehtud veel paari andmebaasiühenduse reaalseks töötamiseks, kuigi lõpuni valmis need veel ei saanud. Samuti sai Lisette tehtud frontend osa tehtud ümber, sest kuigi kokku oli lepitud js+html kasutus ning reacti kasutamist vaid kaalutud, siis Lisette oli siiski teinud oma osa kasutades reacti ning tema enda puudumisel tuli meil teistel välja nuputada, kuidas see js+html 
formaati ümber korraldada.

Meeskonnas toimetamisest:
Meeskonnatöö oli tihe ja sujuv, kui välja arvata Lisette puudumine ning temaga suhtluse põhimõtteliselt puudumine. Tööjaotus oli sujuv ja muutus/kujunes sellele vastavalt, kui kaua kellelgi mingi asjaga aega läks vms. Tunda oli puudust backendi osa tööjõust, sest meie lisajõud Sven tundub olevat ainus, kes tegelikult aru saab ja oskab seda teha-korraldada ning tööd on ühe inimese jaoks üsna palju. Ma üritan ise ka vaikselt mingeid asju õppida ja mõnest asjast saan ka juba veidi rohkem aru, aga kaugel sellest, et oskaksin samal tasemel ühendusi ehitada vms nagu Sven.

Rollid:
Merili haldas toimuvat ja seadis eesmärke, teadis alati, kes mida teeb ja kuidas asjad on korraldatud, kõik peale backendi. Backendi "liider" on meil selgelt Sven, sest Lisette, kes algselt pidi rohkem mingeid asju tegema ei ilmunud täna isegi mitte kohale ja isegi kui oleks siis ei mina ega tema ei oska reaalselt tegelikult Sveni aidata ja neid ühendusi korraldada, sest oleme õppinud andmebaase kasutama vaid veidi sügisel ning mitte piisavalt, et sellest praegu piisaks. 
Merili, Age ja Sophia tegelesid frontendi asjadega ning vahepeal üritasid minu abiga ka natuke andmbaasiühendusi korda saada. Sven tegeles põhiliselt andmebaaside ja ühendustega ning mina aitasin nii palju kui oskasin, leidsin vigu ja ehitasin/parandasin js-koodi poolseid ühendusi.

Kliendisuhtlust:
täna ei toimunud

Tööharjumused ja nende muutumine:
Lisette hilinemisest sai kohale mitte tulemine ning tundub, et tema ebausaldusväärsus saab paraku üha tüüpilisemaks. Teiste osas oli muu eilsele sarnane -- suuremate errorite puhul küsimused Svenile, kui ikka ise hakkama ei saa üldse; ülesannetejaotus, jätkuvalt veidi segadust dockeriga ja nii palju git commite, et sealt ei leia enam küll varsti edasi.

----------------------------------------------------------------------------------------------------------------------------

## KOLMAPÄEV 11.06.2025 -- APIde ühendused ja muu

Arenduse osa:
Palju sai parandatud väiksemaid funktsionaalsuse osasid, tehtud API ühendusi jne. Ma sain mitmed väikesed funktsioonierrorid jms korda tehtud, kõige kauem näiteks võttis aega joonistuselemendi kustutamisfunktsiooni korda saamine. See oli vahepeal juba päris frustreeriv, aga lõpuks sai kena ja korralik. Nii palju kui Sven jõudis korda teha andmebaasiühendusi tegin mina ka js poolelt neile vastavaid API ühendusi, mida ma enne tänast ei osanud üldse teha, aga nüüd vist saan juba midagi aru. Mitmed neist veel ei tööta, aga debug-imine jääb homseks teha. Veel sain korrastada ja parandada vigu testCreation.js failis, mis on üks korralik megafail ja kuigi veidi segane ja pikk siis täitsa töötav. Lihtsustada veel jõuab ka hiljem.

Meeskonnas toimetamisest:
Täna oli koostöö ja tööjaotus väga sujuv ning Merili suutis täna oma uue tööhalduskatsetusega kogu töö väga sujuvaks muuta. Iga kord kui kellelgi sai ülesanne tehtud sai Merili käest uurida, mis järgmisena vajab tegemist ning nii sai kõik vajalik tehtud ning ei olnud liigset segadust nagu ma veidi varasematel päevadel olen tundnud.

Rollid:
Merili oli kindlalt ja ikka meeskonna juhi positsioonis ning muutub selles rollis aina paremaks, täna suutis eriti hästi ülesannete-jaotust hallata jne. Muus osas jäi jaotus võrdlemisi samaks -- Sven ehitas backendi, mina olin pool-backend (API) ja pool-frontend ning meie digimeedia-trio olid frontendi poolel.

Kliendisuhtlust:
Merili saatis kliendile veel ühe kirja ekraanilindistusega, et näidata kliendile meie praegust seisu ja uurida tagasisidet, küsida paar täpsustavat küsimust.

Tööharjumused ja nende muutumine:
Lisette lahkus grupist, aga teistel meil läheb töörütm järjest sujuvamaks. Sven teeb eelkõige omaette tööd, sest ega meist teistest talle väga kasu ei ole paraku. Ülejäänud jagasime rolle vastavalt sellele, kuidas ja kui kaua kellelgi millegagi läks ja siis sujuvalt sai Merili käest ülesandeid juurde uurida vms. Lõunal käisime ca 13-paiku, Sven käis hiljem. 

----------------------------------------------------------------------------------------------------------------------------
## NELJAPÄEV 12.06.2025 -- Kõik on pahasti

Arenduse osa:
Hommikut alustasime erroriga, millega saime Jaagupi juures abi küsimas käia ning siis natukese aja pärast sai juba järgmise murega Jaagupi jutule mindud. Siis jõudis lõpuks sõidueksamilt kohale Sven, ning sain temaga hakata järjekordset errorit lahendama, mis meil ei õnnestunud. Küsisime abi veel kahelt õppejõult, enne kui toodi kohale keegi IT osakonnast, kes lõpuks leidis meil mitte lihtsalt vea vaid lühidalt öeldes ütles, et kõik on valesti. Ülejäänud päeva tegevus oli siiani tehtud API fetchide eemaldamine ja Sven teeb uuesti ühenduste süsteemi korda/ümber ja kõik on väga segane ja overwhelming. Just siis kui tundus, et hakkan asjast aru saama tuleb välja, et tuhkagi ei saa ma aru ning lõpuks oli minu jaoks kõik nii overwhelming, et käisin vahepeal vetsus nutmas. 

Meeskonnas toimetamisest:
Kui oli varem tekkinud tunne, et meil on meeskonnatöö ladus ja sujuv siis tuleb välja, vähemalt IT-mehe sõnul, et ei ole ja vaat et lausa puudub. Seega ma ei tea enam, minuarust oli nagu okei aga ju siis mitte? igatahes proovime nüüd rohkem veel suhelda ja arutada ja vahepeal tegime ka koosoleku kus asju veel eraldi läbi arutasime jne. Ehk läheb paremaks..

Rollid:
Ma ei tea.. Sven on tubli, me ülejäänud oleme nagu pea ees basseini sügavasse otsa visatud ja loodetavasti õpime enne ujuma kui jaks proovida otsa saab. Merili on jätkuvalt väga tubli ja haldab mingil määral kõike, kuigi osa on vist natuke rohkem Svenile üle antud, sest tema saab vähemalt aru, mis toimub.

Kliendisuhtlust:
Klient vastas meilitsi, sai kokku lepitud kohtumine teisipäevaks ning vastus, et anname koodi praktika lõpus üle Tanel Toovale.

Tööharjumused ja nende muutumine:
Motivatsioon langes täna kõigil järsult ja natuke abitu tunne on, hakkab tekkima väsimus ja kurnatus, sest nii palju on teha ja teadmisi-oskusi selle kõige tarvis ei tundu olevat piisavalt.

----------------------------------------------------------------------------------------------------------------------------
## REEDE 13.06.2025 -- Kõik ei ole tegelikult nii pahasti

Arenduse osa:
Sven tegi eile meile uued juhendid ja muutis natuke fetchi süsteemi, tegi veel mingeid asju, ning kuigi ta ise täna tulla ei saanud siis meie ülesanne oli siis saada võimalikult palju andmebaasiühendusi korda ja tööle. Ja ausaltöeldes ei olnudki see kõige hullem asi ja mingihetk ma hakkasin mingitest asjadest VIST isegi arusaama. Iga kord kui jälle mõni ühendus tööle läks oli sama suur elevus kui siis, kui eile õhtul kodus sinise taeva pusletükkidele õiged kohad leidsin. Kõiki ühendusi veel korda ei saanud ja paljude puhul pole veel backend osa isegi korras, aga ma õppisin ära ka selle, kuidas aru saada, millel on milline route jne ning seega sain isegi Svenile nimekirja teha, et milliseid backend otsi veel teha on vaja.

Meeskonnas toimetamisest:
Tunda on väsimust, aga samal ajal oleme me ka kokkuhoidvad ja koos virisemine ainult ühendab.

Rollid:
Merilil tuli täna jälle ülesannete jagamine ja haldamine hästi välja ja ma arvan, et kasu oli ka sellest, et me leppisime kokku eelmisel päeval, mis plaan tänaseks on ja see tegi olukorra hallatavamaks. Sven oli veel eile õhtul-öösel ka väga tubli olnud backendi poolel ja ega me ilma selleta nii ilusti hakkama poleks ka täna saanud. 

Kliendisuhtlust:
Klient vastas meilitsi, sai kinnitatud teisipäevase kohtumise kellaaeg.

Tööharjumused ja nende muutumine:
Peale eilset shokki ja seda hirmu, mis tänase ees oli peab tõdema, et tegelikult vist ei olnud nii hull olukord kui eilsest kõlama jäi ning äkki me saame isegi hakkama. Olgu see õige või mitte, aga mulle praegune tööjaotuse süsteem sobib, kus saab Merili käest küsida mida teha on vaja ja ei pea ise suutma kõike korraga mõelda ja jälgida. Ma olen enda korda saadud ühenduste üle tegelikult ka väga väga uhke, kuigi osa minust kardab uhke olla või loota vms, sest viimane kord, kui mul tekkis tunne, et ma saan asjast aru ja midagi vist oskan siis läks kõik hoopis aiataha. Loodetavasti seekord mitte. 

----------------------------------------------------------------------------------------------------------------------------
## ESMASPÄEV 16.06.2025 -- Frustreerivad errorid

Ma veetsin täna suht terve päeva proovides fixida erroreid, mis ei tahtnud üldse laheneda ja suurem osa neist lõpuks jäidki homsesse lõpetada. Seega on nüüd vaja nendega homme jätkata. Osadega oli probleem backendis, aga mõnedega võib vabalt olla, et ma olen sama koodijuppi liiga palju järjest jõllitanud, et sealt enam mingeid vigu üles leida. Homme värskema peaga äkki leian paremini üles seega täna las nad siis naudivad oma esialgset võitu. 
Tunda on iga päevaga rohkem väsimust, vaikselt tekib arusaam, et teha on rohkem, kui on antud aega. Aga ega amps on ka suur ja kui päris kõike tehtud ei jõua siis ei ole vast ka väga hullu sellest.
Ma olen jätkuvalt see, kellele antakse kõik errorid, millest teised üle ei saa, et ma saaks siis ka enne proovida kui on vaja Svenilt või kelleltki abi küsida. Päris mitmetega saan ma hakkama ka, aga mõni on ikka täitsa üle jõu. 
Väsimus on suur ja kui päev otsa frustreerivate erroritega tegeleda, mis ei taha laheneda, siis motivatsioon ei taha kuidagi püsida, aga eks ma siis kinnitan endale, et üle poole on tehtud ja tegelikult ma olen tubli ja see on okei, kui mõned asjad üle jõu on, ikkagi esimene aasta alles seljataga. 

----------------------------------------------------------------------------------------------------------------------------

## TEISIPÄEV 17.06.2025 -- midagi hakkab looma?

Täna oli suuresti veel lahendamata erroritega kaklemise päev, mis oli frustreeriv, masendav, aga iga lahendatud jamaga läks järjest kergemaks. Ma olen aru saanud, et kui Sven on backend ja teised frontend, siis mina olen mingil määral hetkel nagu seal vahepeal ehk siis kui on viga, millest teised lahti ei saa, siis antakse see kõigepealt mulle ja mina siis teen selgeks, mis probleemiga tegu on ning vastavalt kas parandan ära või pöördun siis Sveni poole kui ise ikka kuidagi hakkama ei saa. Iga kord, kui saan hakkama on aga nii hea tunne. 
See frustreeriv megafail, millega olime 3-4 päeva suurt tööd ja vaeva näinud sai nüüd minu ja Sveni koostöös ka lõpuks andmebaasiga ühendusse ja korda. See on minu jaoks väga suur asi!
Ka kliendiga oli täna kohtumine, aga kuna mul oli parima sõbra lõpetamine just sel ajal siis mina sinna kohale ei jõudnud, kuulsin pärast teistelt. Üldjoontes neile visuaalselt meeldis ja sai veel mingeid asju arutatud, prioritiseeritud jne.
Kuna lõpp hakkab vaikselt paistma ja ainult mõned päevad on veel jäänud pingutada siis see aitab motivatsiooni hoida ja n-ö lõpuspurti teha, kuigi tunnen, et täna olen ikkagi juba üsna kurnatud ja ka tavalisest rohkem väikeste asjade poolt ärritatav. Aga elan veel ja pean vastu! Ikkagi juba lõpusirgel ja to-do list muutub vaikselt, aga visalt iga päevaga hoomatavamaks.
----------------------------------------------------------------------------------------------------------------------------

## KOLMAPÄEV 18.06.2025 -- edusammud

Täna sai põhiliselt juba tegeleda olemasolevate asjade parandamise või isegi parendamisega, ehk vaikselt hakkab looma. Esmalt ma muidugi veetsin mitu tundi, et saada tööle vastuste esitamise andmebaasiühendus, mis lõpuks ka enam-vähem korda sai, peale nii frontend kui backend vigade lahendamist. Mõned failid venivad meil nii pikaks, et raske on midagi üles leida ja parandada ja peavalu on lihtne tulema, eriti kui mulle antigi parandada see vastuste esitamise fail, mille olid teised segamini koostanud ja minul siis nüüd oli vaja asjad üles leida ja korraldada. Paaril hetkel küsisin Svenilt nõu ja oli ka asju, mis temal oli vaja backendis parandada, aga tööle ta sai! 
Üks asju, mille olen nüüd vist selgeks saanud, on session storage'i kasutamine, mida ma varasemalt ei osanud, aga nüüd kasutan igapäevaselt ja see on tegelikult väga mugav viis lehtede ühendust hoida ja korraldada. 
Fetchid on mul ka lihtsamates failides loogiliseks saanud, aga kui ongi hästi pikad failid, kuhu lähevad väga komplikeeritud fetchid siis natuke on veel ikka raskusi. Siiani olen ma aga lõpuks hakkama saanud, isegi kui võtab aega. Täna sai ka mitmes kohas mitu fetchi parandatud või lisatud jne.
Päeva viimase osa veetsin jälle selles jubedas megafailis, kus siis kaklesin küsimuste ja plokkide järjekorranumbrite süsteemiga. Sellega on mul veel vaja homme jätkata, sest kuigi osad asjad sain tööle, siis teised veel natuke katki. Või noh, katki otseselt mitte, erroreid ei tule, nad lihtsalt töötavad valesti. Aga see on parem, kui et üldse ei töötaks ja ma enam-vähem tean, mis mul seal parandada on vaja, lihtsalt täna enam ei jõudnud seda lõpuni teha.
Väsimus on peal küll, peab tõdema, aga iga päevaga aitab lähenev lõpp üha rohkem end motiveerida ja utsitada. "Ainult natuke veel" on üks väga tõhus meetod, peab tõdema. Ja meeskonnatöö rutiin on ka paika loksunud, mis aitab töövoolule kaasa. Kui alguses tundus, et jubedalt venib see praktika, siis nüüd on tunne, et "ah? mida? juba saab läbi??".

----------------------------------------------------------------------------------------------------------------------------