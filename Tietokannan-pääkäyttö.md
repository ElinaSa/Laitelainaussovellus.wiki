# Työaseman pääkäyttö
Kaikissa Windows-koneissa on paikallinen pääkäyttäjätunnus. Oletuksena se on `Administrator`. Koulun asennuksissa se on `adm`. Jos tietokone on liitetty toimialueeseen (domain), käytetään oletuksen toimialueen käyttäjätunnuksia. Paikallisen pääkäyttäjätunnuksen käyttäminen edellyttää kirjautumista pelkästään paikalliseen koneeseen. Tällöin käyttäjätunnus kirjoitetaan:

1. `A251-00\adm`
tai
2. `adm@a251-00.starasoft.intra`

Kun SQL Server asennetaan (kouluympäristössä), pitää muistaa:

* Valitse seka-autentikaatio (mixed mode) *(muuten on vain oletuksena oleva Microsoft-autentikaatio)*
* Antaa sa-tunnukselle salasana *(SQL Serverin autentikaatio)*
* Lisätä oma käyttäjätunnus SQL Server pääkäyttäjäksi
* Lisätä paikallinen pääkäyttäjätunnus pääkäyttäjäksi
* Lisätä toimialueen adm-tunnus pääkäyttäjäksi