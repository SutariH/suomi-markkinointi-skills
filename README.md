# Suomi-markkinointi-skillit Claudelle

Markkinointiskillit Claudelle **suomalaiseen markkinaan**. Ne kertovat, miten suomalaiselle sivulle tehdään konversio-, hinnoittelu-, kasvu-, käytettävyys-, copy-, kieli- ja SEO-auditointi.

Kansainväliset markkinointiskillit on kirjoitettu amerikkalaiselle SaaS-markkinalle ja englanninkieliselle tekstille. Ne eivät tunne ALV-sääntöjä, partitiivia lukusanan jälkeen, sinuttelua tai sitä, että suomalainen B2B-ostaja ei luota huutomerkkeihin. Nämä skillit tuntevat.

## Skillit

| Skill | Mitä se tekee |
|---|---|
| `suomi-markkinointiauditointi` | Kattoauditointi: ajaa muut linssit ja kokoaa priorisoidun raportin |
| `suomi-sivun-konversio` | Sivun rakenne, CTA:t, luottamus (Y-tunnus, referenssit), kitka, maksutavat |
| `suomi-hinnoittelusivu` | ALV-esitys, pakettiportaat, ankkurointi, ylitysmaksut |
| `suomi-kaytettavyys-ja-design` | Visuaalinen hierarkia, luettavuus, mobiili, nopeus, saavutettavuus ja EU:n esteettömyysvaatimukset, käyttäjätestaus |
| `suomi-copywriting` | Suomalainen sävy, otsikot, arvolupaus, anglismien korjaus |
| `suomi-kielentarkistus` | Lukusanojen taivutus, yhdyssanat, luvut, valuutta, päivämäärät |
| `suomi-seo` | Taivutusmuodot avainsanatutkimuksessa, paikallishaku, AI SEO: renderöinti, AI-botit, rakenteinen data, maininnat ja mittaaminen |
| `suomi-kasvu` | Kasvusilmukat, aktivointi (setup → aha → tapa), ilmaisversio ja retentio pienellä markkinalla. Inspiraationa Elena Vernan tuotevetoisen kasvun ajattelu |

## Asennus

**Claude Code**

```bash
git clone https://github.com/SutariH/suomi-markkinointi-skills.git
cp -r suomi-markkinointi-skills/skills/* ~/.claude/skills/
```

**Claude (claude.ai / desktop)**

Pakkaa haluamasi skill-kansio zip-tiedostoksi ja lisää se Clauden skill-asetuksista.

## Käyttö

Avaa sivu ja pyydä:

> Tee tälle sivulle markkinointiauditointi suomalaisen ostajan näkökulmasta.

tai yksittäin:

> Oikolue tämä hinnoittelusivu.
> Kirjoita etusivun otsikolle kolme vaihtoehtoa.

## Rajaukset

Skillit antavat rungon ja tarkistuslistat. Ne eivät korvaa dataa: jos analytiikkaa ei ole, auditointi perustuu sivun läpikäyntiin. Verokannat ja lait muuttuvat, joten tarkista ALV ja kuluttajansuojaan liittyvät asiat ajantasaisista lähteistä (vero.fi, kkv.fi).

## Tekijä

Tehnyt **Heidi Suutari**, [Vim Digital](https://vimdigital.fi). Autan B2B-startupeja rakentamaan tekoälyllä toimivat markkinointijärjestelmät: sisällön, SEO:n ja myynnin yhteydenotot ilman isoa tiimiä.

Haluatko, että auditoin sivusi tai rakennan nämä skillit osaksi tiimisi työnkulkua? → [heidisuutari.com](https://heidisuutari.com)

## Lisenssi

MIT
