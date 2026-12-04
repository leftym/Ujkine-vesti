# Feed check

Run: 2026-12-04T23:02:14.985Z

| Outlet | OK | Items | Feed used | With image | Ads flagged |
|---|---|---|---|---|---|
| N1 | yes | 47 | https://n1info.rs/feed/ | 47 | 3 |
| Nova.rs | yes | 50 | https://nova.rs/feed/ | 50 | 0 |
| B92 | yes | 80 | https://www.b92.net/feed/ + https://www.b92.net/info/rss/vesti.xml + https://www.b92.net (homepage, +82) | 76 | 0 |
| Blic | yes | 70 | https://www.blic.rs/rss/danasnje-vesti | 70 | 0 |
| Politika | yes | 20 | https://www.politika.rs/rss | 20 | 0 |
| RTS | yes | 20 | https://www.rts.rs/vesti/rss.html | 20 | 0 |

## N1
Categories: {"drustvo":3,"svet":9,"zivot":4,"politika":9,"ostalo":6,"ekonomija":4,"sport":2,"region":3,"zdravlje":2,"kultura":1,"hronika":4}
- [drustvo] Studenti i za vikend obilaze Srbiju, predsednički izbori su na pomolu
- [svet] Penzionisani izraelski generali štite Palestince na Zapadnoj obali: "Kad me unuk bude pitao gde sam bio, hoću da ga gledam u oči"
- [zivot] Tvorac Dosijea X potvrdio da radi na povratku kultne serije Milenijum
- [svet] Švajcarska policija traži pomoć javnosti u identifikaciji mumije alpiniste nađene u glečeru
- [politika] Ko ima šanse da skupi potpise za predsedničku kandidaturu?
- [ostalo] Bačen Molotovljev koktel, izgorele prostorije Radnika iz Surdulice
  - flagged (self): "Pick and roll" sa Mićom Berićem na N1 https://n1info.rs/najave-emisija/pick-and-roll-sa-micom-bericem-na-n1/
  - flagged (self): Crvena linija o građevinskoj bezbednosti javnih objekata u zemljama regiona https://n1info.rs/najave-emisija/crvena-linija-o-gradjevinskoj-bezbednosti-javnih-objekata-u-zemljama-regiona/
  - flagged (self): Gledajte Dnevnik u 19h https://n1info.rs/najave-emisija/gledajte-uzivo-dnevnik-u-19-ponedeljak-19-maj/

Uncategorized sample (for tuning):
- Bačen Molotovljev koktel, izgorele prostorije Radnika iz Surdulice | https://n1info.rs/vesti/bacen-molotovljev-koktel-izgorele-prostorije-radnika-iz-surdulice/ | tags: ["Vesti","molotovljev koktel"]
- Advokat RTS-a: Odluka o imenovanju Srdića za v. d. glavnog urednika obavezujuća za zaposlene | https://n1info.rs/vesti/advokat-rts-a-odluka-o-imenovanju-srdica-za-v-d-glavnog-urednika-obavezujuca-za-zaposlene/ | tags: ["Vesti","borivoje uskoković","milan srdić","rts","radio-televizija srbije"]
- Više od 400 radnika Elektrodistribucije Srbije ostalo bez posla: Radili "na lizing" 10 godina | https://n1info.rs/vesti/elektrodistribucija-cacak-eds-ugovori/ | tags: ["Vesti","zapošljavanje","milena lazić","čačak","ugovori","eds"]
- Crvena linija o građevinskoj bezbednosti javnih objekata u zemljama regiona | https://n1info.rs/najave-emisija/crvena-linija-o-gradjevinskoj-bezbednosti-javnih-objekata-u-zemljama-regiona/ | tags: ["Najave emisija","crvena linija"]
- Dnevnik u 19 (3.12.2026) | https://n1info.rs/video/dnevnik/dnevnik-u-19-3122026/ | tags: ["Dnevnik","dnevnik u 19","vesti","dnevnik","video"]
- Gledajte Dnevnik u 19h | https://n1info.rs/najave-emisija/gledajte-uzivo-dnevnik-u-19-ponedeljak-19-maj/ | tags: ["Najave emisija","dnevnik","najave emisija","dnevnik u 19"]

## Nova.rs
Categories: {"zabava":9,"hronika":4,"sport":15,"drustvo":7,"zivot":2,"politika":5,"ekonomija":1,"svet":4,"ostalo":2,"kultura":1}
- [zabava] Naša pevačica doživela moždani udar: Kolege uputile apel za pomoć
- [hronika] Udruženje "Budi heroj" podnelo krivičnu prijavu protiv pokrajinskog sekretara
- [sport] Prve reči selektorke Srbije posle remija na Evropskom prvenstvu
- [zabava] Kevin Kostner je želeo da zaboravi da je snimio jedan film: Pokušao je da otkupi prava kako bi sprečio da se i dalje prikazuje
- [sport] Izgorele prostorije superligaša: Zapaljene svlačionice, haos na jugu Srbije
- [sport] Doktor Panatinaikosa spasao život košarkašu Bešiktaša: Brzom reakcijom postao heroj

Uncategorized sample (for tuning):
- Dnevnik - Cela emisija - 3.12.2026. | https://nova.rs/emisije/dnevnik-cela-emisija-3122026/ | tags: ["Emisije","dnevnik cela emisija"]
- Među nama - Cela emisija - 3.12.2026. | https://nova.rs/emisije/medju-nama-cela-emisija-3122026/ | tags: ["Emisije","među nama cela emisija"]

## B92
Categories: {"sport":15,"politika":4,"svet":13,"zivot":15,"drustvo":3,"ekonomija":10,"zabava":4,"region":2,"ostalo":1,"zdravlje":4,"hronika":4,"kultura":3,"tehnologija":2}
- [sport] Fets Rasel posle Efesa potpisao za Maksimu Romu
- [politika] Užice dobilo novu gradonačelnicu
- [politika] Dačić predaje kandidaturu
- [sport] Ilirija spremna za Partizan – Okorn traži borbu "posed po posed"
- [svet] Haos, panika u Kijevu; Stravični udari balističkim raketama; Odjekuju eksplozije FOTO/VIDEO
- [svet] Zelenski: "Nastavićemo sa udarima na Rusiju, ali Sarov nije naš"

Uncategorized sample (for tuning):
- Novine: "Minimalna zarada biće veća od 1. januara"; "Četiri imena u trci za mandatara" | https://www.b92.net/info/razno/290768/novine-minimalna-zarada-bice-veca-od-1-januara-cetiri-imena-u-trci-za-mandatara/vest | tags: ["Info"]

## Blic
Categories: {"hronika":4,"zivot":6,"zabava":24,"svet":8,"ekonomija":4,"drustvo":10,"politika":12,"zdravlje":1,"ostalo":1}
- [hronika] "Zatvoren deo auto-puta, policija preusmerava saobraćaj!" Haos zbog opasne pojave u smeru ka Beogradu, došlo do više udesa
- [zivot] Škorpion veličine psa vladao je Zemljom 415 miliona godina pre dinosaurusa?!
- [zabava] Vladu Georgieva grli ćerka na koncertu u Beogradu! Izašla sa tatom na scenu, a emotivan trenutak raznežio sve: "Sve si mi ti"
- [svet] Šta je prethodilo zločinu u zagrebačkoj klinici: Snimak otkrio kako se Kristian Periš ponašao u bolnici pre smrti
- [hronika] Požar na Novom Beogradu: Vatrogasci na licu mesta
- [zabava] Sin Bobana Rajovića smuvao poznatu influenserku! Objavili prvu fotografiju, sve pršti od ljubavi: Andrija atraktivnu plavušu čvrsto grli u noćnom provodu

Uncategorized sample (for tuning):
- Najskuplje božićne jelke na svetu. Dve su bile ukrašene nakitom i dijamantima, cena treće se menjala svakog dana | https://www.blic.rs/good-life/enterijer-i-dizajn/najskuplja-bozicna-jelka-sveta-luksuz-iz-abu-dabija-i-marbelle/k8ernc1 | tags: []

## Politika
Categories: {"svet":4,"ostalo":9,"sport":2,"politika":3,"hronika":2}
- [svet] Tramp pomilovao Bili Holidej 80 ​​godina od presude zbog droge
- [ostalo] Nafta pojeftinila više od dva odsto
- [sport] Odbojkaška šampionka na čelu Užica
- [sport] Srbija ispustila pobedu protiv Slovačke
- [ostalo] Vozači, oprez – posebno opasan crni led
- [svet] Tramp: Ne očekujem Putina na samitu G20

Uncategorized sample (for tuning):
- Nafta pojeftinila više od dva odsto | https://www.politika.rs/scc/clanak/808980/nafta-pojeftinila-vise-od-dva-odsto | tags: []
- Vozači, oprez – posebno opasan crni led | https://www.politika.rs/scc/clanak/808972/vozaci-oprez-posebno-opasan-crni-led | tags: []
- Iznad Havane bacani antivladini leci | https://www.politika.rs/scc/clanak/808964/iznad-havane-bacani-antivladini-leci | tags: []
- Vatrena stihija opustošila FK Radnik | https://www.politika.rs/scc/clanak/808958/vatrena-stihija-opustosila-fk-radnik | tags: []
- Upozorenje na prekomernu potrošnju struje | https://www.politika.rs/scc/clanak/808954/upozorenje-na-prekomernu-potrosnju-struje | tags: []
- Potonuo čamac sa migrantima kod obale Tunisa | https://www.politika.rs/scc/clanak/808953/potonuo-camac-sa-migrantima-kod-obale-tunisa | tags: []
- Voren Bafet sahranjen samo u prisustvu dece i sestre | https://www.politika.rs/scc/clanak/808949/voren-bafet-sahranjen-samo-u-prisustvu-dece-i-sestre | tags: []
- Potrošački indeks raste u Americi pred praznike | https://www.politika.rs/scc/clanak/808946/potrosacki-indeks-raste-u-americi-pred-praznike | tags: []

## RTS
Categories: {"drustvo":5,"hronika":4,"ekonomija":6,"politika":2,"zivot":1,"ostalo":2}
- [drustvo] Širenje rudnika na istoku Srbije – šta čeka meštane Krivelja, a šta brine Zaječarce
- [drustvo] Večeras počinje Hanuka, jevrejski praznik svetlosti
- [hronika] Više udesa zbog poledice na auto-putu Beograd–Zagreb, kilometarske kolone ka Šidu
- [ekonomija] EPS apeluje na štednju – potrošnja struje blizu rekordne
- [drustvo] Milan Srdić preuzeo rukovođenje Informativnim programom RTS-a – šta kaže pravni zastupnik javnog servisa
- [drustvo] Ko je odgovoran za urušavanje javnih servisa - predložene komisije za ispitivanje rada i poslovanja

Uncategorized sample (for tuning):
- Radomir Saičić počeo predsedničku kampanju iz Zrenjanina | https://www.rts.rs/vesti/predsednicki-izbori-2026/6099451/saicic-predsednicka-kampanja-zrenjanin.html | tags: ["Predsednički izbori 2026"]
- Kako se ovih dana živi na Pešterskoj visoravni gde su temperature i niže od minus dvadeset stepeni? | https://www.rts.rs/vesti/srbija-danas/6099349/kako-se-ovih-dana-zivi-na-pesterskoj-visoravni-gde-su-temperature-i-nize-od-minus-dvadeset-stepeni.html | tags: ["Srbija danas"]
