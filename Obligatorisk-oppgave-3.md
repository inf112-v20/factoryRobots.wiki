# Obligatorisk oppgave 3

## Deloppgave 1: Team og prosjekt

### Referat fra møter
Møtereferater er lagt ved i Wiki'en

### Roller i teamet
Vi beholder de samme rollene som i obligatoriske oppgave 2. Nå som vi har kommet lenger inn i prosjektet har alle lært hva som skal til i de forskjellige rollene og derfor har vi mindre fokus på det. Unntak til dette er Teamleader og Sekretær som har sine egne ansvarsområder.

### Nevnverdig prosjektmetodikk
En konsekvens av korona utbruddet har vært at vi ikke har muligheten å møte for å jobbe sammen. Korona utbruddet har fått oss til å hoppe over til en digital løsning der vi snakker over programmet Discord når vi jobber med prosjektet. Dette har vært en meget bra løsning, fordi Discord har alle verktøyene som vi trenger. Dette innebærer chat, voicechat og streaming muligheter av kode. Vi starter møtet med å ta opp issues og hva som skal jobbes med i løpet av møtet. Deretter er det fri bane for å spørre, diskutere og jobbe i par igjennom møtet. Vi deler møtet opp i flere voicechats, den ene er for arbeidsro og de andre er for diskusjoner.

### Retroperspektiv frem til nå
Frem til nå har vi fått til en bra flyt når det kommer til prosjektmetodikken vår. Et forbedringspunkt fra obligatoriske oppgave 2 var at vi skulle ha en jevn jobbflyt mellom møtene også. Med å følge opp på det punktet har vi klart å få mer gjort og møtene er også blitt mer effektive. Dette er fordi de blir brukt til mindre indviduell jobbing. som et resultat av dette er det da blitt mer spørring og gruppejobbing på møtene. I starten av obligatorisk oppgave tre så lagde vi en milestone, assignment 3 på github hvor vi la til alle issues som vi ønsket å få gjort til denne innleveringen, samt at vi assignet alle issuene til medlemmer på teamet. Dette har gitt oss et bra overblikk over hvem som skal fokusere på hva. Dessuten jevner vi ut forskjeller på commits i gruppen. 

### Forbedringspunkter
* Bli bedre på å dokumentere kode underveis.
* Forbedre brukerhistorier og arbeidskrav FØR vi begynner å jobbe med issue.

### Prioritering av oppgaver
//Legg ved skjermdump av project board ved innlevering.

Implementert kort og interface, 
For å utvikle flere spillfunksjoner har vi prioritert kort og kortenes funksjoner på spillbrettet til denne innleveringen. For at spillerne etterhvert skal kunne bruke kortene, er det nødvendig at funksjonaliteten er utviklet. Derfor har vi til denne innleveringen fokusert på å lage ferdig objektfunksjoner, før det senere blir tilgjengelig for spilleren. Dette er nødvendig for at vi senere skal kunne bruke funksjonaliteten på spillere. 
//INNSPILL
 

### Gruppedynamikk og kommunikasjon
Gruppemedlemmer jobber individuelt med sine arbeidsoppgaver. Om gruppemedlemmer har spørsmål går involverte inn i en annen voicechat og diskuterer der.

Kommunikasjon på møter er meget bra. Vi sørger for at de som trenger arbeidsro har muligheten til å være i den rolige voicechaten og blir hentet hvis det er noe som må diskuteres. I tillegg jobber vi individuelt i fritiden og spør gjerne andre gruppemedlemmer i mellom møter om det trengs. 
Vi har to til tre møter i uken.


# Deloppgave 2: Krav
### Hvilke krav dere har prioritert

Til denne innleveringen har vi prioritert issues som er knyttet til Milestone - Assignment 3
Link til Milestone - Assignment 3: https://github.com/inf112-v20/factoryRobots/milestone/1?closed=1

Vi har prioritert å få inn mer grafikk til spillet. Dette inkluderer kort og spillmeny, samt funksjonalitet tilhørende. I tillegg har vi prioritert å ferdigstille objektfunksjonalitet slik at vi til neste obligatoriske oppgave kan ha et komplett spill. 
Vi arbeider også med å få ferdig rundesystemet til spillet, slik at vi kan utføre alle objektfunksjonene i bestemt rekkefølge.


### Brukerhistorier, arbeidsoppgaver og akseptansekrav
Vi har skrevet brukerhistorier, arbeidsoppgaver og akseptansekrav på vært enkelt issues knyttet til Assignment 3 i Milestone.

### Hovedkrav og MVP
Vi følger fortsatt opprinnelig plan og rekkefølge for hvordan vi skal utvikle spillet. Etter å ha fått på plass minstekravene for at spillet skal fungere har vi nå satt oss nye krav og MVP for videre utvikling.
Krav som vi ser på som MVP funksjonene ved denne innleveringen er de vi mener er viktigst for å få gjennomføre en fase. Derfor har vi lagt vekt på kort og kortfunksjonalitet, samt rundesystemet. Gi Robotens funksjonalitet på objekter på brettet.

* Kortfunksjonalitet, fordi bevegelsen til roboten i en fase avhenger av kortene og dens funksjonalitet

* Rundesystemet, alle spillfunksjoner blir kalt inn i rundesystemet for å utføre fasen i riktig rekkefølge

* Robotens funksjonalitet, for at kort og brettobjekter fungerer på roboten i en fase

Det er verdt å nevne at i utviklingen har vi hatt høy fokus på å få frem roboten sin back end funksjonalitet der det i senere tid vil være mulig å vise fysisk i spillet på et senere tidspunkt. Vi har valgt å ha høy fokus på kort funksjonalitet, fordi det er viktig å få på plass dette for å også kunne bruke rundesystemet effektivt. Dette har vi klart bra på en visuell måte og funksjonell måte der det vil bli tatt i bruk når rundesystemet er ferdig utvikliet.

### Bugs
Vi prøver å ikke merge brancher som inneholder bugs, samtidig hjelper det at vi har mange tester til spillfunksjonene. Vi har likevel noen små bugs når det gjelder resizing av skjerm og skjermer med for lav oppløsning.

### Ubrukte funksjoner og krav
Frem til nå har vi hatt høy fokus på back end utvikling med unntak av menu og kort. En konsekvens av dette er at ikke alle funksjoner i klasser er tatt i bruk ennå. Det er også visse superklasser og interface som krever at visse funksjoner er implementert selv om de ikke brukes, så disse kan ikke utelates uten kompileringsfeil. Det er også verdt å nevne at dette ikke er et ferdig produkt når det slippes, så det vil være naturlig at det er ubrukt kode visse steder.


# Deloppgave 3: Produktleveranse og kodekvalitet

### Bygge, teste og kjøre prosjekt
Finner du i README.md

### Klassediagram
Klassediagram representerer utvalgte metoder vi anser som viktigst for å presentere spillet. Det finner du i Deliverables/UML.

### Tester
Manuelle tester ligger i Deliverables/ManualTests.md //kanskje et annet navn

### Vektleggelse i kodebasen
Det er verdt å nevne at noen gruppemedlemmer har større issues som vil ta lenger tid. I tillegg har vi fremdeles roller på teamet og derfor forskjellige ansvarsområder som ikke innebærer å commite til prosjektet i like stor grad. Som vi har nevnt tidligere så har en i gruppen hatt problemer med at commits som ikke ble registrert på github og kan derfor være ukorrekt antall commits som er representert. Det er verdt å nevne at vi i starten av prosjektet assignet likt antall issues til hvert gruppemedlem og på grunn av størrelse på issues vil folk bli ferdig på forksjellige tidspunkt. Derfor er det blitt omfordeling av issues etter behov.





