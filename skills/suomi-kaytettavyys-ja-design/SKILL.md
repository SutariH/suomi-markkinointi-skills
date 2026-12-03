---
name: suomi-kaytettavyys-ja-design
description: Arvioi suomenkielisen sivun tai sovelluksen käytettävyys, visuaalinen hierarkia, mobiilikokemus, nopeus ja saavutettavuus (myös EU:n esteettömyysvaatimukset). Käytä kun pyydetään "käytettävyys", "UX-arvio", "design-arvio", "saavutettavuus", "toimiiko mobiilissa", "usability" tai osana markkinointiauditointia.
---

# Käytettävyys ja design suomalaiselle sivulle

Hyvä design markkinointisivulla tarkoittaa, että kävijä ymmärtää ja toimii ilman ajattelua. Kaunis sivu, jossa pää-CTA hukkuu, on huono sivu.

## 1. Visuaalinen hierarkia

- **Yksi asia kerrallaan.** Jokaisessa näkymässä yksi selvä pääelementti ja yksi pää-CTA. Jos kaikki napit ovat samaa väriä ja kokoa, mikään ei erotu.
- **Korostusväri vain toiminnoille.** Jos brändin oranssi on sekä navigaatiossa, otsikoissa että napeissa, se ei enää ohjaa katsetta. Varaa vahvin väri pää-CTA:lle.
- **Silmä kulkee ylhäältä alas, vasemmalta oikealle.** Tärkein viesti ylös vasemmalle, toissijainen sisältö (lisämyynti, kauppa, kampanjat) alemmas.
- **Tyhjä tila on työkalu.** Suomalainen yleisö arvostaa yleensä selkeää, rauhallista ja vähäeleistä ilmettä. Täyteen ahdettu sivu näyttää halvalta ja epävarmalta.

## 2. Luettavuus

- Leipäteksti vähintään 16 px, rivinpituus noin 50–75 merkkiä.
- Suomen pitkät yhdyssanat: testaa otsikot kapealla näytöllä. Iso otsikko voi katketa keskeltä sanaa. Käytä `hyphens: auto` ja `lang="fi"` tai `&shy;`-tavutusvihjettä.
- Lyhyet kappaleet, väliotsikot, listat vain kun sisältö on oikeasti lista.
- Kontrasti WCAG AA -tasolla: teksti 4.5:1, isot otsikot 3:1. Oranssi valkoisella tai beigellä jää usein alle rajan.

## 3. Mobiili ensin

Tarkista sivu ensin puhelimella, ei pöytäkoneella:
- Näkyykö arvolupaus ja pää-CTA ilman vierittämistä?
- Ovatko napit vähintään noin 44 × 44 px ja tarpeeksi kaukana toisistaan?
- Peittääkö evästebanneri, chat-kupla tai kiinteä navigaatio sisältöä?
- Toimiiko hintataulukko mobiilissa, vai pitääkö vierittää sivuttain? 4–5 pakettia rinnakkain ei mahdu: käytä pinottuja kortteja ja välilehtiä.
- Kenttätyypit oikein: `type="tel"`, `type="email"`, `inputmode="numeric"`, jotta oikea näppäimistö aukeaa.

## 4. Käytettävyyden perussäännöt

Nielsenin heuristiikoista nämä löytävät markkinointisivuilta eniten ongelmia:
- **Näytä, missä ollaan**: käyttäjä tietää, onko hän markkinointisivulla, kirjautunut vai maksamassa.
- **Puhu käyttäjän kieltä**: ei sisäisiä termejä ("ylläpidon asetukset", "Platform-keikat" ilman selitystä).
- **Johdonmukaisuus**: sama asia samalla nimellä ja samalla näköisellä elementillä koko sivustolla.
- **Virheiden ehkäisy ja selkeät virheilmoitukset suomeksi**: "Tarkista sähköpostiosoite", ei "Invalid input".
- **Tunnistaminen ennen muistamista**: näytä vaihtoehdot, älä pakota muistamaan edellisen sivun tietoja.

## 5. Nopeus

- Core Web Vitals -tavoitteet: LCP alle 2,5 s, INP alle 200 ms, CLS alle 0,1. Tarkista PageSpeed Insightsilla mobiilitilassa.
- Isot hero-kuvat ja videot WebP/AVIF-muotoon ja oikean kokoisina.
- Sovellusmaiset SPA-sivut: markkinointisisällön pitäisi näkyä ilman JavaScriptiä. Se nopeuttaa sivua ja auttaa hakua ja AI-hakua (katso `suomi-seo`).

## 6. Saavutettavuus ja EU:n esteettömyysvaatimukset

- EU:n esteettömyysdirektiiviin perustuvat vaatimukset koskevat Suomessa 28.6.2025 alkaen myös monia yksityisiä digipalveluja, esimerkiksi verkkokauppoja, pankkipalveluja ja lipunmyyntiä. Mikroyrityksiä koskee palveluissa poikkeus. Tarkista, koskeeko vaatimus asiakasta, lähteestä saavutettavuusvaatimukset.fi (Traficom), älä arvaa.
- Vaatimuksista riippumatta perustaso kannattaa aina: se parantaa konversiota kaikilla.
- Pikatarkistus:
  - `lang="fi"` ja oikeat otsikkotasot (yksi h1, sitten h2, h3)
  - kuvilla alt-tekstit, koristekuvilla tyhjä alt
  - napit ja linkit toimivat näppäimistöllä, ja fokus näkyy
  - lomakekentillä näkyvät otsikot (ei pelkkä placeholder)
  - ei tekstiä, joka liimautuu yhteen rivinvaihdon takia ruudunlukijassa

## 7. Testaa oikeilla ihmisillä

- **5 sekunnin testi**: näytä ensimmäinen näkymä 5 sekunnin ajan ja kysy, mikä tuote on ja kenelle.
- **5 käyttäjän testi**: anna tehtävä ("valitse sopiva paketti ja siirry maksamaan") ja seuraa hiljaa. Viisi testaajaa löytää suurimmat ongelmat.
- **Istuntotallenteet ja klikkikartat**: esim. Microsoft Clarity on maksuton. Etsi raivoklikkauksia ja kohtia, joissa vierittäminen loppuu.
- Testaajiksi oikean kohderyhmän ihmisiä, ei kollegoita.

## Tulos

Raportoi `suomi-markkinointiauditointi`-skillin muodossa. Liitä havaintoon kuvakaappaus tai tarkka sijainti ("hinnoittelu, mobiili, 3. kortti"), ja erottele lakisääteiset saavutettavuuspuutteet muista suosituksista.
