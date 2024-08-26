# Protoilu
Silloin, kun halutaan nopeasti näyttää asiakkaalle sovelluksen toimintaa, tehdään usein ns. prototyyppejä. Web-sovelluksissa käytetään usein Figmaa. C#-sovelluksiin se ei kuitenkaan sovellu, jolloin voi käyttää Office-paketin Access-lomakkeita käyttöliittymän suunnitteluun ja esittelyyn.

# SQL Server näkymät
Käyttöliittymässä tarvitaan usein useammasta taulusta saatavia tietoja tai joudutaan yhdistämään eri sarakkeiden tietoja. Luomalla näkymiä tietokantapalvelimelle saadaan tarvittavat tiedot. Seuraavassa esimerkissä luodaan näkymä, jolla yhdistetään sukunimi ja etunimi yhdeksi tiedoksi Accessin yhdistelmäruutua (combo box) varten:

```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[LainaajaLista]    Script Date: 20.8.2024 9.52.35 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[LainaajaLista]
AS
SELECT        TOP (100) PERCENT LainaajaID, Sukunimi + ' ' + Etunimi AS Kokonimi
FROM            dbo.Lainaaja
GO
```



Näkymää hyödynnetään seuraavassa lomakkeessa:

![Laitelainauslomake](https://github.com/user-attachments/assets/6fdec4e6-0f2b-4a06-99d3-8b94f8130c85)

Sovellusta varten tarvitaan seuraavat näkymät

* Lainassa olevat laitteet: lainauspäivä on määritelty, palautuspäivä puuttuu
* Vapaat laitteet: ei lainauspäivää, joka olisi tänään tai tulevaisuudessa ja palautupäivä kirjaamatta
* Laitteet, joista varaus nyt tai tulevaisuudessa
* Laitteet, jotka ovat lainassa tai niistä on varaus tälle päivälle eli onko laite tänään varattu
* Laitteet jotka ovat tänään vapaana
* Laitteet, jotka ovat vapaana halutulla aikavälillä

:bulb: NULL-arvot, suurempi tai yhtäsuuri, joukko-opillinen erotus (EXCEPT)

## Näkymä lainassa olevista laitteista

Seuraava SQL skripti luo näkymän, joka näyttää lainassa olevien laitteiden ja niiden lainaajien perustiedot

```tsql
-- Näkymä, joka näyttää lainassa olevien laitteiden listan ja niiden lainaajat
USE [Laite3]
GO

/****** Object:  View [dbo].[LainassaOlevatLaitteet]    Script Date: 22.8.2024 9.43.53 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[LainassaOlevatLaitteet]
AS
SELECT        dbo.Laite.Laitetyyppi, dbo.Laite.Nimi, dbo.Lainaus.Lainauspaiva, dbo.Lainaaja.Sukunimi, dbo.Lainaaja.Etunimi, dbo.Lainaaja.Ryhma, dbo.Lainaus.Palautuspaiva
FROM            dbo.Lainaus INNER JOIN
                         dbo.Laite ON dbo.Lainaus.LaiteID = dbo.Laite.LaiteID INNER JOIN
                         dbo.Lainaaja ON dbo.Lainaus.LainaajaID = dbo.Lainaaja.LainaajaID
WHERE        (dbo.Lainaus.Palautuspaiva IS NULL)
GO
```
## Aktiiviset varaukset
Aktiiviset varaukset saadaan seuraavasta näkymästä:
```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[AktiivisetVaraukset]    Script Date: 22.8.2024 13.18.19 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[AktiivisetVaraukset]
AS
SELECT        Laitetyyppi, Nimi, Alkaa, Paattyy, Etunimi, Sukunimi, Ryhma
FROM            dbo.KaikkiVaraukset
WHERE        (Paattyy >= GETDATE())
GO
```
Näkymä näyttää varauksen tiedot, mikäli varaus päättyy tulevaisuudessa tai kuluvan päivän kuluessa. `Getdate()` -funktio palauttaa kuluvan päivän päivämäärän.

## Listat laitetunnuksista
Varattujen ja lainassa olevien laitteiden selvittämiseksi tietokantaan on luotu seuraavat näkymät
* IDListaLainassa, joka antaa listana palauttamattomien laitteiden ID:t
* IDListaVarausTanaan, joka listaa laitteet, joilla on varaus kuluvana päivänä
* IDListaEiVapaaTanaan on unioni kahdesta edellisestä näkymästä. Listaa ID:t sekä lainassa olevista, että varatuista laitteista
* IDListaVapaatLaitteetTanaan on lista kuluvana päivänä lainattavissa olevien laitteiden tunnuksista. Se on toteutettu joukko-opillisena erotuksena

### IDListaLainassa
```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[IDListaLainassa]    Script Date: 26.8.2024 12.07.08 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaLainassa]
AS
SELECT        LaiteID
FROM            dbo.Lainaus
WHERE        (Palautuspaiva IS NULL)
GO
```

### IDListaVarausTanaan
```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[IDListaVarausTanaan]    Script Date: 26.8.2024 12.12.26 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaVarausTanaan]
AS
SELECT        LaiteID
FROM            dbo.Varaus
WHERE        (Paattyy >= GETDATE()) AND (Alkaa <= GETDATE())
GO
```


### IDListaEiVapaa
```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[IDListaEiVapaa]    Script Date: 26.8.2024 12.13.41 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaEiVapaa]
AS
SELECT        dbo.IDListaLainassa.LaiteID
FROM            dbo.IDListaLainassa
                       UNION
SELECT     dbo.IDListaVarausTanaan.LaiteID
FROM      dbo.IDListaVarausTanaan
GO
```

### IDListaVapaatLaitteetTanaan
```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[IDListaVapaatLaitteetTanaan]    Script Date: 26.8.2024 12.14.57 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaVapaatLaitteetTanaan]
AS
SELECT         dbo.Laite.LaiteID
FROM            dbo.Laite 
EXCEPT
SELECT        dbo.IDListaEiVapaa.LaiteID
FROM             dbo.IDListaEiVapaa
GO
```


Joukko-opillisen erotuksen sijaan olisi voinut myös käyttää listaehtoa:
```tsql
-- Esimerkki listan käyttämisestä kyselyn ehtona
USE [Laite3]
GO

SELECT *
FROM dbo.Laite
WHERE LaiteID NOT IN (SELECT dbo.IDListaEiVapaa.LaiteID FROM dbo.IDListaEiVapaa)
```
Esimerkissä näytetään laitteen kaikki tiedot. Jos halutaan pelkät ID:t, muutetaan tähden tilalle *dbo.Laite.LaiteID*.

Joukko-opin avulla tuotetussa vapaiden laitteiden ID-listanäkymää käytetään lopuksi Laitevalinta-yhdistelmäruudun tietolähteenä luomalla seuraava näkymä:
```tsql
USE [Laite3]
GO

/****** Object:  View [dbo].[LaiteValintaVapaaTanaan]    Script Date: 26.8.2024 12.54.31 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[LaiteValintaVapaaTanaan]
AS
SELECT        dbo.Laite.LaiteID, dbo.Laite.Laitetyyppi, dbo.Laite.Nimi, dbo.Laite.Lisatieto
FROM            dbo.Laite INNER JOIN
                         dbo.IDListaVapaatLaitteetTanaan ON dbo.Laite.LaiteID = dbo.IDListaVapaatLaitteetTanaan.LaiteID
GO

```
Tämän näkymän avulla on toteutettu lomake `Uusi Lainauslomake`joka antaa ottaa lainaan vain vapaana olevia laitteita:
![image](https://github.com/user-attachments/assets/91266d8c-fe6d-467a-b8a9-eb3266e6d426)

