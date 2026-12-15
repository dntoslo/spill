# Forslag: Slik kan «Hvor er hytta?» bli morsommere

Denne fila samler idéer til forbedringer etter en gjennomgang av koden i desember 2026. Forslagene er sortert fra små og raske til større endringer. Hvert forslag sier kort hva det er, hvorfor det gjør spillet morsommere og hvor i koden det hører hjemme, så flere kan plukke en oppgave hver.

Ingenting her er bestemt. Plukk det dere liker, og stryk det dere ikke vil ha.

## Slik spillet er i dag

- Spilleren får navn og bilde av fem tilfeldige hytter og klikker i kartet.
- Poeng: 1 000 innenfor 1 km, deretter synker det jevnt (`POENG_SKALA_KM = 75`).
- Rekorden lagres i nettleseren, og resultatet kan deles i Teams med fargeruter.
- Hyttelista har 121 hytter: 25 betjente, 49 selvbetjente og 47 ubetjente. Omtrent en tredjedel ligger i Oslomarka og langs Oslofjorden, resten på fjellet.

## Det viktigste vi fant

**Markahyttene er for lette, fjellhyttene for vanskelige.** Med dagens poengberegning gir et klikk midt i Oslo rundt 800 poeng for nesten hvilken som helst markahytte, fordi de ligger innenfor 15 til 20 km fra hverandre. På fjellet gir 50 km bom rundt 500 poeng, og det er lett å bomme så mye i Jotunheimen eller på Hardangervidda. Resultatet er at det er tilfeldig hvem som vinner, og at spilleren sjelden får følelsen av å virkelig treffe. Se forslag 5 og 6.

**CLAUDE.md sier at spilleren skal få «hint eller bilde», men spillet viser alltid hyttenavnet.** Mange ansatte kjenner navnene godt, så navnet alene røper mye. Hint-modus (forslag 4) er nok den enkeltendringen som gir mest ny moro.

## Raske forbedringer (en ettermiddag eller mindre)

### 1. Morsomme kommentarer etter hvert gjett

I dag står det bare «812 poeng, 14 km unna». En kort, vennlig kommentar gjør det mer levende, for eksempel:

- under 1 km: «Du kunne sett røyken fra pipa!»
- under 10 km: «En kort skitur unna.»
- under 50 km: «Riktig fjellområde, i hvert fall.»
- over 200 km: «Der har vi ikke hytter. Ennå.»

**Hvor:** en ny funksjon i `spill.js` som velger tekst ut fra `km`, kalt fra `gjett()`. Bruk gjerne DNT-språk, og sjekk tonen med tone of voice-skillen.

### 2. Enter-tasten gjetter og går videre

Spilleren må i dag flytte hånda fra kartet til knappen hver gang. La Enter eller mellomrom trykke «Gjett» og «Neste hytte». Det gir bedre flyt og hjelper dem som bruker tastatur.

**Hvor:** en `keydown`-lytter nederst i `spill.js` under «Oppstart».

### 3. Last neste bilde på forhånd

Bildene kommer fra ut.no og kan bruke litt tid. Hent neste hyttes bilde i bakgrunnen mens spilleren ser på fasiten, så det står klart med en gang.

**Hvor:** i `gjett()`, lag `new Image()` med `hytter[runde + 1].bilde.url`.

### 4. Hint-modus: bildet først, navnet koster

Vis bare bildet når runden starter. Spilleren kan så kjøpe hint, og hvert hint gjør runden verdt litt mindre:

1. Bare bilde: opptil 1 000 poeng
2. Område (for eksempel «Rondane»): opptil 800 poeng
3. Høyde over havet og betjening: opptil 650 poeng
4. Hyttenavnet: opptil 500 poeng

Dataene finnes allerede i `data/hytter.js` (`omrade`, `moh`, `betjening`, `kommune`). Dette passer også til det som står i CLAUDE.md om at spilleren får «hint eller bilde».

**Hvor:** `startRunde()` skjuler `#hyttenavn`, og en ny «Få et hint»-knapp i `index.html`. `poengFor()` får en faktor som multipliseres inn.

## Middels store forbedringer

### 5. Rettferdigere poeng for markahyttene

Gi hver hytte en poengskala ut fra hvor tett hyttene ligger. Et enkelt grep er to skalaer:

- hytter i Oslomarka og ved Oslofjorden: `POENG_SKALA_KM = 8`
- fjellhytter: `POENG_SKALA_KM = 40`

Da må man faktisk vite om Kobberhaughytta ligger i Nordmarka eller Østmarka for å få mange poeng, og fjellbom på 50 km blir ikke belønnet like mye som i dag. Test gjerne med noen kollegaer og juster tallene.

**Hvor:** `poengFor(km)` får hytta som parameter. Hvilke områder som er «marka», kan stå i en liste øverst i `spill.js`, så det er lett å endre.

### 6. Velg spillmodus: Marka, Fjellet eller Alt

La spilleren velge på startskjermen:

- **Marka og fjorden:** bare hytter i Oslomarka, Krokskogen, Romeriksåsene og Oslofjorden. Kartet starter innzoomet over Oslo, og poengskalaen er streng.
- **Fjellet:** Jotunheimen, Hardangervidda, Rondane, Breheimen og de andre fjellområdene.
- **Alt:** slik spillet er i dag.

Dette gjør spillet morsomt både for dem som kjenner marka godt og for dem som har gått mye på fjellet. Rekorden bør lagres per modus.

**Hvor:** knapper i startdialogen i `index.html`, filter i `trekkHytter()`, og `REKORD_NOKKEL` får modusen som endelse.

### 7. Dagens hytter: alle får de samme fem

I dag får alle forskjellige hytter, så det er ikke helt rettferdig å sammenligne poeng i Teams. Med en «dagens utfordring» trekkes de fem hyttene ut fra datoen, så alle kolleger får samme runde samme dag. Det gir mye mer moro i delingen:

```
Hvor er hytta? 15. desember: 3 870 av 5 000 poeng
🟩🟨🟩🟧🟥
```

Behold vanlig tilfeldig spill som eget valg for dem som vil øve.

**Hvor:** `stokk()` bruker i dag `Math.random()`. Lag en liten tallgenerator som tar datoen som frø (for eksempel mulberry32, 10 linjer kode), og bruk den i dagens utfordring. `resultatTekst()` får datoen i første linje. Husk at alle hytter da bør ha tilnærmet lik vanskelighetsgrad, ellers blir noen dager mye lettere enn andre (se forslag 5).

### 8. Rundetid som frivillig bonus

En valgfri «tidsmodus» der det er 30 sekunder per hytte, og det gis inntil 200 ekstra poeng for raske svar. Vis en enkel nedtellingslinje over kartet. Det skal være et valg, ikke standard, så de som vil kose seg med bildene fortsatt kan det.

**Hvor:** `startRunde()` starter tiden, `gjett()` stopper den. Spillet må gjette automatisk når tiden er ute, også uten markør (0 poeng).

### 9. Flere fakta om hytta i fasiten

Fasiten viser i dag betjening, område, kommune og høyde. Fasiten er der spilleren lærer noe, så den kan gjerne gi mer:

- antall sengeplasser
- når hytta ble bygget eller åpnet
- en kort, morsom setning om hytta

Dette kan hentes fra ut.no med Ut.no-connectoren når hyttelista oppdateres, og legges inn som nye felt i `data/hytter.js`. Teksten skal komme fra ut.no eller være skrevet av oss selv, ikke kopiert fra andre nettsteder.

## Større idéer

### 10. Hyttepass: samle stempler

Hver gang spilleren treffer en hytte innenfor for eksempel 5 km, får hytta et stempel i et «hyttepass» som lagres i nettleseren. Vis passet som et rutenett med alle 121 hyttene, der de funne er i farger og resten er grå. Gi merker for å fullføre et område, for eksempel «Alle hyttene i Jotunheimen» eller «Hele Østmarka».

Dette gir en grunn til å komme tilbake mange ganger, og passer godt til en forening som eier så mange hytter.

**Hvor:** ny `localStorage`-nøkkel med en liste over hytte-id-er, og en ny dialog i `index.html`. Spillet må fortsatt virke om lagringen ikke er tilgjengelig, slik rekorden gjør i dag.

### 11. Ekstrarunde: Hvilken ligger høyest?

En kort bonusrunde etter de fem hyttene: vis to hyttebilder og spør hvilken som ligger høyest. Dataene (`moh`) finnes allerede. Fannaråkhytta på 2 068 moh. mot Babord på Gressholmen på 5 moh. er lett, men Glitterheim mot Leirvassbu er det ikke. Riktig svar gir 250 bonuspoeng.

Samme oppsett kan brukes til andre spørsmål senere, for eksempel «Hvilken er betjent?».

### 12. Felles toppliste

En toppliste for alle ansatte vil gjøre spillet mer sosialt, men krever et sted å lagre poengene, og GitHub Pages kan ikke det alene. Dessuten er repoet public. Om dere vil ha dette:

- poengene må lagres utenfor repoet, i en egen tjeneste
- spilleren bør velge et kallenavn selv, ikke bruke ekte navn eller e-post, siden det ellers blir personopplysninger
- ingen nøkler eller passord kan ligge i koden

Dagens utfordring med deling i Teams (forslag 7) gir mye av den samme moroa uten noe av dette, så den bør komme først.

## Småting i dataene vi la merke til

Ikke direkte morsomhet, men det påvirker opplevelsen:

- **Fotografnavn som ikke er navn.** Noen bilder har «Bjørnhollia», «DNT oslo», «DNT Oslo» eller «DNT Oslo og Omegn» som fotograf. CLAUDE.md sier at fotografens navn alltid skal vises. Sjekk på ut.no om det finnes riktig fotografnavn, eller skriv «Foto: DNT Oslo og Omegn» likt for alle disse.
- **Hytter på samme tun.** Nydalshytta, Nydalsbua, Røverhula og Fjellvang ligger nesten på samme punkt, og det samme gjelder Drømmen og Myrsetra. Spillet stopper allerede to slike i samme runde (`MIN_AVSTAND_KM`), men i dagens utfordring (forslag 7) bør det sjekkes at ikke flere av dem gjør markarundene for like.
- **Ett område har bare én hytte** («Tafjordfjella og Reinheimen»), og «Skarvheimen og Hardangervidda» brukes bare av Finsehytta. Det spiller liten rolle i dag, men får betydning om dere lager spillmoduser eller merker per område (forslag 6 og 10).

## Hva som må avklares før noe lages

- **Lyd og grafikk:** Skal spillet få lydeffekter eller egne ikoner, må vi ha rett til å publisere dem. DNT-logoen har egne regler, så spør før den brukes.
- **Tone:** Kommentarer og tekster i spillet bør sjekkes mot DNT-språket.
- **Poengskala:** Tallene i forslag 5 er et utgangspunkt. Prøv dem på noen kollegaer før de låses.

## Forslag til rekkefølge

1. Hint-modus (4) og rettferdigere poeng (5), fordi de gjør hver runde bedre.
2. Dagens hytter (7), fordi det gjør delingen i Teams morsom.
3. Raske forbedringer (1, 2, 3) kan tas når som helst, også av nye bidragsytere.
4. Spillmoduser (6), hyttepass (10) og bonusrunde (11) når grunnspillet sitter.
