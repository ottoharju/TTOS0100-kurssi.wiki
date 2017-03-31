## Salasanan resetointi / vaihto
### Testitapaus ID: TT2
* Testitapauksen suunnittelija: Otto Harju
* Testitapauksen hyväksyjä: Otto Harju

### Testin kuvaus

* Resetoidaan käyttäjän salasana.

### Testin tavoite

* Salasanan resetointi toimii moitteettomasti.

### Alkutilanne

Aloitetaan testi kirjautumissivulta.

### Testin kulku

| Testikohta | Tavoite | |
| :-: | :-: | :-: |
| 1. Käyttäjä syöttää painaa kohdasta "Unohditko salasanasi?".| Palvelu ohjaa käyttäjän "Unoihtuiko salasana?" -sivulle. |
| 2. Palvelu ohjaa käyttäjän "Unoihtuiko salasana?" -sivulle. | |
| 3. Käyttäjä kirjoittaa sähköpostiosoitteensa sille varattuun kohtaan ja painaa kohdasta "Lähetä" | Palvelu lähettää käyttäjälle linkin salasanan resetointiin käyttäjän sähköpostiosoitteeseen. |
| 4. Palvelu lähettää käyttäjälle linkin salasanan resetointiin käyttäjän sähköpostiosoitteeseen. | |
| 5. Käyttäjä käy sähköpostinsa kautta vaihtamassa salasanansa palveluun. | Salasanan vaihto onnistui. |
| 6. Salasanan vaihto onnistui | |
| 7. Käyttäjä käyttää uutta salasanaansa kirjautuessaan palveluun. | Kirjautuminen uudella salasanalla onnistuu. |
| 8. Kirjautuminen onnnistuu | |


### Huomiot testin aikana
* Sähköpostiosoitteen täytyy olla sama millä käyttäjä on kirjautunut aikaisemminkin palveluun.

### Testin lopputilanne
* Palvelu on aloitussivulla.

### Testin tulos
Hyväksytty: Salasanan resetointi / vaihdos onnistuu.

Hylätty: Salasanan resetointi / vaihto epäonnistuu, eikä järjestelmä päästä käyttäjää sisään palveluun. 