# Uutiset ja muut pelimme (Turnle 1.0.19 →)

Turnle hakee tiedoston `news.json` tästä kansiosta (sama palvelin kuin kuvilla). Sillä voit:

- **kertoa pelaajille mistä tahansa** (uusi versio, uudet kuvat, ale, teemaviikko) 11 kielellä ilman uutta buildia
- **näyttää muut pelisi** (kuvake, nimi, yksi rivi ja "Lataa"-nappi, joka avaa pelin Google Play -sivun).

Muutos näkyy pelaajille noin 10 minuutissa (GitHub Pages + pelin oma välimuisti).

## Missä uutinen näkyy

- **Itsestään** päävalikon päällä, kun pelaaja palaa peliin: kukin viesti **kerran per pelaaja**, enintään yksi
  ikkuna per pelikerta. Ei koskaan uusille pelaajille (ei asennuspäivänä eikä ennen 3 läpäistyä tasoa), ei kesken
  tason, eikä samalla kerralla kun Playn päivitysikkuna on jo näytetty.
- **Päävalikon puhekupla-napista** (yläpalkissa lahjan vieressä) milloin tahansa. Nappi näkyy vain, kun
  `news.json`:ssa on voimassa oleva viesti tai muita pelejä. Punainen pallo = viesti, jota pelaaja ei ole vielä nähnyt.
- Muut pelit näkyvät aina viestin alla ("MUUT PELIMME"). Pelaajan omaa peliä (Turnle) ei näytetä listassa.

## Uuden viestin julkaisu

Lisää viesti `"messages"`-listan **alkuun** (ensimmäinen voimassa oleva näytetään). Esimerkki:

```json
{
  "version": 1,
  "messages": [
    {
      "id": "2026-12-joulu",
      "start": "2026-12-20",
      "end": "2026-12-27",
      "image": "uutiset/joulu.jpg",
      "title": { "fi": "Hyvää joulua!", "en": "Merry Christmas!" },
      "text": {
        "fi": "Joulun teemaviikko on alkanut: 7 uutta joulukuvaa ja tuplalahjat koko viikon.",
        "en": "The Christmas theme week has started: 7 new Christmas pictures and double gifts all week."
      },
      "action": "none"
    }
  ],
  "games": [ ... ]
}
```

| Kenttä | Pakollinen | Selitys |
|---|---|---|
| `id` | kyllä | Yksilöllinen nimi. Pelaaja näkee saman id:n vain kerran itsestään, joten **älä käytä samaa id:tä uudelleen**. Jos korjaat tekstiä ja haluat, että se näkyy uudelleen, vaihda id. |
| `text` | kyllä | Viestin teksti kielittäin. Ilman tekstiä viestiä ei näytetä. |
| `title` | ei | Otsikko (oletus "UUTISIA"). Näytetään isoilla kirjaimilla. |
| `start`, `end` | ei | Ensimmäinen ja viimeinen näyttöpäivä muodossa `"2026-12-20"` (pelaajan oma päivämäärä). Tyhjä = heti / ei loppua. |
| `minVersion`, `maxVersion` | ei | Vain näille pelin versioille, esim. `"maxVersion": "1.0.19"` = vain 1.0.19 ja vanhemmat (hyvä "päivitä peli" -viestille). |
| `minLevels` | ei | Montako tasoa pelaajan pitää olla läpäissyt (oletus 3). |
| `minDays` | ei | Montako päivää asennuksesta (oletus ja vähintään 1). |
| `image` | ei | Kuva tästä kansiosta, esim. `"uutiset/joulu.jpg"` (jpg/png, enintään 1024×1024 px ja 1 Mt; vaakakuva noin 1000×450 sopii parhaiten). |
| `action` | ei | Napin toiminto: `none` (ei nappia), `update` (Playn päivitysikkuna, tai pelin Play-sivu jos Play ei vielä tarjoa päivitystä), `shop` (pelin kauppa, esim. ale), `url` (linkki, vain https), `game` (toisen pelin Play-sivu). |
| `button` | ei | Napin teksti kielittäin. Tyhjänä peli käyttää valmista tekstiä ("Päivitä", "Avaa kauppa", "Lataa", "Avaa"). |
| `url` | kun `action` = `url` | Esim. `"https://www.nextstepgames.net"` |
| `game` | kun `action` = `game` | `games`-listan pelin `id`, esim. `"tictacroll"` |

**Kielet:** `fi, en, sv, de, fr, es, it, pt, nl, pl, tr`. Jos pelaajan kieli puuttuu, näytetään englanti, sitten suomi.
Kirjoita siis aina vähintään `en` (useimmat pelaajat ovat Brasiliassa ja Turkissa: `pt` ja `tr` kannattaa lisätä).
Voit pyytää Claudea kääntämään viestin kaikille kielille.

### Esimerkki: uusi versio

```json
{
  "id": "2026-12-versio-1-0-20",
  "maxVersion": "1.0.19",
  "title": { "fi": "Uusi versio!", "en": "New version!" },
  "text": { "fi": "Versiossa 1.0.20 on uusi pelitila. Päivitä peli!", "en": "Version 1.0.20 has a new game mode. Update now!" },
  "action": "update"
}
```

Playn oma päivitys toimii myös ilman viestiä: kun Playssa on uudempi versio, peli näyttää Playn "Päivitys saatavilla"
-ikkunan (pelaajille, joilla on vähintään 3 tasoa ja jotka eivät ole uusia), lataa sen taustalla ja pyytää
käynnistämään uudelleen. Viesti on hyvä, kun haluat kertoa, **mitä** uudessa versiossa on.

## Muut pelit

`"games"`-listassa on yksi rivi per peli. Järjestys on näyttöjärjestys.

```json
{
  "id": "tictacroll",
  "name": "TicTacRoll",
  "package": "com.NextStepGames.TicTacRoll",
  "icon": "pelit/tictacroll.png",
  "text": { "fi": "Ristinolla uudella tavalla. Pelaa kaveria vastaan!", "en": "Tic-tac-toe with a twist. Play against a friend!" }
}
```

- `package` on pelin Google Play -tunnus (Play Consolessa ja Play-sivun osoitteessa `?id=`). Isot ja pienet kirjaimet ratkaisevat.
- `icon` on neliökuva tästä kansiosta (png/jpg, esim. 256×256). Vaihda kuva samalla nimellä, niin pelaajat saavat uuden
  seuraavalla käynnistyksellä.
- Nappi avaa Play-kaupan sovelluksen pelin sivulle (mukana `utm_source=com.nextstepgames.turnle`, joten Play Consolen
  hankintaraporteista näkee, montako latausta tuli Turnlesta).

## Tarkistus ennen julkaisua

1. Tiedoston pitää olla kelvollista JSONia (pilkut, lainausmerkit). Tarkista esim. https://jsonlint.com tai pyydä Claudea.
   Rikkinäinen tiedosto ei kaada peliä: peli käyttää silloin edellistä toimivaa versiota.
2. Testaa omalla puhelimella: kehittäjävalikko → **"Uutiset uudelleen ja näytä nyt"** nollaa nähdyt viestit ja avaa
   uusimman heti.
3. Kun haluat poistaa kaikki uutiset, tyhjennä `"messages": []` (muut pelit jäävät näkyviin).
