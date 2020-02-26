# Obligatorisk oppgave 2

## Deloppgave 1: Prosjekt og Prosjektstruktur
### Roller i teamet
I dette prosjektet har vi holdt de samme hovedansvars rollene som i sist prosjekt. Rollen som har vært mest relevant i dette prosjektet er teamlead som Håvard fremdeles har. Dette fungerer bra for hele teamet fordi han har bra kontroll over prosjektet og videre steg fremover.

### Andre roller
Rollene vi har tildelt fra obligatorisk oppgave 1 fungerer bra nok og vi har derfor ikke trengt å dele ut nye ansvarsområder.

### Prosjektmetodikk å nevne
Frem til nå har vi delt ut arbeidsoppgaver til vert medlem og gjennom arbeidsprosessen holder vi bra kommunikasjon og spør om hjelp hvis vi sitter fast. Denne prosjekt metodikken har fungert bra. Som resultat unngår vi misforståelser og forvirring i tillegg til at vi får rask progresjon. Når vi tenker på måter å implementere nye funksjoner er det ofte diskusjon på hva som hadde vært den beste løsningen. Dette fungerer bra fordi vi kommer fort frem til en konklusjon og jobber videre der ifra. I dette prosjektet bruker vi kanban som prosjektmetodikk.

### Gruppedynamikk
Gruppemedlemer jobber med hver sin arbeidsoppgave og tilfeller der arbeidsoppgavene er mer utfordrende så jobber flere med samme arbeidsoppgave.

### Kommunikasjon i gruppen
Vi mener vi har bra kommunikasjon. Vert gruppemedlem tar ansvar og gir en innsats for å fullføre sin arbeidsoppgave. Om problemer kommer opp så blir de diskutert mellom folk med relevante arbeidsoppgaver. Generelt så jobber vi med prosjektet i møter.

### Retroperspektiv frem til nå
Rollene vi har delt ut har vært viktig for at prosjektstrukturen vår har hatt en jevn flyt. Derfor har vi startet hvert møte med å bli enig om hva vi ønsker å få ut av møtet og at alle har hatt arbeidsoppgaver å jobbe med. Selv om kompetansen varier i teamet, prøver vi å gi ut varierende arbeidsoppgaver der vi ønsker å utvide kompetansen til alle på teamet og sammarbeider for å komme videre i prosjektet. Fra start av ønsket vi å drive testdrevet utviktlig og par-programmering. På ettertid har vi funnet ut at dette ikke er den beste metoden for oss å arbeide på. Dette er fordi det er vanskelig å drive tester når vi jobber med GUI og et ukjent rammeverk. Av den grunn har vi valgt å følge kanban. Vi følger derfor ikke en spesifikk metodikk.

Et punkt vi kan forbedre er hvordan kommuniserer via slack mellom møtene. Selv om vi etter hvert møte blir enig om hva vi skal gjøre til neste gang er ikke kommunikasjonen så mye mer enn commits i slack. Dette er noe kan bli flinkere på som for eksempel å stille hverandre spørsmål eller spørre hvis vi lurer på noe.

### vektlegging på commit i gruppen
Som tidligere nevnt er det forskjellig kompetanse på teamet. Det gjør at arbeidsoppgaver vil variere i hvor lang tid en oppgave vil ta. Vi har i mål at alle skal jobbe med programmeringsbaserte oppgaver og har høyt sats på sammarbeid hvis en oppgave byr på flere problemstillinger. Det vi har erfart i dette prosjektet er at noen Issues inviterer nye utfordringer og ideer som har gjort at den må omskrives. Dette er da faktorer som kan variere mellom hvert Issue.

### Referater 
Møtereferater er lagt ved.

### Tre forbedringspunkter
 - Vi ønsker bedre kommunikasjon mellom møtene.
 - Bli flinkere til å legge ved label på projectboardet.

## Deloppgave 2: Krav

Noen av disse kravene er veldig små endringer og ikke spesifike brukerhistorier. Vi ønsker å vise alle punktene men vil spesifisere hva som er viktiegere enn andre. De som vi har startet på mangler commit.

### Impementer kortstokk
 - Brukerhistorie: For at spilleren skal kunne velge videre trekk.
 - Akseptansekriterier: Lag kortstokken, rett mengde kort av hver type og må trekke tilfeldig kort.

### Iverksette powerdown
 - Brukerhistorier: Stoppe spiller sin tur og gi health points til robot.
 - Akseptansekriterier: Player mister kortfunksjon for en runde og fjerner alle damagetokens.

### Implementere laser
 - Brukerhistorie: Laser er en viktig funksjon i spillet.
 - Akseptansekrav: 

### Abstrahere kart funksjonalitet
 - Brukerhistorier: 
 - Akseptansekriterier:
 - Referanse commit: 42afc72366a50dc879a3751759031287d0da0f27

### Kart innhold
 - Brukerhistorier: Vise alle objektene på mappet.
 - Akseptansekriterier: Lag en liste som holder på objektene på mappet.
 - Referanse commit: 1e4570ddf0214eeb6c2823e8199211ce01430bfc

### Implementere retning
 - Brukerhistorier: Vite vilke retning objektet peker.
 - Akseptansekriterier: Holder styr på Objektets pekende retning.
 - Referanse commit: f6a73e7ae9b0dfb794c4ee4cbd6b7bbebc5ef8da

### Legge til innhold, cellestruktur og opposisjon
 - Brukerhistorier:
 - Akseptansekriterier:
 - Referanse commit: 6fcd5664d8e50ee5e19c043bf1862a0ff57ad896

### Fabrikkfunksjon for å lage objekter i kartet
 - Brukerhistorier: Bestemme funksjonalitet.
 - Akseptansekriterier: Ha en funksjon som leser kartet og lager objekter utifra innholdet.
 - Referanse commit: 6fcd5664d8e50ee5e19c043bf1862a0ff57ad896

### Lage enum for å identifiere celler 
 - Brukerhistorier: Vise map på riktig posisjon.
 - Akseptansekriterier: Lage enum mapper objektets navn til nummeret objektet har i tile-settet.
 - Referanse commit: 1b03cf4ece885b6b8f3a098e9bb20cd3e3c97182

### Lage objekt-fabrikk
 - Brukerhistorier: Legger til funksjonalitet om objekter.
 - Akseptansekriterier: Lage objektene som ligger på kartet.
Referanse commit: 686db56fa26dbeccf5fab93a3083cca990db2cf0

### Forhindre ulovlige trekk
- Brukerhistorier: Kontrollere roboten sine bevegelser.
- Akseptansekriterier: Roboten blir stoppet av vegger. Roboten blir stoppet av kanten av kartet.
 - Referanse commit: 273d4d94996812a8130a6b1f0f4278b4ca757772

## Ferdig med krav


### Prioriteringer fremover
Vi ønsker å fokusere på å utvikle funksjonene på de ulike objektene på kartet. Eksempler på dette er laser, belt og logikken bak spillkortene. Dette er viktig å få unnagjort fordi de er nødvendig for videre utvikling av spillet.


### Hvordan vi har prioritert oppgaver i prosessen

### Hovedkrav vi anser som MVP og hvorfor
De viktigste MVP funksjonene er de som vi fikk gjort i den første oppgaven. Dette inneholder funksjonene kart, spillere, bevegelse og avslutte spillet. Dette vil si at det er mulig å spille spillet, men det er ingen brett-funksjoner som vil gjøre spillet interressangt.
 - Kart er viktig fordi vi trenger et kart å bevege oss rundt på.
 - Spiller er viktig fordi vi trenger spillere for å spille spillet.
 - Bevegelse er viktig fordi vi trenger å gå rundt på brettet.
 - Avslutte spillet er viktig fordi vi trenger muligheten til å slutte å spille når vi ikke ønsker å spille.

### Krav vi har prioritert
Vi har prioritert å å lage kartet og funksjonaltet til celler slik at funksjonen til hver objekt kan bli inplementert i fremtiden. Funksjoner har implementert er at spiller ikke kan gå gjennom vegger eller forlate kartet. Vi laget objekter på kartet og gitt de navn. Videre er det da viktig å implementere funksjon til objekter på kartet.

### Bugs i krav
Vi har passet på å ikke merge brancher om vi finner bugs. Derfor har vi ikke opplevd noen feilfunksjoner opp til nå. 

Det er verdt å nevne at alle nye pusher vi gjør fungerer og er feilfrie.


## Deloppgave 3: Kode

/*
Gå gjennom dette med gruppen
*/

### Hvordan prosjektet bygger, testes og kjøres

### Lever potensiell klassediagram(om det er mange klasser)



