# Kokkuvõttev postitus

Tunnen, et olen väga palju õppinud selle suvepraktika projekti käigus ja ka palju lähedasemaks saanud oma tiimikaaslastega. Alguses oli kõik üsna segane ja ülekoormav. Kaks nädalat tagasi polnud mul aimugi veel, mis meid ees ootab ja kuidas sellega hakkama saame.

Minu jaoks oli kõige olulisem sündmus, kui saime 12.juunil ühe IT spetsialisti käest väga ausat ja kriitilist, ent vajalikku tagasisidet. Tol hetkel tundus, et oleme omadega täiesti tupikus - justkui olekski projektiga lõpp ja me valmis seda ei jõua. Meil oli päris palju valesti tehtud, ning ei olekski ise kohe seda märganud. Ometi suutsime võtta hetke, et olukord läbi mõelda ja otsustada, kuidas me siit edasi liigume. Hoolimata sellest tagasilöögist ja ka ühe tiimiliikme lahkumisest, jõudsime projektiga päris kaugele, isegi kui see päris valmis ei saanud. 

Ma õppisin kui oluline on teiste inimestega suhelda ja koostööd teha. Väga oluline on jooksvalt suhelda ja teavitada teisi, mida hetkel teed või millises failis oled, mis veel pooleli jne. Nii saab vältida igasuguseid konflikte, näiteks giti commit konflikte ja tagada, et kõik mõistaksid ühiselt ettenähtud plaani ja lõpptulemust (väga oluline arusaamatuste ja lisatöö vältimiseks). 

Teiseks õppisin paremini ajaplaneerimisoskust, kuidas paremini struktureerida töö ülesandeid, et jõuaks õigeks ajaks valmis. Tiimitöö nõudis seda tihti, et teised ei jääks ootama. 

Viimasena õppisin, et ükskõik kui rumal mõni küsimus võib tunduda - tasub seda alati küsida. See peaks olema tegelikult iseenesestmõistetav, aga kuidagi pole  ma veel ise alati julgenud seda teha. Praktika jooksul sain aru, et alati ei pea kõike üksi välja nuputama :)

# 09.06
Esimene päev oli natuke segadust tekitav ja raske. Klassis oli jutusumina keskel aeg-ajalt raske keskenduda, aga see on ilmselt harjumise asi. Esimene osa päevast kulus asjade ülesseadistamisele, näiteks laadisime alla Dockeri ja tegime sellega tutvust. Me polnud seda varem kasutanud, mis tekitas natuke segadust, aga pärast saime enamvähem ühendatud. Tegelesin teise osa päevast frontend failide ümbertõstmisega ja koodi parandamisega. Leidsin matemaatilise kalkulaatori osas ühe mooduli, mille abil saaks muuta arvutamise loogikat koodis turvalisemaks ning loodetavasti saan homme selle ümber tehtud.

# 10.06
Tänane päev oli natuke rahulikum juba ja tööjaotus hakkas rohkem paika loksuma, aga siiski tuli ootamatuid üllatusi. Tiimiliige Lisette otsustas lihtsalt mitte kohale tulla jättes meid suurema koormusega tegelema, mille tõttu kannatab backendi osa (vaene Sven). Mina jätkan endiselt frontendi kallal ning täna keskendusin peamiselt matemaatika- ja füüsika kalkulaatori arendamisele.
Sain suure osa arvutusloogikast viidud üle Compute Engine moodulile ja kalkulaatori töö läks sujuvamaks. Samas ilmnes probleeme keerulisemate ja pikemate tehetega, kus veel tekib erroreid. Raskusi valmistas ka API ühendamine, kuna mul puudub veel piisav kogemus API-de kasutamisega. Lehe funktsionaalsus ei jõudnud tänaseks nii kaugele, nagu lootsime. Samuti osutus andmebaasiga seotud töö oodatust ajamahukamaks, näiteks tuleb läbi mõelda kõik võimalikud väljad ning tegeleda ka täpitähtede salvestamisega, kui kasutaja soovib neid näiteks tiimi nimes kasutada. Ja täna saime tööle mikrolaineahju!! (eile ei saanud)

# 11.06
Tänane päev läks päris kiiresti. Avastasin, et minu kohalikus arvutis ei ole failid uuendatud, seega ei saanud ma Dockerit kasutades testida. Tuli korda teha Gitiga ühendus ja tõmmata Dockeri konteiner uuesti – aga vähemalt sain Dockerist ja Gitist parema arusaamise. Tegin ühe popupi "LISA" nupu vajutamisel testi koostamise jaoks ning seejärel hakkasin ümber tõstma matemaatika kalkulaatorit, et seda iframe'i kaudu testi koostamise lehel kuvada ja ühendada. Kuna kalkulaator pidi olema lisatav dropdown-variandina nagu teised vastusetüübid juba olid , tuli see eraldi failina jätta, sest muidu oleks see liiga mahukas fail. Õnnestus kalkulaator üle tõsta ja isegi lehel kuvada, kuid see põhjustas probleemid teiste vastusetüüpide töötamises.  Tööjaotus sujus täna hästi ja ei tekkinud enam nii suurt stressi tunnet.

# 12.06
Tänane päev ei olnud just kõige parem. Sattusime suurema väljakutse ette ning meie tänane töö seiskus. Saime tagasisidet ühe IT inimese käest, mis pani palju mõtlema. Ilma tema märkusteta ei oleks ma ise arusaanud, et meie senine lähenemine pole just kõige parem (ning kui oleksime samat teed edasi jätkanud, oleks meie kood muutunud mitte kasutuskõlblikuks). Samuti saime aru, et meie tiim pole omavahel ikka korralikult suhelnud. Oleme küll hästi läbisaanud, aga täna oli vist esimene kord kui me päriselt arusaama hakkasime üksteisest (üksteise koodist ka).

Sain kalkulaatori lõpuks integreeritud ja tööle veebilehele, mis on hea, aga ilmselt tõstame kõike veel ümber. Natuke proovisin andmebaasi testandmeid sisestada, kuid kaugele ei jõudnud ja nii kui nii vaja asju veel ümber tõsta. Loodan, et suudame kõigi vajalike muudatustega õigeks ajaks valmis saada. Ei oska midagi rohkemat öelda täna kui, et sai korralikult järele mõelda ja üldine tiimi meeleolu langenud. 

Ühe positiivse aspektina on Sven osutunud tõeliseks elupäästjaks ning olen tema käest lühikese ajaga tohutult palju õppinud. 

# 13.06
Tänane päev oli parem kui eilne, saime API ühendustega tegeleda rohkem ning päev läks päris kiiresti. Mina veel ei saanud valmis API ühendust testi lahendamisele, kuid päris palju muid saime tehtud. Tundsin, et polnud täna väga kasulik, ega teinud piisavalt oma osa, sest jäin errorite taha kinni. (UPDATE: nädalavahetusel sain selle korda ja esimese Demo Testi kuvamine töötas)

# 16.06
Plaanis oli tegeleda fetchide integreerimisega ja saada valmis testi koostamise funktsionaalsus, kuid paljut ei jõudnud lõpule viia. Tunne nagu kõik oleks poolik ja ei saagi tehtud midagi. Ütleksin, et kogu tiim on suht kurnatud, eriti oleme mahajäänud oma backendi osaga. Tegelesin täna testi lahendamise osa korda tegemisega nii palju kui oli võimalik ilma backend osata (kõiki vastustevariantide kuvamist veel pole olemas). Tõstsin ümber keemia klaviatuuri samuti iframei peale üle ja panin juhendi lehele koos kalkulaatoriga üles. Avastasin, et joonistega pole kõige parem iframei kasutada, sest need võivad katki minna. Üldiselt esines täna palju erroreid ja testandmete tekitamisele kulus ka natukene aega. Meil on veel ees mahukas töö ja endiselt tunnen, et teen liiga vähe päevas ära. 

# 17.06 
Täna tegelesime endiselt ühendustega, vahetasime omavahel natuke koodijuppe, et üks inimene ei jääks kinni ühe koodi taha. Algul oli vaja natuke rohkem süveneda teise inimese koodi, aga see töötab meil päris hästi ja oleme saanud erroreid niimoodi lahendatud. Tegelesin peamiselt testi vastuste kuvamisega, millel testi kuvamise ja testile vastanud tiimide listi kuvamise sain tööle kuid ühe tiimi vastuse kuvamist veel ei saanud. Tundsin, et saan natuke rohkem nendest ühendustest aru, eriti kui suutsin tuvastada, et üks route oli meil puudu. Siiski olen ajahädas nagu me kogu tiimiga ka tunneme end.

# 18.06
Täna läks päris kiireks, aga paljusid asju saime ikkagi tehtud. Suurem saavutus endal tunnen, et oli testi koostamisel küsimuse salvestamisel õige vastusetüübi salvestamisega andmebaasi. Samuti sain parandatud testi lahendamisel, et kuvaks ainult aktiivse testi küsimusi ja blokke. Üldiselt oleme leppinud sellega, et ei jõuagi kõigega valmis ja see on okei.  Üldiselt ikka täna neid asju õnnestus rohkem kui varasematel päevadel, mis oli päris värskendav. 

# 19.06
Hakkasime täna otsi kokku tõmbama, panime plaani paika, mida me veel täna kindlalt valmis teeme ja seda, mida ei jõua panime "blacklisti" kirja, et see kliendile edastada (klient soovis seda edasiseks arenduseks). Üritasin täna võimalikult palju asju tööle saada ja näiteks sain korda testi lahendamisel kalkulaatorite kuvamise lõpuks ja veel on plaanis saada valmis ka üks/mitu õige(t) küsimuste kuvamise samuti. Samuti sai korda preview ja ühe testi plokkide/küsimuste filtreerimine. Nurjumisesks pean seda, et kõiki vastusevariante testi lahendamisel kuvama panna ei jõua (keemia ahelad, joonistamine).
