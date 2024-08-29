# Skriptaaminen

Tietokanta voidaan kokonaisuudessaan asentaa tuotantojärjestelmään skriptin avulla. Joskus taas halutaan lisätä (CREATE) poistaa (DROP) tai muuttaa (ALTER) yksittäisiä tietokantaobjekteja, kuten tauluja, indeksejä tai näkymiä. Niille tehdään usein objektikohtaiset skriptit. 

## Objektien skriptaaminen

SQL Server Management Studiossa skriptin luominen onnistuu hiiren 2-painikkeella valitsemalla script _objektityyppi_ as. Sivuvalikosta valitaan halutaanko luonti, poisto tai muutos tai niiden yhdistelmä. Valikossa ei kuitenkaan ole skriptiä, joka selvittäisi ensin onko objekti olemassa, ennen kuin se tekee haluton toiminnon. Objektin olemassa olon voi tarkistaa esim. seuraavilla tavoilla.

### Tietokannan olemassaolon selvittäminen

```tsql
-- Selvitetään onko tietokanta olemassa käyttämällä funktiota DB_ID
SELECT DB_ID('Laite3')
```
### Tietokantaobjektin olemassaolon selvittäminen

```tsql
-- Selvitetään tietokantaobjektin olemassaoloa funktiolla OBJECT_ID
SELECT OBJECT_ID('AktiivisetVaraukset')
```
Funktiolle annetaan parametriksi tietokantaobjektin nimi. Tarvittaessa nimeen voi lisätä skeman nimen