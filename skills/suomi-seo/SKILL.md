---
name: suomi-seo
description: Suomenkielisen sivuston hakukone- ja tekoälyhakunäkyvyyden arviointi ja suunnittelu – taivutusmuodot ja yhdyssanat avainsanatutkimuksessa, paikallishaku, metatiedot ja AI-hakujen (ChatGPT, Perplexity, Google AI) näkyvyys. Käytä kun pyydetään "SEO-auditointi", "avainsanat suomeksi", "miksi emme näy Googlessa", "AI-näkyvyys" suomalaiselle sivustolle.
---

# Suomenkielinen SEO ja AI-hakunäkyvyys

## 1. Selvitä ensin, kuuluuko sivun näkyä haussa

- Sovelluksen alidomain (app., appi., portal.) on usein tarkoituskin pitää poissa hausta. Auditoi silloin markkinointisivusto.
- Tarkista `robots.txt`, `noindex` ja kanoninen osoite ennen kuin teet sisältösuosituksia.
- Jos käytössä on SEO-työkalu (Ahrefs, Semrush, Search Console), hae orgaaniset avainsanat ja liikenne Suomesta. Nolla on lähtötaso, ei häpeä, mutta se pitää kertoa.

## 2. Avainsanatutkimus suomeksi

Suomi taivutetaan ja yhdistetään, joten yksi käsite hajoaa moneksi hakusanaksi:

- **Perusmuoto vs. taivutettu**: "kuljetus Tampere", "kuljetus Tampereelle", "kuljetuspalvelu Tampereella". Tarkista hakuvolyymi useammalle muodolle. Työkalut näyttävät ne erillisinä avainsanoina.
- **Yhdyssana vs. erillinen**: "muuttokuljetus" vs. "muutto kuljetus". Ihmiset kirjoittavat molempia.
- **Puhekieli ja synonyymit**: "keikka", "kuski", "pakettiauto", "kuormatila". Hae sanoilla, joita asiakas oikeasti käyttää.
- **Pienet volyymit ovat normaaleja.** Suomessa 50 hakua kuukaudessa voi olla arvokas B2B-avainsana. Älä hylkää sanaa vain volyymin perusteella.
- Ruotsinkieliset haut: jos kohderyhmässä on suomenruotsalaisia tai rannikkoalue, tarkista myös ruotsinkieliset hakusanat.

## 3. Sivukohtainen tarkistus

- `title` (noin 50–60 merkkiä): pääavainsana alkuun, brändi loppuun. Suomen pitkät sanat vievät tilaa nopeasti.
- `meta description`: hyöty + toimintakehotus, noin 140–155 merkkiä.
- Yksi `h1`, joka vastaa hakuaikomukseen.
- `lang="fi"` ja tarvittaessa `hreflang` kieliversioille (fi, sv, en).
- Kieliversioilla omat URL-osoitteet. Pelkällä JavaScript-kielivalitsimella vaihtuva sisältö ei näy hakukoneelle eri kielinä.

## 4. Paikallishaku

- Google-yritysprofiili ajan tasalle: kategoria, palvelualueet, aukiolo, kuvat.
- Yhtenäiset yritystiedot (nimi, osoite, puhelin) omalla sivulla ja suomalaisissa hakemistoissa.
- Kaupunkisivut vain, jos niillä on oikeaa paikallista sisältöä. Pelkillä kaupungin nimillä monistetut sivut eivät auta.

## 5. AI-hakunäkyvyys (AI SEO / GEO)

Yhä useampi ostaja kysyy suositusta ChatGPT:ltä, Perplexityltä, Claudelta tai Googlen AI-vastauksista ennen kuin vierailee yhdelläkään sivulla. Suomenkielistä lähdesisältöä on vähän, joten tekoäly vastaa suomenkielisiin kysymyksiin usein englanninkielisistä tai kansainvälisistä lähteistä. Pienelle suomalaiselle toimijalle tämä on harvinainen tilaisuus päästä vastaukseen ennen isoja kilpailijoita.

**Tekninen pohja**
- **Sisältö HTML:ssä, ei vain JavaScriptissä.** Monet AI-crawlerit eivät suorita JavaScriptiä. Jos sivu on SPA ja teksti ladataan selaimessa, tekoäly voi nähdä tyhjän sivun. Käytä palvelinpuolen renderöintiä tai staattista HTML:ää markkinointisivuille.
- **robots.txt**: päätä tietoisesti, mitkä AI-botit päästetään sisään (esim. OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended). Hakuun liittyvien bottien estäminen poistaa sivun AI-vastauksista.
- **Rakenteinen data**: Organization (nimi, Y-tunnus, logo, yhteystiedot), Product/SoftwareApplication (hinta, valuutta EUR), FAQPage. Se auttaa sekä Googlea että tekoälyjä tunnistamaan, mikä yritys ja tuote on.
- **Bing**: osa AI-hauista hyödyntää Bingin hakuindeksiä. Lisää sivusto Bing Webmaster Toolsiin, se on nopea tehdä.

**Lainattava sisältö**
- Kirjoita lyhyitä, itsenäisiä vastauksia oikeisiin kysymyksiin: kysymys väliotsikoksi, vastaus ensimmäiseen lauseeseen. ("Paljonko maksaa pakettiauton kuljetus Helsingistä Tampereelle?")
- Konkreettiset luvut, hinnat, päivämäärät ja vertailut. Tekoäly lainaa mieluummin tarkkaa kuin yleistä.
- Hinnat ja paketit näkyviin HTML-tekstinä. "Pyydä tarjous" ilman hintahaarukkaa jättää vastauksen kilpailijalle.
- Vertailusivut ("X vs. Y", "parhaat kuljetusalustat Suomessa") ovat tyypillisiä AI-vastausten lähteitä. Tee rehellinen vertailu itse ennen kuin joku muu tekee sen.

**Entiteetti ja maininnat**
- Sama nimi, kuvaus ja kategoria kaikkialla: oma sivu, LinkedIn, Google-yritysprofiili, Finder/Fonecta, sovelluskaupat. Ristiriitaiset kuvaukset hämmentävät tekoälyä.
- Jos tuotenimi ja yhtiön nimi poikkeavat, kerro yhteys selvästi (esim. "Reittiappi on Esimerkki Oy:n palvelu").
- Kolmansien osapuolten maininnat painavat: suomalaiset mediat, alan yhdistykset, podcastit, vertailusivut, asiakkaiden blogit. AI-vastaukset nojaavat niihin enemmän kuin yrityksen omaan sivuun.

**Mittaaminen**
- Listaa 10–20 kysymystä, joita asiakkaat oikeasti kysyisivät, suomeksi ja tarvittaessa englanniksi.
- Kysy ne ChatGPT:ltä, Perplexityltä, Claudelta ja Googlen AI-vastauksista. Kirjaa: mainitaanko brändi, missä järjestyksessä, mitkä kilpailijat ja mitkä lähteet näkyvät.
- Toista kuukausittain. Seurantaan sopivat myös työkalut kuten Ahrefs Brand Radar tai Peec AI.

## 6. Raportointi

Anna tulokset `suomi-markkinointiauditointi`-skillin muodossa. Erottele selvästi tekniset esteet (indeksointi, kieliversiot), sisältöaukot ja auktoriteetti (linkit, maininnat).
