---
name: suomi-kielentarkistus
description: Tarkista suomenkielisen markkinointi- ja käyttöliittymätekstin kielioppi ja muotoilu – lukusanojen taivutus, yhdyssanat, isot alkukirjaimet, valuutta-, päivämäärä- ja kellonaikamuodot, lainausmerkit ja viivat. Käytä ennen julkaisua tai kun pyydetään "oikolue", "tarkista kieli", "proofread" suomenkieliselle tekstille.
---

# Suomen kielen tarkistus markkinointi- ja UI-tekstille

Käy teksti läpi alla olevan listan mukaan. Raportoi jokainen virhe muodossa: **nykyinen → korjattu**, ja kerro sääntö yhdellä lauseella. Älä muuta sävyä tai sisältöä, ellei sitä pyydetä.

## 1. Lukusanan jälkeinen taivutus (yleisin virhe UI-teksteissä)

Kun lukusana (2 tai enemmän) on perusmuodossa, sitä seuraava substantiivi ja adjektiivi ovat **yksikön partitiivissa**.

- ✗ 100 sisältyviä osoitereitityksiä → ✓ **100 sisältyvää osoitereititystä**
- ✗ 3 uusia ominaisuuksia → ✓ **3 uutta ominaisuutta**
- ✗ 0 sisältyviä → ✓ **0 sisältyvää**, tai selkeämmin **"Ei sisälly"**
- Luvun 1 jälkeen nominatiivi: **1 auto**, **1 käyttäjä**.

Tämä virhe syntyy usein, kun käännös tai template-järjestelmä lisää luvun valmiin monikkotekstin eteen. Korjaa malli, ei vain yksittäistä riviä.

## 2. Yhdyssanat

- Kaksi substantiivia, jotka muodostavat käsitteen, kirjoitetaan yhteen: **asiakaspalvelu**, **hinnoittelusivu**, **kuukausitilaus**.
- Lyhenne + sana yhdysmerkillä: **AI-reititys**, **CSV-raportti**, **B2B-myynti**.
- Vierasperäinen nimi + sana: **Stripe-maksu**, **Google-haku**. Kaksiosaisessa nimessä välilyönti ja yhdysmerkki: **Driver AI -paketti**, **Google Analytics -raportti**.
- Vältä englannin tapaa erottaa sanat: ✗ "hinnoittelu sivu" → ✓ "hinnoittelusivu".

## 3. Isot alkukirjaimet

- Suomessa otsikoissa vain ensimmäinen sana isolla: ✗ "Valitse Arkeesi Sopiva Paketti" → ✓ "Valitse arkeesi sopiva paketti".
- Kuukaudet, viikonpäivät ja kielet pienellä: **joulukuu**, **maanantai**, **suomi**.
- Tuotenimet ja paketit kirjoitetaan niin kuin brändi ne määrittelee, mutta johdonmukaisesti.

## 4. Luvut ja yksiköt

| Asia | Oikein | Väärin |
|---|---|---|
| Hinta | 9,99 € | €9.99, 9.99€ |
| Desimaalit | 25,5 % | 25.5% |
| Prosentti | 25,5 % (välilyönti) | 25,5% |
| Tuhaterotin | 10 000 (välilyönti) | 10,000 / 10.000 |
| Päivämäärä | 3.12.2026 | 12/3/2026, 2026-12-03 (paitsi teknisissä kentissä) |
| Kellonaika | klo 17.00 tai 17:00 | 5 PM |
| Väli | 1–10 autoa (ajatusviiva) | 1-10 autoa |
| Kuukausi lyhenne | / kk | /mo |
| Kuutiometri | 32 m³ | 32m3 |

Prosentin ja €-merkin edessä välilyönti on kielitoimiston suositus. Valitse "€/kk" tai "€ / kk" ja pidä sama koko sivulla.

## 5. Välimerkit

- Suomalaiset lainausmerkit: **”teksti”** (sama merkki alussa ja lopussa). Englanninkielinen "..." kelpaa verkossa, mutta ole johdonmukainen.
- Ajatusviiva (–) välilyöntien kanssa sivulauseessa: "Palvelu yhdistää – nopeasti ja turvallisesti – ..."
- Ei huutomerkkejä joka lauseen perään.
- Pilkku sivulauseen eteen: "Valitse paketti, joka sopii arkeesi."

## 6. HTML ja ruudunlukija

- Jos otsikossa on rivinvaihto (`<br>`), varmista että sanojen välissä on välilyönti lähdekoodissa. Muuten ruudunlukija ja hakukone lukevat "Tyhjä tila eituota mitään" (pitäisi olla "ei tuota").
- `lang="fi"` html-elementissä, jotta ruudunlukija lausuu suomeksi.

## 7. Johdonmukaisuus

Listaa lopuksi termit, joita tekstissä käytetään eri tavoin (esim. "keikka" / "toimitus" / "kuljetus", "paketti" / "tilaus" / "plan") ja ehdota yksi termi kullekin käsitteelle.
