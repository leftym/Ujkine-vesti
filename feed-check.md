# Feed check

Run: 2026-12-05T12:18:14.494Z

| Outlet | OK | Items | Feed used | With image | Ads flagged |
|---|---|---|---|---|---|
| N1 | yes | 47 | https://n1info.rs/feed/ | 47 | 1 |
| Nova.rs | yes | 50 | https://nova.rs/feed/ | 50 | 1 |
| B92 | yes | 80 | https://www.b92.net/feed/ + https://www.b92.net/info/rss/vesti.xml + https://www.b92.net (homepage, +76) | 76 | 0 |
| Blic | yes | 70 | https://www.blic.rs/rss/danasnje-vesti | 70 | 0 |
| Politika | yes | 20 | https://www.politika.rs/rss | 20 | 0 |
| RTS | yes | 20 | https://www.rts.rs/vesti/rss.html | 20 | 0 |

## N1
Categories: {"politika":10,"svet":11,"ostalo":12,"zivot":4,"drustvo":3,"kultura":1,"hronika":5,"ekonomija":1}
- [politika] Ivica Dačić predaje RIK-u potpise za kandidaturu na predsedničkim izborima
- [svet] Separatisti u Pakistanu napali rudare, ima mrtvih i otetih
- [politika] Krstić za N1: Bot centar u vojnom objektu postoji, ispitaćemo šta su radile BIA i VBA
- [politika] Kritike zbog stanja u gradu: "Beograd okovan ledom zbog totalnog kolapsa i nemara Šapićeve gradske uprave"
- [ostalo] Bjelica: Fiksacija pacijenata samo kada postoji opasnost, bez dovoljno obučenih zaposlenih procedure su prazna priča
- [politika] Đukanović: SNS izbore ne bojkotuje, nego ignoriše - voleo bih da budu potpuno delegitimisani
  - flagged (self): Novi dan: Kontrola službi bezbednosti https://n1info.rs/najave-emisija/novi-dan-kontrola-sluzbi-bezbednosti/

Uncategorized sample (for tuning):
- Bjelica: Fiksacija pacijenata samo kada postoji opasnost, bez dovoljno obučenih zaposlenih procedure su prazna priča | https://n1info.rs/vesti/bjelica-fiksacija-pacijenata-samo-kada-postoji-opasnost/ | tags: ["Vesti","nenad bjelica","vladislav ribnikar","lazar lazarević","ribnikar","posledice"]
- Snimci sa ulica Beograda: Od jutros više od 120 poziva Hitnoj pomoći zbog padova, trotoari prekriveni ledom | https://n1info.rs/vesti/vise-od-120-poziva-hitnoj-pomoci-zbog-padova-trotoari-prekriveni-ledom/ | tags: ["Vesti","poledica","klizanje","loše vreme","povrede","hitna pomoć"]
- Ramić: Ako je promena vlasti uslovila pokretanje postupaka, to nije vladavina prava | https://n1info.rs/vesti/ramic-ako-je-promena-vlasti-uslovila-pokretanje-postupaka-to-nije-vladavina-prava/ | tags: ["Vesti","zagorka dolovac","nenad stefanović","ivana ramić","pravosuđe","odbrana struke"]
- Ekolozi upozoravaju da bi kanalizacija u Leliću mogla da ugrozi reku Gradac, traže proveru dozvola | https://n1info.rs/vesti/ekolozi-upozoravaju-da-bi-kanalizacija-u-lelicu-mogla-da-ugrozi-reku-gradac-traze-proveru-dozvola/ | tags: ["Vesti","kanalizaciona mreža","reka gradac","zaštićeno područje","ekolozi","valjevo"]
- RHMZ upozorio na ledene padavine i poledicu, posebno u Beogradu | https://n1info.rs/vesti/rhmz-upozorio-na-ledene-padavine-i-poledicu-posebno-u-beogradu/ | tags: ["Vesti","sneg","rhmz","poledica","mraz","padavine"]
- Posmrtni ostaci Blagoja Jovovića, atentatora na Pavelića, sutra u Beogradu | https://n1info.rs/vesti/posmrtni-ostaci-blagoja-jovovica-atentatora-na-pavelica-sutra-u-beogradu/ | tags: ["Vesti","ante pavelic","atentat","aleja zaslužnih građana","blagoje jovović"]
- Elektrodistribucije Srbije negira tvrdnje da je više od 400 radnika ostalo bez posla: Radili "na lizing" 10 godina | https://n1info.rs/vesti/elektrodistribucija-cacak-eds-ugovori/ | tags: ["Vesti","zapošljavanje","milena lazić","čačak","ugovori","eds"]
- Novi dan: Kontrola službi bezbednosti | https://n1info.rs/najave-emisija/novi-dan-kontrola-sluzbi-bezbednosti/ | tags: ["Najave emisija","novi dan"]

## Nova.rs
Categories: {"sport":15,"drustvo":4,"zivot":10,"zabava":8,"hronika":7,"politika":2,"ostalo":2,"ekonomija":2}
- [sport] Kontroverzna zvezda Svetskog prvenstva dobila "rampu": "Ne ide on nigde"
- [sport] Parker napustio konferenciju posle 11 sekundi, niko se nije ni pojavio
- [drustvo] "Zima svake godine 'iznenadi' službe. Beograd je okovan ledom zbog totalnog kolapsa i nemara Šapićeve gradske uprave"
- [zivot] Ljudi padaju po ulicama Beograda zbog leda koji je svuda: Snimci pokazuju da niko ne može da hoda, a o ovom videu svi pričaju
- [zabava] Majkl Kejn zaljubio se u suprugu kada ju je video na televiziji, hteo da pređe pola sveta da bi je osvojio: Njihova ljubav trajala je 53 godine
- [zivot] Izdato upzorenje za vozače u Srbiji zbog leda: "Ne krećite na put bez potrebe, a ovo morate obavezno da imate kod sebe"
  - flagged (sponsored): Ljubivoje Ršumović: Najlepše lekcije o ljubavi učimo od dece https://nova.rs/vesti/drustvo/ljubivoje-rsumovic-najlepse-lekcije-o-ljubavi-ucimo-od-dece/

Uncategorized sample (for tuning):
- Mentalno razgibavanje: Tovari me ko stigne | https://nova.rs/emisije/mentalno-razgibavanje-tovari-me-ko-stigne/ | tags: ["Emisije","mentalno razgibavanje cela emisija"]
- Probudi se - Cela emisija - 4.12.2026. | https://nova.rs/emisije/probudi-se-cela-emisija-4122026/ | tags: ["Emisije","probudi se cela emisija"]

## B92
Categories: {"drustvo":5,"zivot":20,"sport":12,"svet":13,"zdravlje":3,"politika":5,"ostalo":1,"ekonomija":10,"kultura":4,"tehnologija":2,"hronika":3,"zabava":2}
- [drustvo] Crveni alarm u Srbiji; Građani upozoreni: Vreme je vrlo opasno
- [zivot] Praznik svetlosti u srcu Berlina: Hanukija ponovo postavljena ispred čuvene kapije FOTO
- [sport] Ronaldo: "Ne želim da mi to postane opsesija"
- [svet] Primirje stupilo na snagu; Stravični ruski gubici: Više od milion i po mrtvih VIDEO
- [sport] Alonso protiv "svojih" – da li će mu Liverpul "presuditi"?
- [zdravlje] Milioni ovo koriste, a naučnici upozoravaju na moguću povezanost sa rakom

Uncategorized sample (for tuning):
- Navike zbog kojih vam kosa izgleda prljavo već dan nakon pranja | https://superzena.b92.net/lepa-i-zdrava/lepota-zene/290852/navike-zbog-kojih-se-kosa-masti-za-jedan-dan/vest | tags: ["Najnovije"]

## Blic
Categories: {"drustvo":8,"svet":8,"zabava":13,"kultura":5,"ekonomija":18,"hronika":5,"zivot":6,"politika":4,"ostalo":3}
- [drustvo] (VIDEO) BEOGRAĐANI MASOVNO GRLE BANDERE I SEMAFORE Prestonica kao najveće besplatno klizalište u Evropi: Jedini problem? Niko nije poneo klizaljke!
- [svet] "Njujork tajms": Hakeri povezani sa Kinom verovatno stoje iza upada u nekoliko agencija SAD
- [zabava] CECU ZAUSTAVILE NA BEOGRADSKOM AERODROMU Krenula na koncert u Bern, a srpske vaterpolistkinje imale su jednu molbu
- [drustvo] "Bezbednost prosvetnih radnika nije privilegija, već osnovno pravo!": Savez učitelja traži hitnu reakciju institucija nakon napada na nastavnika iz OŠ "Danilo Kiš"
- [kultura] Al Paćino propustio kultni film iz 1973. zbog jednog neobičnog straha: "Pitao sam se da li ću se živ vratiti"
- [zabava] KO JE MUŽ LIDIJE OCOKOLJIĆ Predrag i ona imaju četvoro dece, dve decenije su u braku - Cecin zet igrao za fudbalsku reprezentaciju

Uncategorized sample (for tuning):
- Ko je Majk Volc, novi portparol Bele kuće | https://www.blic.rs/bbc/ko-je-majk-volc-novi-portparol-bele-kuce/f07y378 | tags: []
- Montblanc i Zidan lansiraju kolekciju koja spaja luksuz i ličnu priču | https://www.blic.rs/good-life/lookbook/nova-kolekcija-montblanc-x-zidane-spaja-eleganciju-i-funkcionalnost/3cqc4dt | tags: []
- Jedan od najvećih dijamanata na svetu biće isečen i ponuđen na aukciji | https://www.blic.rs/bbc/jedan-od-najvecih-dijamanata-na-svetu-bice-isecen-i-ponudjen-na-aukciji/kgb65st | tags: []

## Politika
Categories: {"ostalo":8,"politika":3,"svet":6,"sport":2,"drustvo":1}
- [ostalo] RHMZ izdao crveni meteoalarm za pet regiona Srbije zbog jake poledice
- [ostalo] Stabilno snabdevanje strujom u Srbiji uprkos rekordnoj potrošnji zbog hladnog talasa
- [ostalo] Linta: Zaštita prava srpskih boraca mora postati trajna obaveza države
- [politika] Kanadski premijer Mark Karni dobitnik međunarodne nagrade „Karlo Veliki” za 2027.
- [svet] Amerikanci oborili sopstveni F-16 u Ormuskom moreuzu
- [svet] Katar: energetska kriza usred rata sa Iranom bez presedana

Uncategorized sample (for tuning):
- RHMZ izdao crveni meteoalarm za pet regiona Srbije zbog jake poledice | https://www.politika.rs/scc/clanak/809068/rhmz-izdao-crveni-meteoalarm-za-pet-regiona-srbije-zbog-jake-poledice | tags: []
- Stabilno snabdevanje strujom u Srbiji uprkos rekordnoj potrošnji zbog hladnog talasa | https://www.politika.rs/scc/clanak/809062/stabilno-snabdevanje-strujom-u-srbiji-uprkos-rekordnoj-potrosnji-zbog-hladnog-talasa | tags: []
- Linta: Zaštita prava srpskih boraca mora postati trajna obaveza države | https://www.politika.rs/scc/clanak/809081/linta-zastita-prava-srpskih-boraca-mora-postati-trajna-obaveza-drzave | tags: []
- U Loznici neprekidno dežurstvo zimske službe zbog poledice | https://www.politika.rs/scc/clanak/809077/u-loznici-neprekidno-dezurstvo-zimske-sluzbe-zbog-poledice | tags: []
- Luiđi Manđone predložio saveznom sudu kaznu od najviše 25 godina zatvora | https://www.politika.rs/scc/clanak/809074/luidi-mandone-predlozio-saveznom-sudu-kaznu-od-najvise-25-godina-zatvora | tags: []
- Maraton na 420 kilometara od Zemlje: astronaut trči 42 kilometra na svemirskoj stanici | https://www.politika.rs/scc/clanak/809071/maraton-na-420-kilometara-od-zemlje-astronaut-trci-42-kilometra-na-svemirskoj-stanici | tags: []
- Borac preminuo posle borbe bez rukavica | https://www.politika.rs/scc/clanak/809069/borac-preminuo-posle-borbe-bez-rukavica | tags: []
- Više blokova na Novom Beogradu i centar Zemuna od jutros bez grejanja | https://www.politika.rs/scc/clanak/809065/vise-blokova-na-novom-beogradu-i-centar-zemuna-od-jutros-bez-grejanja | tags: []

## RTS
Categories: {"ostalo":2,"svet":5,"hronika":2,"politika":2,"drustvo":7,"zivot":1,"ekonomija":1}
- [ostalo] Deo Novog Beograda i Zemuna bez grejanja zbog kvara na toplovodu
- [svet] Zelenski: Masovni ruski udar, ima poginulih; na snazi primirje u zoni nuklearke u Zaporožju
- [svet] Zapalio se kamion u tunelu u Kini, poginulo 26 osoba
- [svet] Dani gneva u Libanu – poslednji trzaj Hezbolaha, ili uvod u još jedan građanski rat
- [hronika] Uhapšen osumnjičeni za napad na učitelja Osnovne škole "Danilo Kiš" u Beogradu
- [politika] Vesna Čitaković Đurišić izabrana za novu gradonačelnicu Užica

Uncategorized sample (for tuning):
- Deo Novog Beograda i Zemuna bez grejanja zbog kvara na toplovodu | https://www.rts.rs/vesti/servisne-informacije/6099796/grejanje-novi-beograd-zemun.html | tags: ["Servisne vesti"]
- Danas ističe rok za podnošenje zahteva za glasanje iz inostranstva | https://www.rts.rs/vesti/predsednicki-izbori-2026/6099710/glasanje-izbori-2026-inostranstvo.html | tags: ["Predsednički izbori 2026"]
