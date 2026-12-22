# Vesti health report

Run: 2026-12-22T21:16:54.438Z  |  items: 234  |  front-page clusters: 10 (10 multi-outlet)

## Recommendations (priority order)
1. **HIGH** [Nova.rs] No working feed. Tried: https://nova.rs/feed/ (HTTP_502). Find the current RSS URL (page source: link rel=alternate) and put it first in lib/sources.js.
2. **MED** [Politika] 45% of stories are uncategorized ("Ostalo"). Common words in them: dolara(2), orbitalno(1), lansirno(1), vozilo(1), spejseksa(1), vraceno(1), istoriji(1), skulpture(1). Add section names / keyword stems in lib/classify.js.
3. **LOW** [N1] Possible ads NOT flagged: "Analiza mađarskog portala: Zašto jeftinija srpska struja sve teže nalazi put do Mađarske?"
4. **LOW** [B92] Possible ads NOT flagged: "Sindikat GSP traži kraj besplatnog prevoza u Beogradu: Neplaćanje ugrožava opstanak preduzeća"

## Outlet table
| Outlet | OK | Items | Newest | Images | Ostalo | Ads |
|---|---|---|---|---|---|---|
| N1 | yes | 44 | 0.2h | 100% | 11% | 1 |
| Nova.rs | **NO** | 0 | - | 0% | 0% | 0 |
| B92 | yes | 80 | 0.0h | 95% | 3% | 0 |
| Blic | yes | 70 | 0.0h | 100% | 0% | 0 |
| Politika | yes | 20 | 0.3h | 100% | 45% | 0 |
| RTS | yes | 20 | 0.2h | 100% | 5% | 0 |

## Front page right now
1. [multi, 4 outlets, score 47.8] VJT Novi Sad: Pritvor određen za još 5 osoba pored Vučevića; Zbog neodređivanja pritvora slede žalbe
   - also (rts): Sud odredio pritvor bivšem premijeru Milošu Vučeviću
   - also (blic): Tužilaštvo sprema žalbu zbog pritvora Milošu Vučeviću: Tvrde da nije određen po svim predloženim osnovima
   - also (n1): Slučaj Vučević: VJT će se žaliti jer pritvor osumnjičenima nije određen po svim razlozima
   - also (b92): Sud odredio Vučeviću pritvor od 30 dana
   - also (blic): "Okolnosti ukazuju da može da ometa postupak uticanjem na svedoke!" Oglasio se Viši sud u Novom Sadu, evo zašto je Vučeviću određen pritvor
   - also (n1): Viši sud odredio pritvor Milošu Vučeviću
   - also (blic): Milošu Vučeviću određen pritvor do 30 dana
2. [multi, 4 outlets, score 45.7] Čupić sa šefom ODIHR-a: Legat novih vlasti biće da omoguće da svi budući izbori budu pravedniji
   - also (b92): Čupić sa šefom Misije ODIHR: "Cilj je da svi budući izbori u Srbiji budu pravedniji"
   - also (n1): Čupić: Legat novih vlasti biće da omogući da svi budući izbori budu pravedniji
   - also (blic): Čupić sa šefom Misije ODIHR: Cilj je da budući izbori u Srbiji budu pravedniji
3. [multi, 3 outlets, score 38.9] Dačić: "Svi koji bojkotuju izbore su slabići"
   - also (rts): Ivica Dačić – predstavljanje kandidata za predsedničke izbore
   - also (n1): Dačić: Svi koji bojkotuju izbore su slabići, a policija postupa po nalogu tužilaštva
4. [multi, 2 outlets, score 28.4] Vlada preporučuje poslodavcima da 24. decembar i 6. januar budu neradni dani
   - also (b92): Slobodan dan 24. decembra i 6. januara: Vlada Srbije uputila preporuku poslodavcima
5. [multi, 2 outlets, score 27.3] Vitezi: Putnički saobraćaj na mađarskom delu železničke pruge Budimpešta-Beograd kreće 9. januara
   - also (politika): Putnički saobraćaj na mađarskom delu pruge Beograd–Budimpešta od 9. januara
6. [multi, 2 outlets, score 26.2] Njujork tajms: "Dronovi napali fabriku u Bariču po nalogu Rusije"
   - also (blic): Njujork tajms: Naoružani dronovi po nalogu Moskve navodno gađali fabriku u Bariču
7. [multi, 2 outlets, score 25.8] Svetska meteorološka organizacija upozorila: Vrhunac u januaru – tako nešto nije zabeleženo od 1950. godine
   - also (blic): Meteorolozi izdali alarmantno upozorenje! Ugroženi hrana, voda i zdravlje ljudi, a najgore tek dolazi: El Ninjo u januaru dostiže vrhunac, očekuje se pakao tokom 2027. godine
8. [multi, 2 outlets, score 23.8] Hiljade korisnika prijavile probleme u radu platforme Iks
   - also (blic): Korisnici masovno prijavljuju probleme sa mrežom X! Evo na šta se najviše žale
9. [multi, 2 outlets, score 23.8] Vojni tehničari u Batajnici na obuci za održavanje aviona „lasta“
   - also (b92): Na vojnom aerodromu u Batajnici u toku obuka oficira i podoficira za održavanje aviona
10. [multi, 2 outlets, score 23.7] Zelenski smatra da Kina može da zaustavi rat
   - also (politika): Zelenski: Kina ima uticaj i kapacitet da zaustavi rat u Ukrajini

## Details
### N1
Categories: {"hronika":4,"politika":19,"svet":8,"region":2,"zivot":4,"ostalo":5,"ekonomija":2}
Flagged:
- (self) N1 Studio live: Mandatar <https://n1info.rs/najave-emisija/n1-studio-live-mandatar/>
Uncategorized sample:
- N1 i danas u Bariču: Počela prijava štete, popravke na gotovo svakoj kući - već u toku <https://n1info.rs/vesti/baric-ostecenja-stanovnici-22-decembar-2026-godine/> tags=["Vesti","oštećenja","stanovnici","eksplozija u bariču","barič","prva iskra"]
- UNS traži da nadležni pronađu i kazne odgovorne za pretnje redakciji nedeljnika Radar <https://n1info.rs/vesti/uns-trazi-da-nadlezni-pronadju-i-kazne-odgovorne-za-pretnje-redakciji-nedeljnika-radar/> tags=["Vesti","udruženje novinara srbije","pretnje","radar","uns"]
- Dnevnik u 19 (21.12.2026) <https://n1info.rs/video/dnevnik/dnevnik-u-19-21122026/> tags=["Dnevnik","dnevnik","video","vesti","dnevnik u 19"]
- Dan uživo: Kuda vode tragovi iz Bariča? (21.12.2026) <https://n1info.rs/video/dan-uzivo/dan-uzivo-kuda-vode-tragovi-iz-barica-21122026/> tags=["Dan uživo","emisija","video","dan uživo"]
- "Najznačajnija lekcija - iz empatije i humanosti": Humanitarni novogodišnji bazar OŠ "Branko Radičević" za Barič <https://n1info.rs/vesti/najznacajnija-lekcija-iz-empatije-i-humanosti-humanitarni-novogodisnji-bazar-os-branko-radicevic-za-baric/> tags=["Vesti","pomoć","barič","novogodišnji bazar","humanitarni bazar"]

### Nova.rs
Categories: {}

### B92
Categories: {"sport":12,"zivot":16,"zabava":3,"ekonomija":10,"politika":8,"svet":11,"hronika":4,"zdravlje":4,"drustvo":5,"ostalo":2,"kultura":3,"tehnologija":2}
Uncategorized sample:
- Preskačete istezanje nakon treninga? Evo zašto je to najveća greška koju pravite <https://superzena.b92.net/lepa-i-zdrava/fitnes-i-dijeta/295840/zasto-ne-smete-da-preskacete-istezanje-nakon-treninga/vest> tags=[]
- Žene nakon 40. imaju nešto što se ne kupuje – i zbog toga su privlačnije nego ikada pre <https://superzena.b92.net/lepa-i-zdrava/zdrav-duh/295794/zasto-su-zene-nakon-40-godine-lepse-nego-ikada-pre/vest> tags=[]

### Blic
Categories: {"zabava":25,"region":1,"svet":7,"politika":13,"drustvo":3,"ekonomija":3,"zivot":8,"hronika":8,"zdravlje":1,"kultura":1}

### Politika
Categories: {"ostalo":9,"ekonomija":1,"drustvo":1,"svet":5,"tehnologija":1,"hronika":2,"politika":1}
Uncategorized sample:
- Celo orbitalno lansirno vozilo „Spejseksa” vraćeno nakon leta, prvi put u istoriji <https://www.politika.rs/scc/clanak/813777/celo-orbitalno-lansirno-vozilo-spejseksa-vraceno-nakon-leta-prvi-put-u-istoriji> tags=[]
- Skulpture inspirisane prirodom i životinjskim svetom <https://www.politika.rs/scc/clanak/813767/skulpture-inspirisane-prirodom-i-zivotinjskim-svetom> tags=[]
- Mickoski: Prijateljstvo Srba i Makedonaca trajnije je od svakog mandata <https://www.politika.rs/scc/clanak/813741/mickoski-prijateljstvo-srba-i-makedonaca-trajnije-je-od-svakog-mandata> tags=[]
- Žig „Čuvarkuća” zadržalo 97 domaćih proizvoda <https://www.politika.rs/scc/clanak/813754/zig-cuvarkuca-zadrzalo-97-domacih-proizvoda> tags=[]
- Hiljade korisnika prijavile probleme u radu platforme Iks <https://www.politika.rs/scc/clanak/813751/hiljade-korisnika-prijavile-probleme-u-radu-platforme-iks> tags=[]
- Cena nafte Brent premašila 93 dolara zbog eskalacije tenzija na Bliskom istoku <https://www.politika.rs/scc/clanak/813748/cena-nafte-brent-premasila-93-dolara-zbog-eskalacije-tenzija-na-bliskom-istoku> tags=[]

### RTS
Categories: {"svet":2,"drustvo":3,"politika":6,"region":2,"hronika":5,"zivot":1,"ostalo":1}
Uncategorized sample:
- Zatvaranje fabrike "Eurotay" u Kraljevu <https://www.rts.rs/vesti/srbija-danas/6112360/zatvaranje-fabrike-eurotay-u-kraljevu.html> tags=["Srbija danas"]
