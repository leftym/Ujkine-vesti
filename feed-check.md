# Feed check

Run: 2026-12-11T19:54:35.892Z

| Outlet | OK | Items | Feed used | With image | Ads flagged |
|---|---|---|---|---|---|
| N1 | yes | 46 | https://n1info.rs/feed/ | 46 | 1 |
| Nova.rs | yes | 50 | https://nova.rs/feed/ | 50 | 1 |
| B92 | yes | 80 | https://www.b92.net/feed/ + https://www.b92.net/info/rss/vesti.xml + https://www.b92.net (homepage, +78) | 77 | 0 |
| Blic | yes | 70 | https://www.blic.rs/rss/danasnje-vesti | 70 | 0 |
| Politika | yes | 20 | https://www.politika.rs/rss | 20 | 0 |
| RTS | yes | 20 | https://www.rts.rs/vesti/rss.html | 20 | 0 |

## N1
Categories: {"zivot":3,"ostalo":9,"politika":13,"region":6,"zdravlje":1,"ekonomija":6,"hronika":6,"svet":2}
- [zivot] Lejdi Gaga u svetu mračne fantastike - otkrivena njena nova uloga
- [ostalo] EXPO između probijenih rokova i neizvesne budućnosti: Ima li vremena za odluku nove vlasti?
- [politika] Saičić u Novom Sadu: Predsedničku funkciju vraćamo u okvire ustava, krećemo da gradimo bolju Srbiju
- [region] Član Kongresa SAD traži da se proveri da li je ukidanje sankcija Dodiku bilo po propisima
- [zdravlje] Pedijatar Milićević o pneumokoku: Važno je pratiti simptome, čekanje rezultata brisa kod težih infekcija može biti rizično
- [politika] Vučić: Naša prva pobeda biće da što manje ljudi izađe na predsedničke izbore, Dačić i Karić sateliti Studentske liste
  - flagged (self): Gledajte Dnevnik u 19h https://n1info.rs/najave-emisija/gledajte-uzivo-dnevnik-u-19-ponedeljak-19-maj/

Uncategorized sample (for tuning):
- EXPO između probijenih rokova i neizvesne budućnosti: Ima li vremena za odluku nove vlasti? | https://n1info.rs/vesti/expo-rokovi-dmitri-kerkentzes-ima-li-vremena-za-odluku-nove-vlasti/ | tags: ["Vesti","dimitri kerkentzes","expo 2027","radovi","međunarodni biro za izložbe","gradilište"]
- Dnevnik u 19 (10.12.2026) | https://n1info.rs/video/dnevnik/dnevnik-u-19-10122026/ | tags: ["Dnevnik","dnevnik u 19","video","dnevnik","vesti"]
- AMSS: Kiša i odroni na putevima, noćas i sneg | https://n1info.rs/vesti/amss-kisa-i-odroni-na-putevima-nocas-i-sneg/ | tags: ["Vesti","amss","stanje na putevima","kiša","sneg","odroni"]
- Održana komemoracija novinaru portala Žig info Milanu Jovanoviću u prostorijama NUNS | https://n1info.rs/vesti/odrzana-komemoracija-novinaru-portala-zig-info-milanu-jovanovicu-u-prostorijama-nuns/ | tags: ["Vesti","nuns","milan jovanović","komemoracija","žig info","novinar"]
- Gledajte Dnevnik u 19h | https://n1info.rs/najave-emisija/gledajte-uzivo-dnevnik-u-19-ponedeljak-19-maj/ | tags: ["Najave emisija","dnevnik","najave emisija","dnevnik u 19"]
- Dan uživo (10.12.2026) | https://n1info.rs/video/dan-uzivo/dan-uzivo-10122026/ | tags: ["Dan uživo","video","emisija","dan uživo"]
- Ponovo radi eUprava - sve usluge koje ne zahtevaju plaćanje takse biće dostupne u toku dana | https://n1info.rs/vesti/ponovo-radi-euprava-sve-usluge-koje-ne-zahtevaju-placanje-takse-bice-dostupne-u-toku-dana/ | tags: ["Vesti","kancelarija za informacione tehnologije","portal","hakovanje","euprava"]
- Deset organizacija civilnog društva iz država bivše SFRJ traže da arhiv Haškog tribunala ostane u Hagu | https://n1info.rs/vesti/deset-organizacija-civilnog-drustva-iz-drzava-bivse-sfrj-traze-da-arhiv-haskog-tribunala-ostane-u-hagu/ | tags: ["Vesti","haški tribunal","organizacije civilnog društva","eu","bivša jugoslavija","arhiv"]

## Nova.rs
Categories: {"sport":15,"ostalo":2,"zabava":9,"politika":6,"hronika":5,"drustvo":2,"kultura":4,"ekonomija":4,"svet":3}
- [sport] Da li Partizan može da sruši Barselonu posle 16 godina u Beogradu?
- [ostalo] Dnevnik - Cela emisija - 10.12.2026.
- [zabava / AD:sponsored] "Kad sam pročitao tu knjigu, odlučio sam da neću imati decu. Hvala ti, mama, na tome": Sin Vedrane Rudan na promociji njene knjige u Beogradu progovorio o njihovom odnosu
- [politika] Vučić tvrdi da će prva pobeda naprednjaka biti ako što manje ljudi izađe na predsedničke izbore
- [zabava] Frontmen grupe S.A.R.S. otkriva kako je nastao "Buđav lebac": "Najveći hit smo snimili na plastičnom kompjuterskom mikrofonu"
- [hronika] "Očekujemo da će se naći kod nas, ne znamo kojom brzinom će ići postupak": Tužilac Radosavljević o hapšenju Vladimira Mandića za kojim je bila raspisana poternica
  - flagged (sponsored): "Kad sam pročitao tu knjigu, odlučio sam da neću imati decu. Hvala ti, mama, na tome": Sin Vedrane Rudan na promociji njene knjige u Beogradu progovorio o njihovom odnosu https://nova.rs/zabava/showbiz/kad-sam-procitao-tu-knjigu-odlucio-sam-da-necu-imati-decu-hvala-ti-mama-na-tome-sin-vedrane-rudan-na-promociji-njene-knjige-u-beogradu-progovorio-o-njihovom-odnosu/

Uncategorized sample (for tuning):
- Dnevnik - Cela emisija - 10.12.2026. | https://nova.rs/emisije/dnevnik-cela-emisija-10122026/ | tags: ["Emisije","dnevnik cela emisija"]
- Među nama - Cela emisija - 10.12.2026. | https://nova.rs/emisije/medju-nama-cela-emisija-10122026/ | tags: ["Emisije","među nama cela emisija"]

## B92
Categories: {"sport":11,"svet":15,"zivot":21,"zdravlje":3,"hronika":3,"kultura":6,"ekonomija":7,"tehnologija":2,"zabava":4,"politika":4,"region":1,"drustvo":3}
- [sport] Bogi uporedio Jokića i Šenguna: "Lepo je imati nekoga ko ti je kulturološki blizak"
- [svet] Putin je zapretio; "Trampu je rečeno..."
- [zivot] Preminula supruga Džordža R. R. Martina
- [zdravlje] Bolnica u Madridu obavila transplantaciju pluća kod najmlađeg primaoca organa
- [sport] Partizan dobro počeo!
- [svet] Ajzenkot posle sastanka sa Netanjahuom; "Što se Irana tiče..."

## Blic
Categories: {"zabava":18,"ekonomija":10,"hronika":4,"svet":8,"zdravlje":3,"zivot":6,"politika":8,"drustvo":9,"kultura":4}
- [zabava] JEDAN POSEBAN UKRAS SLAMA SRCA! Milica Mitrović pokazala novogodišnju jelku, a zbog ovog prizora mnogi su ostali bez reči (Video)
- [ekonomija] Kerkentzes i Jerinić o pripremama za Ekspo 2027 i narednim koracima: "Nadamo se da ćemo u naredne dve nedelje imati više informacija o predaji ključeva"
- [hronika] "Trebalo je da slaviš, ali danas nebo slavi!" Potresne reči posvećene stradalom Andriji Filiću slamaju srca: "Samo nekoliko dana delilo te je od rođendana, sve je stalo surovo i nepravedno"
- [svet] Benjamin Netanjahu: Ključni trenuci u političkoj karijeri izraelskog lidera
- [zdravlje] Čopor pasa izujedao dete (10) u Železniku! Hitno prevezeno u bolnicu
- [zivot] Tinejdžer (17) ponosno doneo prvu platu kući, a otac mu odmah ispostavio račun: Zbog onoga što je tražio od sina izbio haos u kući

## Politika
Categories: {"ostalo":7,"svet":8,"politika":2,"drustvo":1,"sport":1,"region":1}
- [ostalo] Javni dug Srbije na kraju oktobra 42,1 milijardu evra
- [svet] Netanjahu obećao podršku Ajzenkotu za napad na Iran
- [ostalo] Saičić u Subotici najavio i promenu lokalne vlasti
- [ostalo] Kerkentzes: Paviljoni za Ekspo verovatno neće biti spremni za primopredaju 23. decembra
- [ostalo] Kompromitovani podaci 500.000 putnika Rajanera
- [ostalo] Milenijum tim: Projekat nije doveden u pitanje

Uncategorized sample (for tuning):
- Javni dug Srbije na kraju oktobra 42,1 milijardu evra | https://www.politika.rs/scc/clanak/810833/javni-dug-srbije-na-kraju-oktobra-42-1-milijardu-evra | tags: []
- Saičić u Subotici najavio i promenu lokalne vlasti | https://www.politika.rs/scc/clanak/810805/saicic-u-subotici-najavio-i-promenu-lokalne-vlasti | tags: []
- Kerkentzes: Paviljoni za Ekspo verovatno neće biti spremni za primopredaju 23. decembra | https://www.politika.rs/scc/clanak/810816/kerkentzes-paviljoni-za-ekspo-verovatno-nece-biti-spremni-za-primopredaju-23-decembra | tags: []
- Kompromitovani podaci 500.000 putnika Rajanera | https://www.politika.rs/scc/clanak/810832/kompromitovani-podaci-500-000-putnika-rajanera | tags: []
- Milenijum tim: Projekat nije doveden u pitanje | https://www.politika.rs/scc/clanak/810831/milenijum-tim-projekat-nije-doveden-u-pitanje | tags: []
- Pentagon objavio 81 novi zapis o NLO, među njima i neobičan izveštaj o „oblaku dima” | https://www.politika.rs/scc/clanak/810825/pentagon-objavio-81-novi-zapis-o-nlo-medu-njima-i-neobican-izvestaj-o-oblaku-dima | tags: []
- Šef „Majkrosofta” strahuje od udara veštačke inteligencije na kritičnu infrastrukturu | https://www.politika.rs/scc/clanak/810822/sef-majkrosofta-strahuje-od-udara-vestacke-inteligencije-na-kriticnu-infrastrukturu | tags: []

## RTS
Categories: {"politika":8,"drustvo":4,"ekonomija":4,"zivot":1,"region":1,"hronika":2}
- [politika] Rašković Ivić: Očekujem pobedu Saičića u prvom krugu; Vuletić: Karić bi mogao da osvoji više glasova od Dačića
- [politika] Cena predsedničkih izbora – koliko novca dobijaju kandidati, ko ga vraća, a ko kontroliše potrošnju
- [drustvo] Komemoracija Milanu Jovanoviću – novinaru koji nije umeo ni želeo da ćuti
- [drustvo] Načelnica pulmologije u Tiršovoj: Deca iz Jagodine stabilno, čekaju se rezultati analiza
- [politika] Kampanja za predsedničke izbore 11. decembar
- [politika] Radojević za RTS: Prekidanje turnira zabrinjavajuće jer je usmereno protiv dece
