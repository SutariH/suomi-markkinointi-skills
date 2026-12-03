---
name: suomi-markkinointiauditointi
description: Tee suomenkieliselle verkkosivulle, laskeutumissivulle tai hinnoittelusivulle markkinointiauditointi Suomen markkinan näkökulmasta. Käytä kun pyydetään "auditoi sivu", "markkina-auditointi", "miksi sivu ei konvertoi", "marketing audit" suomalaiselle sivulle. Kokoaa konversio-, hinnoittelu-, copy-, kieli- ja SEO-tarkistukset yhdeksi priorisoiduksi raportiksi.
---

# Suomalaisen sivun markkinointiauditointi

Tämä skill on kattoauditointi. Se käyttää muita tämän paketin skillejä linsseinä ja kokoaa havainnot yhdeksi raportiksi, jonka asiakas voi toteuttaa.

## Ennen kuin aloitat

Selvitä (kysy, jos et saa selville sivulta):

1. **Mikä sivu ja mikä sen tehtävä on?** Etusivu, laskeutumissivu, hinnoittelu, kassa. Yksi sivu = yksi päätehtävä.
2. **Kenelle?** Kuluttaja, yksinyrittäjä, pk-yritys, julkinen sektori. Tämä ratkaisee sävyn (sinuttelu/teitittely), ALV-esityksen ja maksutavat.
3. **Mistä liikenne tulee?** Haku, mainokset, suositukset, myyjän linkki. Jos dataa ei ole, kerro raportissa, että havainnot perustuvat sivun läpikäyntiin eivätkä mitattuun dataan.
4. **Mikä on tavoitetoiminto?** Rekisteröityminen, demovaraus, osto, yhteydenotto.

## Työjärjestys

1. Lue koko sivu ylhäältä alas niin kuin ensikertalainen kävijä. Kirjaa, mitä ymmärrät 5 sekunnissa ja mitä et.
2. Aja linssit tässä järjestyksessä:
   - `suomi-sivun-konversio` – rakenne, CTA:t, luottamus, kitka
   - `suomi-hinnoittelusivu` – jos sivulla on hintoja
   - `suomi-kaytettavyys-ja-design` – hierarkia, mobiili, nopeus, saavutettavuus
   - `suomi-copywriting` – viesti, arvolupaus, sävy
   - `suomi-kielentarkistus` – kielivirheet, muotoilu (luvut, valuutta, päivämäärät)
   - `suomi-seo` – jos sivun pitäisi löytyä hausta tai tekoälyhausta
   - `suomi-kasvu` – kasvusilmukka, aktivointi, ilmaisversio ja polku isompaan pakettiin
3. Jos käytössäsi on SEO-data (esim. Ahrefs, Search Console), hae vähintään orgaaninen liikenne ja avainsanat. Nolla orgaanista liikennettä on itsessään havainto.
4. **AI-näkyvyyden pikatesti**: kysy 3–5 asiakkaan kysymystä suomeksi ChatGPT:ltä, Perplexityltä tai Claudelta (esim. "mikä sovellus auttaa kuljettajaa löytämään lisäkeikkoja?"). Kirjaa, mainitaanko yritys ja ketkä mainitaan sen sijaan. Tarkista myös, näkyykö sivun teksti ilman JavaScriptiä.

## Priorisointi

Pisteytä jokainen havainto:

- **Vaikutus** (1–3): kuinka paljon se todennäköisesti vaikuttaa tavoitetoimintoon
- **Vaiva** (1–3): kuinka työläs korjaus on
- **Varmuus**: perustuuko havainto dataan vai arvioon

Nosta raportin alkuun kolme korjausta, joilla on suurin vaikutus suhteessa vaivaan. Kielivirheet ovat usein pieni vaiva ja yllättävän suuri vaikutus, koska suomalainen lukija huomaa ne heti ja ne syövät uskottavuutta.

## Raportin rakenne

```
# [Sivu] – markkinointiauditointi

Yhteenveto (3–5 lausetta): mikä sivu on, mikä toimii, mikä estää konversion.

## Kolme tärkeintä korjausta
1. ...
2. ...
3. ...

## Havainnot
### 1. [Otsikko]
Mitä nyt: (lainaa sivun teksti tarkasti)
Miksi se on ongelma: (kävijän näkökulmasta)
Korjaus: (konkreettinen ehdotus, valmis teksti jos mahdollista)
Vaikutus / vaiva: 3 / 1

## Rajaukset
Mitä ei tarkistettu ja millä datalla havainnot voisi varmistaa.
```

## Periaatteet

- Lainaa sivun teksti aina tarkasti. Epämääräinen "otsikko voisi olla parempi" ei auta ketään.
- Anna valmis korjausteksti suomeksi, älä pelkkää ohjetta.
- Älä kopioi amerikkalaisia SaaS-käytäntöjä sellaisenaan. Keinotekoinen kiire ("vain 2 paikkaa jäljellä!"), ylisanat ja tähtiarvostelut ilman lähdettä heikentävät luottamusta suomalaisessa B2B-ostossa. Katso `suomi-copywriting`.
- Erottele, mikä on varma virhe (esim. kielioppi, puuttuva ALV-tieto kuluttajahinnasta) ja mikä on näkemys (esim. pakettien nimeäminen).
