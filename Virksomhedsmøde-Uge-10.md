# EG Team Online
### Tid:
* 14:15 - 16:00
### Sted:
* U46
### Dagsorden:
* Introduktion
* Spørgesmål
* Pause
* Evt.

### Referat:
* Sagsbehandler
  * Kan føre dagbog
  * Samtykke gives på papir (ikke i systemet endnu)
  * Kan have rettighed til at se behandlingsforløb etc.
  * Sagsbehandler udarbejder handleplan - bostedet beslutter hvordan det passer
  * Sender informationer om beboeren til bostedet
  * Et antal beboere (ikke vigtigt for systemet)

* Logging
  * Hvem har haft adgang til hvad og hvornår?
  * Optionalt da der er standard løsninger ved EG Team Online

* Afdelinger
  * Seperate bosteder (Handicap et, misbrug et andet)

* Beboere (værge/pårørende)
  * Har adgang til en lille del af systemet.
  * Systemet er hovedsagligt medarbejder rettet
  * Beboerne kan kun se det behandlerne vælger at dele med dem
    * Men kan bede om akteindsigt
  * Logger ind med NemId

* Roller
  * Læger, Socialpædagoger, Administratorer, Medicinansvarlige

* Admin
  * Opretter beboer og behandler
  * Dokumentation til hvem der har admin adgang
  * Selv vælge hvor meget superbrugeren fra bostedet kan tilgå
  * Skal oprettes

* Data / brugeroplysninger
  * Både for beboer og medarbejder
  * Medarbejder skal anonymiseres
  * Bruger CPR til at tilgå data
  * Beboere skal kunne få alle data omkring dem
  * Data skal holdes i 5 år
    * Efter skal det arkiveres til staten og slettes.
    * Det kan ønskes at arkiveres og slettes før

* 3. party systemer
  * Fælles Medicinkort
  * Stofmisbrugsdatabase
  * CPR infos
  * Danmark Statistik

* Login
  * Login af ?AD?
  * Two factor authentication
  * RFID / NFC
  * Login er optionalt for os

* Sikkerhed
  * Kryptering hvor serveren er med TLS

* At komme ind i systemet
  * Automatisk efter udredning
  * Gennem Kommunen

* Dagbog
  * Autogenerering af Medicin forløb
  * Kan slåes fra

* Kalender
  * Fælles kalender for hele afdelinger
  * Individuelle kalender for beboere
  * Medarbejderne kan se hvilke events en beboer skal til
  * Dagsrutiner
  * Kun tænkt til beboer
  * Piktogrammer for beboernes skyld (Hvis de ikke kan læse fx.)
  * Piktogrammer skal ikke være predefineret for hver enkelte case
  * Piktogrammer & Datasikkerhed
    * De er fysisk opdelt så ingen brug for overvejelser
  * Piktogrammer er hovedsagligt til den daglige rutine

* Brugervenlighed
  * Designsprints (google)
  * Sprints sammen med kunderne
    * Finde en løsning der passer til alle
  * Store krav til EG Team Online
  * Solgt til IT-noobs så brugervenligheden er vigtigt

* Serveren
  * EG Team Online har ansvaret
  * Uddelegeret til 3rd party

* Backups
  * Dagligt af hele databasen

* Bosteder i samme kommuner kan administreres sammen
*
*
## Etc.
* Arkitektur - ?Spring? Security

## OL
* En del ressourcer på bugfixing
* Udbuds orienteret
* Private botilbud
* EG Teams Styrker
  * Deres faglighed (Samarbejde med pædagoger)
* To andere konkurenter
  * KMD
  * Systematic
* Hosting Adobe connect (leverandør)
* Kerneprincip - den faglige partner til at løse problemer
* Største udfordring: 20 år gammel system - fra moduler til et samlet system - dataafgrænsning - organisation
* Meget ansvarlighed nede i hierakiet
  * Ansætte folk der er klogere end dem selv
* Indflydelse af danmarks datasikkerheds strategi
* Salg til private botilbuder
* Salgsafdeling fanger kunder 
* Hvor meget magt har kunder for EG Team Online
  * Meget politisk bestemt
  * Kunden har selvfølgelig også meget
  * Brugerne af systemet har ikke særlig meget magt
* Loyale kunder
* Opdatering af gamle systemer efter lovændringer
* Være up to date med hvad der er brug for
* Dyrt at skifte til et system af en konkurrent
* Svært at komme ind i markeden
  * Der bruges referencer

## Bog anbefalinger
* Clean Goat? Code? et eller andet med clean