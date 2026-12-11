# Vesti health report

Run: 2026-12-11T07:58:28.024Z  |  items: 266  |  front-page clusters: 10 (10 multi-outlet)

## Recommendations (priority order)
1. **HIGH** [Politika] No working feed. Tried: https://www.politika.rs/rss (HTTP_403) | https://www.politika.rs/rss/ (HTTP_403) | https://www.politika.rs (HTTP_403). Find the current RSS URL (page source: link rel=alternate) and put it first in lib/sources.js.
2. **MED** [B92] Feed links point to another website: 4 links to other websites dropped. The outlet may have moved domains (lib/sources.js).
3. **LOW** [B92] Possible ads NOT flagged: "Promocije i druženje sa piscima u Noći knjige"
4. **LOW** [Politika] Icon address returns HTTP 403 (text/html); the app shows a colored dot instead. Find the current icon (page source: link rel=icon / apple-touch-icon) and update icon in lib/sources.js.

## Outlet table
| Outlet | OK | Items | Newest | Images | Ostalo | Ads |
|---|---|---|---|---|---|---|
| N1 | yes | 46 | 0.1h | 100% | 13% | 1 |
| Nova.rs | yes | 50 | 0.1h | 100% | 0% | 0 |
| B92 | yes | 80 | 0.0h | 95% | 3% | 0 |
| Blic | yes | 70 | 0.0h | 100% | 3% | 0 |
| Politika | **NO** | 0 | - | 0% | 0% | 0 |
| RTS | yes | 20 | 0.0h | 100% | 0% | 0 |

## Front page right now
1. [multi, 5 outlets, score 55.8] Hitna pomoć: Pešak lakše povređen u saobraćajnoj nezgodi u Surčinu
   - also (rts): Lokalizovan požar u Nišu, jedna osoba lakše povređena
   - also (nova): Pešak lakše povređen u saobraćajnoj nezgodi u Surčinu
   - also (n1): Muškarac povređen u požaru u Nišu
   - also (blic): Oboren pešak u Surčinu, muškarac (75) povređen u saobraćajnoj nezgodi
   - also (nova): Jedna osoba povređena u velikom požaru u Nišu: Uzrok najverovatnije nemar tokom grejanje u stanu žrtve
   - also (b92): Hitna pomoć: Stariji muškarac povređen kao pešak u saobraćajnoj nezgodi u Surčinu
   - also (blic): Požar u zgradi stare Žandarmerije u Nišu! Povređena jedna osoba: Hitno prevezen u Urgentni centar
2. [multi, 5 outlets, score 52.5] Ajzenkot izabran za novog premijera Izraela, kraj vladavine Benjamina Netanjahua
   - also (n1): Izrael dobio novog premijera, Ajzenkot položio zakletvu u Knesetu, Netanjahu i bivša vlada napustili salu
   - also (nova): Nova era u istoriji Izraela: Novajlija u politici Gadi Ajzenkot preuzima vladu, Netanjahu odlazi u opoziciju
   - also (b92): Netanjahu pao sa vlasti: Tel Aviv na nogama, Izraelci slave uz baklje i pesmu VIDEO
   - also (blic): Gadi Ajzenkot: Ko je novi premijer Izraela koji je okončao vlast Netanjahua
   - also (blic): 'Novo poglavlje u istoriji Izraela': Gadi Ajzenkot novi premijer, Netanjahu odlazi u opoziciju
3. [multi, 4 outlets, score 49] Ponovo bačena bomba u dvorište službenika Uprave za izvršenje krivičnih sankcija u Podgorici
   - also (b92): Drama u Podgorici: Bačena bomba ispred kuće službenika UIKS-a
   - also (blic): Eksplozija u Podgorici: Bačena bomba na kuću službenika Uprave za izvršenje krivičnih sankcija, pričinjena veća materijalna šteta
   - also (nova): Snažna eksplozija u Podgorici: Bačena bomba ispred kuće službenika Uprave za izvršenje krivičnih sankcija
4. [multi, 3 outlets, score 38.9] Birodi traži od DRI da izvrši reviziju poslovanja Telekoma Srbija
   - also (n1): BIRODI traži od DRI da izvrši reviziju poslovanja Telekoma Srbija
   - also (nova): BIRODI traži od DRI da izvrši reviziju poslovanja Telekoma Srbija
5. [multi, 3 outlets, score 36.8] Porodica preminule devojčice iz Jagodine hitno hospitalizovana; Evo na šta lekari sumnjaju
   - also (n1): Porodica preminule devojčice iz Jagodine hospitalizovana, sumnja na pneumokokni encefalitis
   - also (blic): Sumnja se da porodica preminule devojčice iz Jagodine ima pneumokokni encefalitis! Svi hitno hospitalizovani, naložene epidemiološke mere
   - also (blic): Cela porodica preminule devojčice iz Jagodine završila u bolnici! Otac u septičnom stanju, dvoje dece (1 i 5) hitno se transportuju za Beograd
6. [multi, 3 outlets, score 33.8] Preminuo poznati pevač, autor čuvenog hita "American Pie"
   - also (n1): Preminuo Don Meklin, autor vanvremenskog hita "American Pie"
   - also (nova): Preminuo Don Meklin, tvorac hita "American Pie": Do samog kraja nije želeo da se povuče sa scene
7. [multi, 3 outlets, score 32.2] "Vreme je da se krene dalje": Ursula fon der Lajen se neće kandidovati za treći mandat na čelu EK
   - also (nova): "Vreme je da se krene dalje": Ursula fon der Lajen se neće kandidovati za treći mandat na čelu EK
   - also (blic): Ursula fon der Lajen potvrdila odlazak sa čela Evropske komisije: "Vreme je da krenem dalje"
8. [multi, 2 outlets, score 28.9] Vojska sravnila sa zemljom kamp narko-kartela; "Napad je bio razarajući"; Najmanje 20 mrtvih VIDEO
   - also (blic): (Video) "Napad je bio razoran!": Kolumbijska vojska sravnila sa zemljom KAMP NARKO-KARTELA, NAJMANJE 20 UBIJENIH: Oglasio se predsednik
9. [multi, 2 outlets, score 27.8] Zatvorili su se; Rusija napada
   - also (blic): (VIDEO) RASTE BROJ MRTVIH, SKORO 70 POVREĐENIH, LJUDE TRAŽE POD RUŠEVINAMA! Jedan od najsmrtonosnijih napada na Rusiju od početka rata: "Sve će im poremetiti!"
10. [multi, 2 outlets, score 26.3] AMSS: Opasnost od poledice na jugozapadu Srbije, sneg u brdskim predelima
   - also (nova): Kiša, poledica na jugozapadu Srbije i sneg u brdskim predelima

## Details
### N1
Categories: {"region":3,"ostalo":6,"svet":13,"drustvo":4,"politika":5,"hronika":2,"zivot":8,"ekonomija":3,"sport":1,"kultura":1}
Flagged:
- (self) Gledajte UŽIVO Novi dan: Odgovor na opsadu pravde <https://n1info.rs/najave-emisija/novi-dan-odgovor-na-opsadu-pravde/>
Uncategorized sample:
- BIRODI traži od DRI da izvrši reviziju poslovanja Telekoma Srbija <https://n1info.rs/vesti/birodi-trazi-od-dri-da-izvrsi-reviziju-poslovanja-telekoma-srbija/> tags=["Vesti","birodi","revizija","dri","državna revizorska institucija","telekom srbija"]
- AMSS: Opasnost od poledice na jugozapadu Srbije, sneg u brdskim predelima <https://n1info.rs/vesti/amss-opasnost-od-poledice-na-jugozapadu-srbije-sneg-u-brdskim-predelima/> tags=["Vesti","sneg","vožnja","amss","kiša","auto-moto savez"]
- Jerinić o neprijavljenom oružju Pašalića: Agencija za sprečavanje korupcije ga je sve vreme štitila <https://n1info.rs/vesti/jerinic-o-neprijavljenom-oruzju-pasalica-agencija-za-sprecavanje-korupcije-ga-je-sve-vreme-stitila/> tags=["Vesti","zaštitnik građana","zoran pašalić","oružje","agencija za sprečavanje korupcije","jelena jerinić"]
- Putevi Srbije upozorili vozače na maglu <https://n1info.rs/vesti/putevi-srbije-upozorili-vozace-na-maglu/> tags=["Vesti","smanjena vidljivost","putevi srbije","magla","upozorenje","stanje na putevima"]
- Dnevnik u 19 (9.12.2026) <https://n1info.rs/video/dnevnik/dnevnik-u-19-9122026/> tags=["Dnevnik","dnevnik u 19","dnevnik","video","vesti"]
- SBPOK ušao u VJT u Beogradu: Stefanoviću i Markoviću uručeni pozivi na saslušanje u JTOK <https://n1info.rs/vesti/najnovija-vest-sbpok-usao-u-vjt/> tags=["Vesti","jtok","nenad stefanović","više javno tužilaštvo","saslušanja","mobilni telefoni"]

### Nova.rs
Categories: {"drustvo":5,"zabava":9,"zivot":6,"ekonomija":2,"sport":17,"svet":5,"hronika":3,"politika":3}

### B92
Categories: {"ostalo":2,"kultura":6,"region":2,"sport":13,"svet":9,"ekonomija":11,"zivot":15,"zdravlje":6,"politika":5,"tehnologija":2,"hronika":4,"drustvo":2,"zabava":3}
Uncategorized sample:
- Dizajnerka koja uređuje enterijere bogataša: "Ovih 10 stvari ne drže u svojim domovima" <https://superzena.b92.net/dom-i-porodica/uredjenje-doma/292070/ovih-10-stvari-bogatasi-nikad-ne-drze-u-svom-domu/vest> tags=["Najnovije"]
- Savršeno uglađena kosa više nije u trendu: Najpoželjnija frizura 90-ih se vratila FOTO <https://superzena.b92.net/lepa-i-zdrava/lepota-zene/292164/najpozeljnija-frizura-devedesetih-se-i-danas-nosi/vest> tags=[]

### Blic
Categories: {"zabava":17,"svet":17,"zivot":6,"hronika":5,"ostalo":2,"zdravlje":2,"ekonomija":7,"drustvo":8,"politika":6}
Uncategorized sample:
- Zašto u nordijskim jezicima nema reči koja znači 'molim' <https://www.blic.rs/bbc/zasto-u-nordijskim-jezicima-nema-reci-koja-znaci-molim/l1nky51> tags=[]
- Naslovna strana za 11.12. <https://www.blic.rs/print/naslovna-strana-za-1112/r4fc1hm> tags=[]

### Politika
Categories: {}

### RTS
Categories: {"drustvo":8,"svet":4,"ekonomija":2,"hronika":2,"zivot":1,"politika":3}
