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

:bulb: NULL-arvot, suurempi tai yhtäsuuri, joukko-opillinen erotus (EXCEPT)