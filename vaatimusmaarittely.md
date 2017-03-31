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

Ohjaaja 1
Ohjaajalle tulee sähköpostia koulutusvastaavalta, jossa ilmoitetaan ohjaajan tarve opinnäytetyön ohjaajaksi. Viestin ohessa löytyy lisätietoa esimerkiksi siitä kenen opinnäytetyötä ohjataan ja opinnäytetyön aihe.

## Sidosryhmät ja asiakasprofiilit


![](https://i.imgur.com/P3rNawC.png)

## Profiilit(https://github.com/ottoharju/TTOS0100-kurssi/wiki/Asiakasprofiilit)






## Asiakaspolku

![](https://github.com/ottoharju/TTOS0100-kurssi/blob/master/asiakaspolku.jpg)


## Palveluun liittyvät toiminnalliset vaatimukset



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GEN01 | Palvelun täytyy toimia englannin ja ruotsin kielellä | Ominaisuudet | Otto Harju | 
| GEN02 | Palveluun kirjaudutaan koulun antamilla tunnuksilla | Ominaisuudet | Otto Harju | 
| GEN03 | Opiskelija voi vaihtaa salasanansa palvelussa | Ominaisuudet | Otto Harju |  
| GEN04 | Koulutusvastaava / työntilaaja voi tarkastella keskeneräistä työtä palvelussa | Ominaisuudet | Otto Harju | 



## Yleiset käyttötapaukset (General Use Cases)





 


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
| REQ002 | Sivuston värit käyttäjäystävälliset ja neutraalit | Käytettävyys | Kuka vastaa | 
| REQ003 | Palvelua päivitetään/huolletaan säännöllisesti | Käytettävyys | Kuka vastaa | 
 


## Palvelu MockUp-prototyyppi






## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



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

