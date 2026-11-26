# Databaser-SQL-
Databaser ; SQL server , SQL nettverk , web og kryptering

OPPGAVE 1-
Steg 1 –  SQL Server?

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


Steg 5 – legg inn noen testdata
INSERT legger inn nye rader. Vi starter med noen få kunder og ansatte, slik at resultatet er enkelt å kontrollere manuelt.

INSERT INTO Kunde (KundeID, Navn, Epost, Telefon)
VALUES
    (1, 'Kari Hansen', 'kari@example.no', '90000001'),
    (2, 'Per Olsen', 'per@example.no', '90000002');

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
 STEG 6- hent og kontroller data 
SELECT brukes til å lese data.    
SELECT * FROM Kunde;
SELECT * FROM Ansatt;
SELECT * FROM Sak;

Du kan også hente bare feltene du trenger:
SELECT KundeID, Navn, Epost
FROM Kunde;

Steg 7 – sammenlign ER-modell og database

Finnes tabellene Kunde, Ansatt og Sak, 
alle tabellene  har riktig primærnøkkel (PK)
Fant KundeID og AnsattID i Sak.

