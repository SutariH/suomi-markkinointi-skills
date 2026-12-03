---
name: suomi-hinnoittelusivu
description: Arvioi tai suunnittele suomalaisen SaaS- tai palveluyrityksen hinnoittelusivu ja pakettirakenne – ALV-esitys, pakettien porrastus, ankkurointi, ylitysmaksut ja hintojen muotoilu. Käytä kun pyydetään "hinnoittelusivu", "paketit", "pricing page", "mitä hinnoittelusta pitäisi muuttaa" suomalaiselle tuotteelle.
---

# Hinnoittelusivu Suomen markkinalle

## 1. ALV ensin (tämä on pakollinen tarkistus)

- Suomen yleinen arvonlisäverokanta on **25,5 %** (1.9.2024 alkaen). Tarkista ajantasainen kanta vero.fi:stä ennen kuin kirjoitat sen raporttiin.
- **Kuluttajalle** näytettävän hinnan on sisällettävä verot. Pelkkä "ALV lisätään" ei riitä, jos sivu myy kuluttajille.
- **Yritysasiakkaille** on tavallista näyttää hinta ilman ALV:tä, mutta se pitää sanoa: "alv 0 %" tai "+ alv 25,5 %".
- **Jos sivu myy molemmille** (esim. yksityiset kuljettajat ja kuljetusyritykset), käytä vaihtokytkintä "Yritys / Yksityinen" tai näytä molemmat hinnat.
- Ylläpitäjän kieli ei kuulu asiakkaalle. "Hinnat määräytyvät ylläpidon asetusten mukaan" kertoo asiakkaalle vain, ettei hinta ole varma.

## 2. Pakettirakenne

Tarkista:

- **Paketteja 3–4.** Viisi pakettia toimii vain, jos asiakasryhmät ovat selvästi erilaiset (esim. yksin ajava kuljettaja vs. 30 auton yritys).
- **Kenelle kukin paketti on?** Yksi rivi per paketti: "Yksin ajavalle kuljettajalle", "2–10 auton yritykselle". Ominaisuuslista ei kerro tätä.
- **"Suosituin"-merkki**: laita se pakettiin, jonka haluat myydä ja joka on oikeasti hyvä valinta. Halvimman maksullisen paketin merkitseminen suosituimmaksi vetää keskihintaa alas.
- **Hintaportaiden välit**: yli 3–4-kertainen hyppy kahden peräkkäisen paketin välillä tuntuu ansalta, varsinkin jos alempi paketti pakottaa vaihtamaan ("Kiintiön jälkeen vaihda X-pakettiin"). Tarjoa ylitysmaksu tai välipaketti.
- **Rajoita mittakaavaa, älä arvoa**: ilmaispaketissa käyttäjän pitää päästä kokemaan tuotteen tärkein hyöty edes pienessä mittakaavassa (esim. 10 reititystä kuukaudessa). Jos ydintoiminto puuttuu kokonaan, ilmaiskäyttäjä ei koskaan näe syytä maksaa. Katso `suomi-kasvu`.
- **Ilmaispaketti**: kerro selvästi, mitä siinä ei ole. "0,00 € / käyttökerta" yhdessä "0 sisältyvää" kanssa luetaan "rajattomasti ilmaiseksi". Käytä "Ei sisälly".
- **Laitteet ja lisäpalvelut**: jos paketissa "sisältyy turvakamera" mutta kameraa myydään erikseen, kerro, onko kyse ohjelmistotoiminnosta vai laitteesta.

## 3. Arvon ankkurointi

Suomalainen pk-yrittäjä laskee. Anna hänelle luku, johon verrata:

- "Yksi lisäkeikka viikossa maksaa paketin takaisin."
- "Säästää noin X tuntia kuukaudessa ajolistojen kirjaamisessa."
- Vuosilaskutuksesta alennus kuukausina, ei prosentteina: "2 kuukautta veloituksetta" on helpompi hahmottaa kuin "–16 %".

Käytä vain lukuja, jotka asiakas voi tarkistaa tai jotka perustuvat oikeaan dataan.

## 4. Ostoesteet hinnan vieressä

- Sitoutuminen: "Ei määräaikaa, peru milloin vain"
- Maksutapa: kortti, lasku, MobilePay
- Mitä tapahtuu, kun kiintiö loppuu
- Miten paketin vaihto toimii
- Saako kokeilla ennen ostoa

## 5. Muotoilu

- Hinta: `9,99 €` (pilkku, välilyönti ennen €-merkkiä). Kuukausihinta: `9,99 € / kk` tai `9,99 €/kk`, mutta sama tapa koko sivulla.
- Luvun jälkeen yksikön partitiivi: **"100 sisältyvää reititystä"**, ei "100 sisältyviä reitityksiä". Katso `suomi-kielentarkistus`.
- Väliviiva luvuissa: `1–10 autoa` (ajatusviiva, ei tavuviiva).
- Kampanjakoodikenttä pieneksi linkiksi, ei näkyväksi lomakkeeksi.

## 6. Pakettien nimet

Englanninkieliset nimet (Free, Pro, Business) ovat suomalaisessa SaaSissa tavallisia ja hyväksyttäviä. Valitse kuitenkin yksi linja: joko kaikki nimet englanniksi tai kaikki suomeksi. Ominaisuustekstit pidetään suomeksi.
