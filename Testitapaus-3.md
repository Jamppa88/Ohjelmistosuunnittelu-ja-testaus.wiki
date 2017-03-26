### Testitapaus ID  : TCID0003

  * Testitapauksen suunnittelija: Jani Kerttula
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Jani Kerttula - testitapaus luotu

### Testin kuvaus

Testaa että palvelun arviointiosuus toimii sujuvasti, ja laskee kokonaisarvosanan onnistuneesti.

### Testin tavoite

Tarkistetaan, että palvelun toiminta on virheetön, ja loppulähetys antaa kokonaisarvosanat oikein.



### Linkit

  * Vaatimus: [VAA004](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)    

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, mock-arvioijat tehtynä, laskukaavat hallinnassa

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun eri käyttäjillä

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu sisään |  |
| 2. Tee arvio | Toimiiko kokonaisarvosanan lasku oikein? |
| 3. Lähetä arvio eteenpäin |  |
| 4. Tarkista saapuiko arviointi järjestelmään |  |

Lopuksi tarkasta loppulähetys, kun kaikki arviot ovat tehtynä, onko virheitä?


### Huomioitava testin aikana

 * *Huomioi:* Jos näkyy jotain sellaista, minkä ei ole tarkoitus olla järjestelmässä tai jotain puuttuu, lisää kommentteihin

### Testin lopputilanne (End-State)

 - Jokainen arviointi tehty onnistuneesti, ja edelleenlähetys lopputuloksesta lähtenyt


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kaikki toimii moitteettomasti

FAIL Jokin ei toimi
