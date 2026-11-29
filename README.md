# Databaser-SQL-
Databaser ; SQL server , SQL nettverk , web og kryptering

OPPGAVE 1-
Steg 1 –  SQL Server

En databasemotor er programvaren som lagrer data og behandler forespørsler mot databasen. I denne laben bruker vi Microsoft SQL Server på Windows Server.

Tenk på nivåene slik:
- SQL Server er tjenesten som kjører.
- FjordTekDB er en database i SQL Server.
- Kunde, Ansatt og Sak er tabeller i FjordTekDB.
Forskjellen er viktig fordi en god datamodell ikke hjelper hvis SQL Server-tjenesten ikke kjører. Derfor må vi forstå både infrastrukturen og dataene.

STEG 2- laster ned SQL Server 
 lastet ned SQL Server Express 2025 og SSMS.
 Gi Instansnavn: .\SQLEXPRESS
 
Steg 3 – opprett FjordTekDB
Lagte en Database  FjordtekDB

CREATE DATABASE FjordTekDB;
GO

USE FjordTekDB;
GO

<img width="227" height="285" alt="image" src="https://github.com/user-attachments/assets/a4aa9043-af89-4eee-b948-917f93cac8c4" />

Steg 4 – lag tabeller fra ER-modellen

Vi bruker tre tabeller fra forrige uke. Sammenlign SQL-koden med ER-diagrammet.

CREATE TABLE Kunde (
    KundeID int PRIMARY KEY,
    Navn varchar(100) NOT NULL,
    Epost varchar(150),
    Telefon varchar(30)
);

CREATE TABLE Ansatt (
    AnsattID int PRIMARY KEY,
    Navn varchar(100) NOT NULL,
    Avdeling varchar(100),
    Epost varchar(150)
);

CREATE TABLE Sak (
    SakID int PRIMARY KEY,
    Tittel varchar(150) NOT NULL,
    Status varchar(50),
    OpprettetDato datetime,
    KundeID int NOT NULL,
    AnsattID int,
    FOREIGN KEY (KundeID) REFERENCES Kunde(KundeID),
    FOREIGN KEY (AnsattID) REFERENCES Ansatt(AnsattID)
);

CREATE TABLE oppretter en tabell. PRIMARY KEY identifiserer hver rad unikt. FOREIGN KEY kobler en rad til en rad i en annen tabell.

sammenlign med modellen :
Kunde.KundeID   (PK) 1 ──── M Sak.KundeID   (FK)
Ansatt.AnsattID (PK) 1 ──── M Sak.AnsattID (FK)

<img width="180" height="287" alt="image" src="https://github.com/user-attachments/assets/eaa5e6fb-4c3e-4e37-ada7-02b33e204484" />


Steg 5 – legg inn noen testdata
INSERT legger inn nye rader. Vi starter med noen få kunder og ansatte, slik at resultatet er enkelt å kontrollere manuelt.

INSERT INTO Kunde (KundeID, Navn, Epost, Telefon)
VALUES
    (1, 'Kari Hansen', 'kari@example.no', '90000001'),
    (2, 'Per Olsen', 'per@example.no', '90000002');
    
<img width="497" height="253" alt="image" src="https://github.com/user-attachments/assets/b20bebb0-e583-40bc-8ee6-4cb12c31abb7" />

INSERT INTO Ansatt (AnsattID, Navn, Avdeling, Epost)
VALUES
    (1, 'Ola Nordmann', 'Support', 'ola@fjordtek.no'),
    (2, 'Anne Berg', 'Support', 'anne@fjordtek.no');

 Lagt deretter inn minst tre saker selv. Bruk KundeID- og AnsattID-verdier som finnes i tabellene. AnsattID kan være NULL, siden kolonnen ikke er definert som NOT NULL.

INSERT INTO Sak (SakID, Tittel, Status, OpprettetDato, KundeID, AnsattID)
VALUES
    (1, 'Kan ikke logge inn', 'Åpen', GETDATE(), 1, 1),
    (2, 'Spørsmål om faktura', 'Under arbeid', GETDATE(), 2, 2),
    (3, 'Oppdatering av kontaktinfo', 'Ny', GETDATE(), 1, NULL);
    
 <img width="625" height="269" alt="image" src="https://github.com/user-attachments/assets/d7cdc590-77fd-406d-968f-75daf404320f" />

 STEG 6- hent og kontroller data 
SELECT brukes til å lese data.    
SELECT * FROM Kunde;
SELECT * FROM Ansatt;
SELECT * FROM Sak;

<img width="134" height="278" alt="image" src="https://github.com/user-attachments/assets/9c687cfa-9ae6-4fce-81c5-bcd1067ffd85" />


Du kan også hente bare feltene du trenger:
SELECT KundeID, Navn, Epost
FROM Kunde;

Steg 7 – sammenlign ER-modell og database

Finnes tabellene Kunde, Ansatt og Sak, 
alle tabellene  har riktig primærnøkkel (PK)

<img width="224" height="383" alt="image" src="https://github.com/user-attachments/assets/aa8fbeed-fc8e-469d-81bc-d8eb26170e91" />

Fant KundeID og AnsattID i Sak.

<img width="203" height="139" alt="image" src="https://github.com/user-attachments/assets/5d787818-f774-41b3-86ab-1656eababf40" />


OPPGAVE -2 
Steg 1: Filtrer med WHERE
WHERE lar deg velge hvilke rader spørringen skal hente. Da kan du finne akkurat den informasjonen du trenger, i stedet for å vise hele tabellen.
SELECT *
FROM Sak
WHERE Status = 'Åpen';
Prøv også å finne en bestemt kunde ved å filtrere på KundeID.

<img width="935" height="173" alt="image" src="https://github.com/user-attachments/assets/24c2caec-0052-4fa5-90d6-a9c06cb00c27" />


Steg 2: Sorter resultatet
ORDER BY sorterer radene som vises. Det endrer ikke dataene i tabellen.
SELECT *
FROM Sak
ORDER BY OpprettetDato DESC;

DESC sorterer fra nyeste til eldste, mens ASC sorterer fra eldste til nyeste. Det er for eksempel nyttig når du vil se de nyeste sakene først.

Steg 3: Oppdater data på en trygg måte
UPDATE endrer data i tabellen. Før vi kjører kommandoen, bør vi derfor kontrollere hvilke rader den kommer til å treffe.

Kjør SELECT → kontroller raden → kjør UPDATE → kjør SELECT på nytt
SELECT *
FROM Sak
WHERE SakID = 1;

UPDATE Sak
SET Status = 'Lukket'
WHERE SakID = 1;

SELECT *
FROM Sak
WHERE SakID = 1;
WHERE er spesielt viktig i en UPDATE. Hvis du utelater den, kan kommandoen endre alle radene i tabellen.

<img width="349" height="284" alt="image" src="https://github.com/user-attachments/assets/a40167dd-75d2-47de-94eb-b18d4b5c7a56" />


 OPPGAVE- 3
 teg 1: Forstå klient/server-modellen
SERVER01 kjører SQL Server og lagrer databasen. CLIENT01 er maskinen som kobler seg til serveren for å bruke databasen.
CLIENT01 → TCP/IP → SERVER01 / SQL Server → FjordTekDB
For at dette skal fungere, må klienten finne serveren, nå SQL Server på riktig TCP-port og få svar fra tjenesten.

Steg 2: Aktiver TCP/IP for SQL Server

På SERVER01 åpner vi SQL Server Configuration Manager. Gå til SQL Server Network Configuration, velg protokollene for SQL Server-instansen , og aktiver TCP/IP hvis den er deaktivert.

En lokal tilkobling kan fungere selv om SQL Server ikke tar imot TCP-forbindelser fra andre maskiner. Klienter på nettverket trenger TCP/IP.

Steg 3: Konfigurer en fast port
SQL Server Express bruker ofte en navngitt instans og kan være konfigurert til å bruke en dynamisk port. I en lab er en fast port enklere å teste og åpne i brannmuren.

I SQL Server Configuration Manager åpner vi  egenskapene for TCP/IP. Under IP Addresses, finn IPAll. Tøm feltet TCP Dynamic Ports, og skriv den valgte porten i TCP Port. For eksempel kan du bruke port 1433 hvis den er ledig og passer til laboppsettet.

Start SQL Server-tjenesten på nytt etter at vi  har endret protokoll- eller portinnstillingene. Endringene trer ikke i kraft før tjenesten starter på nytt.

En annen port enn 1433 gir ikke i seg selv sterkere sikkerhet. Her bruker vi en fast port for å gjøre oppsettet enklere å teste og feilsøke.

Steg 4: Åpne porten i Windows-brannmuren
På SERVER01 oppretter jeg en innkommende regel i Windows Defender Firewall som tillater TCP-trafikk på porten jeg valgte. Begrens regelen til labnettverket hvis det er aktuelt.

Selv om SQL Server lytter på riktig port, kan brannmuren stoppe trafikken før den når tjenesten.

Steg 5: Test forbindelsen fra CLIENT01
Åpne PowerShell på CLIENT01. Test først at servernavnet kan slås opp, og deretter at porten kan nås:
nslookup SERVER01
Test-NetConnection SERVER01 -Port 1433
Bytt ut .\SQLEXPRESSS og 1433 hvis vi  bruker et annet servernavn eller en annen port.

Hvis resultatet viser TcpTestSucceeded : True, får klienten kontakt med TCP-porten.

Steg 6: Koble til fra CLIENT01
Åpne SQL Server Management Studio (SSMS) på CLIENT01. I tilkoblingsvinduet skriver jeg  inn servernavnet og porten du har konfigurert. Med port 1433 kan serveradressen for eksempel være:
.\SQLEXPRESS,1433
Når er koblet til, velger jeg databasen FjordTekDB og kjører denne spørringen:
SELECT *
FROM Kunde;

<img width="129" height="279" alt="image" src="https://github.com/user-attachments/assets/f85d3e99-08cf-4335-ae08-c49d83ed393e" />

Hvis spørringen viser rader fra Kunde, fungerer hele tilkoblingskjeden:
CLIENT01 → DNS og nettverk → TCP-port → SQL Server → FjordTekDB → data

OPPGAVE-4 
Koble en webapplikasjon til SQL Server
Denne oppgaven viser hvordan en webapplikasjon kan hente kundedata fra FjordTekDB. Nettleseren ber backend-tjenesten om data, og backend kobler seg til SQL Server.

Steg 1: La backend koble til databasen
En webapplikasjon består ofte av en frontend som vises i nettleseren, og en backend som kjører på en server. Backend-tjenesten håndterer databaseforbindelsen:
Nettleser → Backend/API → SQL Server → FjordTekDB
Nettleseren skal ikke koble direkte til SQL Server. Da måtte tilkoblingsinformasjon og eventuelle hemmeligheter vært tilgjengelige i klienten. Backend gir oss et mellomledd som kan håndtere forbindelsen og kontrollere hvilke data som sendes tilbake.
Steg 2: Forstå connection string
En connection string forteller applikasjonen hvilken server og database den skal koble til, og hvilke tilkoblingsvalg som skal brukes.
Server=tcp:SERVER01,1433;Database=FjordTekDB;Integrated Security=true;Encrypt=true
Her betyr:
- Server=tcp:.\SQLEXPRESS,1433 at SQL Server finnes på SERVER01, på TCP-port 1433.
- Database=FjordTekDB velger databasen applikasjonen skal bruke.
- Integrated Security=true bruker Windows-identiteten som kjører backend-tjenesten.
- Encrypt=true ber om en kryptert forbindelse.
Tilkoblingsverdien må tilpasses serveren, porten og autentiseringsmetoden i laben. Ikke legg databasepassord eller ferdige, hemmelige connection strings i frontend-koden eller et offentlig GitHub-repository. Lagre hemmeligheter på en sikker måte på backend-siden.

Steg 3: Hent kundelisten gjennom backend
Målet er å hente en enkel kundeliste. Flyten kan se slik ut:
index.html → /api/kunder → SQL-spørring → kundedata
Frontenden sender en forespørsel til backendens /api/kunder-endepunkt. Backend kobler seg til SQL Server, kjører spørringen og sender resultatet tilbake:
SELECT KundeID, Navn, Epost
FROM Kunde;

Steg 4: Krypter forbindelsen
TLS-kryptering beskytter data mens de sendes mellom backend og SQL Server. Kryptering og autentisering har ulike oppgaver: Kryptering beskytter trafikken, mens autentisering avgjør hvem som får koble til.

I en isolert lab kan et selvsignert sertifikat brukes til å øve på kryptert trafikk. Klienten kan likevel være ute av stand til å bekrefte serverens identitet på samme måte som med et sertifikat fra en sertifikatutsteder den stoler på.

Steg 5: Kontroller om SQL-forbindelsen er kryptert
Kjør denne spørringen fra den aktuelle SQL Server-forbindelsen:
SELECT encrypt_option
FROM sys.dm_exec_connections
WHERE session_id = @@SPID;
Hvis encrypt_option viser TRUE, er den aktuelle forbindelsen kryptert.
     
