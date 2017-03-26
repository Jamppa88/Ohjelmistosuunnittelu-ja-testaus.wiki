### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Jani Kerttula
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Jani Kerttula - testitapaus luotu

### Testin kuvaus

Tarkista että linkki, joka johtaa pdf-muotoiseen opinnäytetyöhön toimii.



### Testin tavoite

Tarkistetaan, että palvelun käytössä on toimiva linkki pdf-muotoiseen opinnäytetyöhön, joka on syötetty palveluun käyttöä aloittaessa.


### Linkit

  * Vaatimus: [VAA005](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)  
  * Ominaisuus: [Linkki pdf-muotoiseen opinnäytetyöhön](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-3)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, palvelun testikäyttö aloitettu, syötetty mock-opinnäytetyö.

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Syötä mock-opinnäytetyö palveluun | Tulee kutsu arviointii halutuille henkilöille |
| 2. Kirjaudu sisään palveluun linkin kautta | Arviointisivu avautuu |
| 3. Klikkaa automaattisesti generoitua linkkiä ONT:hen | Avautuuko, onko oikea pdf? |


### Huomioitava testin aikana

 * *Huomioi:* Tarvitset tunnukset palveluun, joko proton ajaksi tai varsinaiset käytössä
 * *Huomioi:* Löytyykö linkki helposti?

### Testin lopputilanne (End-State)

 - Linkki löytyy, ja sisällä on oikea ONT


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Linkki löytyy, ja sisällä on oikea ONT

FAIL Jompikumpi ylempi ei toteudu

