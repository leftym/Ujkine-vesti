# Feed check

Run: 2026-12-09T01:43:35.111Z

| Outlet | OK | Items | Feed used | With image | Ads flagged |
|---|---|---|---|---|---|
| N1 | yes | 45 | https://n1info.rs/feed/ | 45 | 2 |
| Nova.rs | yes | 50 | https://nova.rs/feed/ | 50 | 0 |
| B92 | yes | 80 | https://www.b92.net/feed/ + https://www.b92.net/info/rss/vesti.xml + https://www.b92.net (homepage, +84) | 77 | 1 |
| Blic | yes | 70 | https://www.blic.rs/rss/danasnje-vesti | 70 | 1 |
| Politika | yes | 20 | https://www.politika.rs/rss | 20 | 0 |
| RTS | yes | 20 | https://www.rts.rs/vesti/rss.html | 20 | 0 |

## N1
Categories: {"zivot":3,"svet":13,"ekonomija":3,"region":3,"drustvo":5,"hronika":6,"ostalo":5,"politika":6,"kultura":1}
- [zivot] Majkrosoft upozorava na hitnu potrebu uvođenja regulative za veštačku inteligenciju
- [svet] Japanski sud naložio jednom gradu da prihvati homoseksualni brak sklopljen u Francuskoj
- [ekonomija] Akcije "Stelantisa" na berzi u Milanu pale za više od šest odsto
- [svet] Tramp: Zelenski će dobiti poziv za samit G20 sledeće nedelje na Floridi, ukoliko okonča rat u Ukrajini
- [region] Suđenje kokainskom kartelu: Teška borba Albanije protiv mafije
- [drustvo] Đokić: Studenti moraju da nađu neki modifikovani model odlučivanja radi operativnosti
  - flagged (self): Gledajte Dnevnik u 19h https://n1info.rs/najave-emisija/gledajte-uzivo-dnevnik-u-19-ponedeljak-19-maj/
  - flagged (self): Novi dan: Evropa - zabrinjavajući rast krajnje desnice https://n1info.rs/najave-emisija/novi-dan-evropa-zabrinjavajuci-rast-krajnje-desnice/

Uncategorized sample (for tuning):
- Vazduh u Nišu ponovo izuzetno zagađen, koncentracija štetnih čestica 36 puta povećana | https://n1info.rs/vesti/grad-nis-zagadjen-vazduh-koncentracija-stetnih-cestica-36-puta-veca/ | tags: ["Vesti","pm","čestice","zagađenje vazduha","grad niš","vazduh"]
- Jasna Vojnić ponovo izabrana za predsednicu HNV-a: Nastavljamo započete projekte | https://n1info.rs/vesti/jasna-vojnic-ponovo-izabrana-za-predsednicu-hnv-a-nastavljamo-zapocete-projekte/ | tags: ["Vesti","hnv","jasna vojnić"]
- Global fokus: Još jedna ratna zima | https://n1info.rs/video/global-fokus/global-fokus-jos-jedna-ratna-zima/ | tags: ["Global fokus","emisija","global fokus","video"]
- Dnevnik u 19 (7.12.2026) | https://n1info.rs/video/dnevnik/dnevnik-u-19-7122026/ | tags: ["Dnevnik","video","dnevnik u 19","dnevnik","vesti"]
- Gledajte Dnevnik u 19h | https://n1info.rs/najave-emisija/gledajte-uzivo-dnevnik-u-19-ponedeljak-19-maj/ | tags: ["Najave emisija","dnevnik","najave emisija","dnevnik u 19"]

## Nova.rs
Categories: {"politika":11,"sport":12,"svet":2,"zivot":2,"zabava":9,"drustvo":6,"hronika":6,"ekonomija":1,"ostalo":1}
- [politika] Jugoslav Gašić izabran za mandatara za sastav nove Vlade
- [sport] Novi problemi za Barselonu pred Partizan: Prekinuli seriju poraza, ali važan igrač pod znakom pitanja
- [svet] Tramp: Zelenski će dobiti poziv za samit G20 sledeće nedelje na Floridi, ukoliko okonča rat u Ukrajini
- [sport] Đoković obara rekord Rodžera Federera, sada je sve potvrđeno
- [zivot] U Srbiji danas pretežno oblačno i hladno sa poledicom
- [zabava] "Zaista mi je stalo do njega, bilo nam je predivno zajedno": Pamela Anderson o vezi sa Lijamom Nisonom

Uncategorized sample (for tuning):
- Dnevnik - Cela emisija - 7.12.2026. | https://nova.rs/emisije/dnevnik-cela-emisija-7122026/ | tags: ["Emisije","dnevnik cela emisija"]

## B92
Categories: {"ostalo":4,"drustvo":3,"sport":16,"svet":11,"politika":9,"zivot":18,"zabava":2,"ekonomija":6,"hronika":4,"zdravlje":2,"kultura":3,"region":1,"tehnologija":1}
- [ostalo] Na današnji dan, 9. decembar
- [drustvo] RHMZ se hitno oglasio: "Upozorenje!"; Srbija pred novim zahlađenjem
- [sport] Ništa se ne prepušta slučaju – golmani Reala se spremaju za najjače oružje Arsenala VIDEO
- [svet] Rat – 1.748. dan: Moskva preti nuklearnim oružjem, Zelenski najavljuje nove udare FOTO/VIDEO
- [sport] Juventus našao pojačanje u Realu
- [sport] Nadal: "Đoković neće osvojiti 25. grend slem – privilegovan je"
  - flagged (sponsored): Milioniti let u 2026: SMATSA u korak sa porastom vazdušnog saobraćaja https://www.b92.net/biz/promo/promo/291781/milioniti-let-u-2026-smatsa-u-korak-sa-porastom-vazdusnog-saobracaja/vest

Uncategorized sample (for tuning):
- Na današnji dan, 9. decembar | https://www.b92.net/info/razno/291821/na-danasnji-dan-9-decembar/vest | tags: ["Najnovije"]
- Havarije na vodovodnoj mreži u Čačku: Vode ima ali je pritisak jako slab; Ekipe na terenu | https://www.b92.net/lokal/cacak/servisne-informacije/291858/havarije-na-vodovodnoj-mrezi-u-cacku-oslabljen-pritisak-vode-u-vecem-delu-grada/vest | tags: []
- Ovih šest boja obeležiće godinu pred nama, a dizajneri ih obožavaju | https://superzena.b92.net/dom-i-porodica/uredjenje-doma/291788/sest-boja-obelezice-2027-u-uredjenju-doma/vest | tags: []
- Zaboravite na rigorozne dijete: 5-4-3-2-1 metoda menja pravila fitnes rutine | https://superzena.b92.net/lepa-i-zdrava/fitnes-i-dijeta/291360/fitnes-metoda-5-4-3-2-1-kako-se-izvodi/vest | tags: []

## Blic
Categories: {"politika":13,"svet":14,"region":1,"ekonomija":6,"ostalo":1,"zabava":16,"hronika":6,"zivot":5,"kultura":1,"zdravlje":2,"tehnologija":3,"drustvo":2}
- [politika] Jugoslav Gašić je novi premijer? Izabran za mandatara nove Vlade Srbije
- [politika] Ko je Jugoslav Gašić: Biografija mandatara za sastav nove Vlade Srbije
- [svet] Hezbolah pozvao na štrajk i proteste širom Libana
- [region] U Banjaluci vazduh "opasan", indeks kvaliteta dostigao 337
- [svet] Kušner razgovarao sa Ušakovom o razmeni ruskih i ukrajinskih zarobljenika
- [ekonomija] Čak četiri milijarde barela nafte pod zemljom! Azijska zemlja objavila veliko otkriće
  - flagged (promo): Uzeo kovertu sa dečijim vaučerima vrednim 20.000 dinara usred tržnog centra u Beogradu! Kamere zabeležile sve, vlasnici stajali samo nekoliko metara pored (Video) https://www.blic.rs/vesti/beograd/uzeo-kovertu-sa-decijim-vaucerima-vrednim-20000-dinara-usred-trznog-centra-u-beogradu/grd9h9l

Uncategorized sample (for tuning):
- Naslovna strana za 9.12. | https://www.blic.rs/print/naslovna-strana-za-912/vm0jl39 | tags: []

## Politika
Categories: {"ostalo":8,"svet":3,"sport":4,"politika":4,"drustvo":1}
- [ostalo] Ujutru mraz i poledica, ponegde slab sneg
- [svet] Tramp: Napad na Fort Hud 2009. godine proglašen terorističkim
- [sport] Luka Jović strelac iz penala za AEK u remiju sa Galatasarajom
- [ostalo] Evropska demokratija pod pendrekom
- [svet] Kosinjak Kamiš: Treća smo vojna sila unutar NATO-a
- [sport] Slavija potopila Bajern

Uncategorized sample (for tuning):
- Ujutru mraz i poledica, ponegde slab sneg | https://www.politika.rs/scc/clanak/810080/ujutru-mraz-i-poledica-ponegde-slab-sneg | tags: []
- Evropska demokratija pod pendrekom | https://www.politika.rs/scc/clanak/810077/evropska-demokratija-pod-pendrekom | tags: []
- U Tirani Molotovljevi kokteli i suzavac | https://www.politika.rs/scc/clanak/810067/u-tirani-molotovljevi-kokteli-i-suzavac | tags: []
- Dnjepar i Černigov u mraku | https://www.politika.rs/scc/clanak/810066/dnjepar-i-cernigov-u-mraku | tags: []
- Đokić: Plenumi nisu dorasli upravljanju državom | https://www.politika.rs/scc/clanak/810062/dokic-plenumi-nisu-dorasli-upravljanju-drzavom | tags: []
- Avganistan uzvratio vazdušnim udarima po Pakistanu | https://www.politika.rs/scc/clanak/810061/avganistan-uzvratio-vazdusnim-udarima-po-pakistanu | tags: []
- Antropik zabranio upotebu svog četbota za hakovanje šifri | https://www.politika.rs/scc/clanak/810057/antropik-zabranio-upotebu-svog-cetbota-za-hakovanje-sifri | tags: []
- Direktor komunikacija napušta Belu kuću | https://www.politika.rs/scc/clanak/810046/direktor-komunikacija-napusta-belu-kucu | tags: []

## RTS
Categories: {"politika":6,"hronika":6,"svet":1,"drustvo":4,"ekonomija":1,"zivot":1,"ostalo":1}
- [politika] Đokić: Sistem odlučivanja kroz plenume mogao bi da bude izmenjen radi veće operativnosti
- [politika] Trka za Andrićev venac – jedan favorit, četiri izborne računice
- [politika] Održana konstitutivna sednica Hrvatskog nacionalnog vijeća, Jasna Vojnić ponovo predsednica
- [hronika] Slučaj pronalaska eksploziva kod Kanjiže – dokle se stiglo sa istragom
- [svet] Izrael na pragu nove političke ere – šta bi odlazak Netanjahua značio za Izrael i odnose sa Srbijom
- [hronika] RIK: Nestorović da dostavi još najmanje 5.123 potpisa, obavestićemo tužilaštvo o prikupljanju podrške u Vlasotincu

Uncategorized sample (for tuning):
- Predata dopuna potpisa podrške za kandidaturu Zorane Mihajlović | https://www.rts.rs/vesti/predsednicki-izbori-2026/6102007/predata-dopuna-potpisa-podrske-za-kandidaturu-zorane-mihajlovic.html | tags: ["Predsednički izbori 2026"]
