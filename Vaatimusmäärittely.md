# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelun prototyyppi](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelun-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#testauksen-vaatimukset-testing-requirements)


## Johdatus

Toimeksiantona on tehdä vaatimusmäärittely opinnäytetyön arvionti työkalulle, jolla helpottaisi ja selkeyttäisi opinnäytetyön arviontia kaikille sidosryhmille. Tehdään harjoitustyönä kurssille TTOS0100: Ohjelmistosuunnittelu ja testaus.


### Palvelukuvaus

Työkalun tarkoituksena on suoraviivaistaa ja helpottaa opinnäytetyön arviontia. Palvelu toimii Internetissä, jossa on selkeät kuvaukset eri arvosanaperusteista, että kaikki osapuolet pystyvät arvioimaan selkeästi työn. Arvioinnin alussa osapuolet saavat sähköpostissa linkin uniikkille arviontisivulle, joka tietää kuka tekee arvion. Kaikki arviot saatuaan palvelu ilmoittaa, että työ on valmis loppuarviointiin.

### Vaatimusmäärittelytyön tilaaja

* Karo Saharinen, lehtori, Senior Lecturer
* IT-Instituutti, JAMK
* karo.saharinen@jamk.fi

### Vaatimusmäärittelyn toimittaja

* Jani Kerttula, opiskelija
* Opiskelijanumero K8958
* Jyväskylän Ammattikorkeakoulu
* K8958@student.jamk.fi

## Asiakastarina

Opiskelujaan viimeistelevä opiskelija Olli saa tehtyä opinnäytetyönsä, ja aloittaa viimeisen prosessin siinä: arvioinnin.
Hänellä on 2 määrättyä opinnäytetyön ohjaajaa, ja hän on myös pyytänyt ystäväänsä Eveliinaa arvioimaan hänen työnsä.
Työnsä hän teki Sonera Oyj:lle verkkoratkaisumalleista, ja nyt olisi aika aloittaa arviointi.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Ensimmäisenä on itse ONT:n tekijä, joka on opiskelija JAMKissa. Myös vertaisarvoija on opiskelija. Palvelu on pääsääntöisesti käytössä 1. ja 2. ohjaajalla.. Arviointi pyyntö lähtee myös työn tilaajalle. Lopuksi työkalua käyttää ONT-käsittelylautakunta. On myös mahdollisuus pahantekijälle, kutsukaamme häntä vääräuskoiseksi.

| Sidosryhmä/Asiakasprofiili | Tehtävä | Muuta |
|:---------------------------|---------|------:|
| [Opiskelija Olli](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#1-opiskelija-olli) | Opinnäytetyön tekijä | kova tekijä |
| [Opiskelija Eveliina](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#vertaisarvioija-eveliina) | Vertaisarvioija | opiskelija itsekin |
| [KV Keskinen](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#koulutusvastaava) | Koulutusvastaava/ Opinnäytetyön hyväksyjä | |
| [1. Ohjaaja Mattinen](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#1-ohjaaja) | Arvioija/Avustaja | |
| [2. Ohjaaja Veronica](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#2-ohjaaja) | Arvioija/Riippakivi | |
| [Tilaaja Askola](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#tilaaja) | Työn tilaaja | Haluaa tuloksia! |
| [Käsittelylautakunta](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#k%C3%A4sittelylautakunta) | Päättää ONT:n arvosanan | |
| [Vääräuskoinen](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiilit#v%C3%A4%C3%A4r%C3%A4uskoinen) | Haittaa hommia | Ei pidelty tarpeeksi lapsena |


## Sidosryhmäkuva (Stakeholder map)

![Sidosryhmät](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/blob/master/Sidosryhm%C3%A4t.png)


## Asiakaspolku (Customer Journey)

Alla oleva kuvaus kuvaa järjestelmän toimintaa.

![](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/blob/master/Asiakaspolku.png)



## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

| Id | Vaatimuksen kuvaus | Kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| VAA001| Järjestelmä lähettää osapuolille automaattisesti kutsun arvioon | Toiminnallinen | |
| VAA002| Oppilaitoksen osapuolet voivat kirjautua tunnuksillaan palveluun | Toiminnallinen | |
| VAA003| Oppilaitoksen ulkopuoliset osapuolet saavat uniikin linkin sähköpostiin, josta pystyvät arvioimaan | Toiminnallinen | |
| VAA004| Järjestelmä ilmoittaa sähköpostilla vastaaville, että arviot ovat saatu | Toiminnallinen | |
| VAA005| Sivuilta löytyy linkki ONT:n pdf-tiedostoon | Toiminnallinen | |
| VAA006| Järjestelmä lähettää viikon välein muistutuksen, jos arviontia ei ole tehty | Toiminnallinen | |
| VAA101| Järjestelmä toimii yleisimmissä Internet-selaimissa (Chrome, Firefox, IE, Opera) | Ei-toiminnallinen | |
| VAA102| Internet-sivujen pitää latautua alle 5 sekunnin vähintään 2MB/s yhteyksillä | Ei-toiminnallinen | |
| VAA103| Järjestelmä on suojattu yleisimmiltä tietoturvahyökkäyksiltä | Ei-toiminnallinen | |
| VAA104| Järjestelmä kestää yli 10000 käyttäjää samanaikaisesti | Ei-toiminnallinen | |
| VAA105| Käyttöliittymä on selkeä ja helppokäyttöinen | Ei-toiminnallinen | |
| VAA106| Uniikit linkit vaatimuksesta VAA003 poistuvat käytöstä käytön jälkeen | Ei-toiminnallinen | |
| VAA107| Verkkosivut toimivat mobiililaitteilla | Ei-toiminnallinen | |
| VAA108| Verkkosivut skaalautuvat näytön tarkkuuden/koon mukaan | Ei-toiminnallinen | |
| VAA109| Arviointisivulla arviointiperusteet ovat selkeästi luettavissa | Ei-toiminnallinen | |
| VAA110| Sivut toimivat HTTPS-suojauksella | Ei-toiminnallinen | |



## Yleiset käyttötapaukset (General Use Cases)

Olli antaa viimeisimmän version opinnäytetyöstään 1. ohjaajalle, joka toteaa, että työ on valmis arvioitavaksi. Seuraavaksi kerätään lista henkilöistä ja heidän sähköpostiosoitteistaan, joiden tarvitsee arvioida työ. Alla oleva kuvaus pätee kaikkiin oppilaitoksen osapuoliin.

![](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/blob/master/UseCase_Opiskelija.png)

Tilaajan osalla homma toimii hiukan eri tavalla, koska tilaajalle ei mitä todennäköisimmin ole AD-tunnuksia oppilaitoksen järjestelmään. Tilaaja saa kutsun arviointiin, jossa aluksi kysytään perustietoja arvioijasta kirjautumisen sijaan: nimi, yritys, työnimike, puhelinnumero ja sähköposti uudestaan. Tämän jälkeen tilaaja pääsee samaan ruutuun kuin muutkin, eli itse arviontiin, josta löytyy myös linkki opinnäytetyöhön.

![](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/blob/master/UseCase_Tilaaja.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

Toiminnallisesti palvelu pidetään hyvin yksinkertaisena, muttta tärkeimmät puolet ovat arviontikutsujen automaattinen lähettäminen, ilmoittaminen kun arvioinnit ovat tehty ja kirjautumisen sisällyttäminen. Myös olennaisena osana on linkki pdf-muotoiseen opinnäytetyöhön, että sen voi tarvittaessa lukea uudestaan tai ensimmäistä kertaa ilman, että tarvitsee lähteä etsimään kopiota.


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

Alle listataan aiheittain ajatuksia ei-toiminnallisista vaatimuksista.

### Suorituskyky? (Performance)

Koska palvelun on tarkoitus olla yksinkertainen, suoraviivainen ja helposti käytettävä, järjestelmän suorituskyky pitäisi olla myös ensiluokkainen. Järjestelmän pitää pystyä käsittelemään ainakin 10000 käyttäjää samanaikaisesti, jottei se kaadu rasituksen alla. Sivujen tarvitsee myös latautua nopeasti, mutta sen ei pitäisi olla ongelma näin kevyeltä ratkaisulta.

### Luotettavuus?

Luotettavuus pohjautuu aluksi kerättyyn sähköpostilistaan, jotta varsinkin tilaajalle saadaan lähetettyä linkki luotettavasti. Kirjautuminen omilla opiskelija/henkilökuntatunnuksilla estää väärinkäytön heidän osaltaan, mutta luotettavuuden tukemiseksi tilaajan kohdalta on tarpeellista saada jotain olennaisia perustietoja, että tarvittaessa voidaan vahvistaa henkilö oikeaksi.


### Tietoturva?

Järjestelmä on tarpeellista suojata ulkopuolisilta hyökkäyksiltä, koska käsittelyssä on henkilötietoja ja kirjautumistietoja muihinkin järjestelmiin. Muuten pidetään sivusto suojattuna, samaan tapaan kuin verkkokauppa esimerkiksi.


### Käytettävyys

Käytettävyys esittää pääosaa järjestelmessä, eli kaikki turha on karsittu pois, ja linkit, arviontiperusteet ja yleinen käytettävyys on selkeää ja helppoa.


## Palvelun MockUp-prototyyppi

[![](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/blob/master/Proto_kuva.PNG)](http://ninjamock.com/s/T549H)

[Linkki prototyyppiin](http://ninjamock.com/s/T549H)



## Tärkeimmät tunnistetut ominaisuudet (Features)

* [Selkeys ja helppokäyttöisyys](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-1)
* [Kirjautuminen AD-tunnuksilla](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-2)
* [Linkki pdf-muotoiseen opinnäytetyöhön](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-3)

# Testauksen vaatimukset (Testing requirements)

## Testitapaukset

* [Testitapaus 1, kirjautumisen testaus](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-1)
* [Testitapaus 2, pdf-linkin toimivuus](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-2)
* [Testitapaus 3, arvioinnin testaus](https://github.com/Jamppa88/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-3)






