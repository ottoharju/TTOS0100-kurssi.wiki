# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Asiakasprofiilit)
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Tilaaja (Karo Saharinen) on ilmoittanut haluavansa järjestelmäkokonaisuuden, joka toimii opinnäytetyön arvostelutyökaluna.



### Palvelukuvaus

Tämä järjestelmä toimii netissä ja on opiskelijan ja muiden toimihenkilöiden käytettävissä helposti.
Opiskelija ilmoittaa järjestelmään ehdotuksen opinnäytetyöstään, johon koulutusvastaava reagoi joko hyväksymällä 
tai hylkäämällä aiheen. Tämä toistuu kunnes opiskelijan ehdotus menee läpi koulutusvastaavan puolesta, jolloin järjestelmä lähettää opinnäytetyön aiheen eteenpäin kahdelle ohjaajalle, joista pääohjaaja käy läpi ja antaa vinkkejä 
opiskelijan työhön, joka tarkoittaa opiskelijan ja 1. ohjaajan yhteistyötä lähes lopulliseen opinnäytetyön valmistumiseen asti. Tässä vaiheessa 2. ohjaaja lukee työn läpi ja antaa omat korjausehdotuksensa, joiden perusteella opiskelija hioo opinnäytetyönsä niin täydelliseksi, että sen voi lähettää arvioitavaksi. Järjestelmä lähettää linkin jokaiselle arvioijalle, jotka arvioivat työn täyttämällän järjestelmän lomakkeen, jonka jälkeen järjestelmä lähettää lopullisen arvioinnin eteenpäin.


### Vaatimusmäärittelytyön tilaaja

 Karo Saharinen

### Vaatimusmäärittelyn toimittaja

 Otto Harju

## Asiakastarina

Opiskelija Ossi on valmis palauttamaan opinnäytetyönsä arvioitavaksi, joten hän kirjautuu opinnäytetyön arviointityökalu -palveluun. Ossi kirjautuu sisään palveluun omilla opiskelijatunnuksillaan ja valitsee "Palauta opinnäytetyö". Palvelu tarjoaa Ossille mahdollisuuden palauttaa työnsä pilvipalvelusta tai paikalliselta asemalta. Tämän jälkeen palvelu lataa työn palvelimelle, jonka jälkeen Ossi tekee itse-arvion työstään. Ossi palauttaa itse-arvionsa. Ossin työ on nyt ladattu palvelimelle, josta arvioijat pääsevät sen lukemaan ja arvostelemaan.

## Sidosryhmät ja asiakasprofiilit


![](https://i.imgur.com/P3rNawC.png)

### [Asiakasprofiilit](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Asiakasprofiilit)






## Asiakaspolku

![](https://github.com/ottoharju/TTOS0100-kurssi/blob/master/asiakaspolku.jpg)

## Tarttumapintakuvaus

![](https://github.com/ottoharju/TTOS0100-kurssi/blob/master/Näyttökuva%202017-03-31%20kello%2017.29.00.png)



## Yleiset käyttötapaukset


![](https://github.com/ottoharju/TTOS0100-kurssi/blob/master/kauttotapaukset.png)


[Käyttötapaus 1](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Käyttötapaus-1)

[Käyttötapaus 2](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Käyttötapaus-2)


 ## Palveluun liittyvät toiminnalliset vaatimukset



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GEN01 | Palvelun täytyy toimia englannin ja ruotsin kielellä | Ominaisuudet | Otto Harju | 
| GEN02 | Palveluun kirjaudutaan koulun antamilla tunnuksilla | Ominaisuudet | Otto Harju | 
| GEN03 | Opiskelija voi vaihtaa salasanansa palvelussa | Ominaisuudet | Otto Harju |  
| GEN04 | Koulutusvastaava / työntilaaja voi tarkastella keskeneräistä työtä palvelussa | Ominaisuudet | Otto Harju | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| NOF001 | Palvelun tulee tukea mobiililaitteita | Muut vaatimukset | Otto Harju | 
| NOF002 | Samat ominaisuudet tulee olla myös mobiililaitteita käytettäessä kuin tietokoneellakin | Muut vaatimukset | Otto Harju | 
| NOF003 | Suosituimpien selaimien tuki | Muut vaatimukset | Otto Harju | 


### Suorituskyky



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| PE001 | Palvelun tulee kestää vähintään 100 opinnäytetyön lataus samalla hetkellä  | Suorituskyky | Otto Harju | 
| PE002 | Palvelun tulee tukea vähintään 200 samanaikaista käyttäjää | Suorituskyky | Otto Harju | 

### Luotettavuus



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelun käyttö vain sisäänkirjautumisella | Luotettavuus | Otto Harju | 
| REQ002 | Varmuuskopiointi koulun palvelimelle säännöllisin väliajoin, esim, viikoittain. | Luotettavuus | Otto Harju | 


### Tietoturva



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| IS001 | HTTPS -tuki | Tietoturva | Otto Harju | 
| IS002 | 5. kirjautumisyritystä, jonka jälkeen varmistettava oikeellisuus s-postilla | Tietoturva | Otto Harju | 
 

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Verkkosivuston skaalautuvuus | Käytettävyys | Otto Harju | 
| REQ002 | Sivuston värit käyttäjäystävälliset ja neutraalit | Käytettävyys | Otto Harju | 
| REQ003 | Palvelua päivitetään/huolletaan säännöllisesti | Käytettävyys | Otto Harju | 
 


## Palvelu MockUp-prototyyppi

![](https://github.com/ottoharju/TTOS0100-kurssi/blob/master/mockup.png)

* [Linkki prototyyppiin](https://www.fluidui.com/editor/live/preview/p_5MFIr4WTGVdV6Hm2B7xrTJ0Q9JTPovez.1490971967806)



## Tärkeimmät tunnistetut ominaisuudet



| Ominaisuus | Prioriteetti | |
| :-: | :-: | :-: |
| [Kielen vaihto](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Ominaisuus-1) | Korkea | |
| [Salasanan resetointi](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Ominaisuus-2) | Korkea | |
| [Arvioinnin valmistumisen ilmoitus](https://github.com/ottoharju/TTOS0100-kurssi/wiki/Ominaisuus-3) | Korkea | |





## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )



# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio




# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 