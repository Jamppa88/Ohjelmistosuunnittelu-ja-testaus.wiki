### Testitapaus ID  : TCID0001

  * Testitapauksen suunnittelija: Jani Kerttula
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Jani Kerttula - testitapaus luotu

### Testin kuvaus

Tarkista että kirjautuminen toimii AD-tunnuksilla, ja siihen kuluva aika ei ylitä 3s rajaa palvelun ollessa 80% kuormituksessa.

### Testin tavoite

Tarkistetaan, että palvelun kirjautumispalvelu toimii, eikä kuormitusaste ei vaikuta liiaksi kirjautumiseen käytettävään aikaan. 

### Linkit

  * Vaatimus: [VAA002](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)  
  * Ominaisuus: [Kirjautuminen AD-tunnuksilla](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-2)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Yritä kirjautua palveluun | Onnistuuko? |
| 2. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 3. Yritä kirjautua kuormituksen alla | |
| 3. Mittaa kirjaantumiseen kuluva aika | |
| 4. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

### Huomioitava testin aikana

 * *Huomioi:*  Kirjautumisen aikana näyttö ei välky
 * *Huomioi:*  Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

- Kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Ei pysty kirjautumaan
