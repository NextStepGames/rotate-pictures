# Kuvapalvelin: päivän kuva ja viikkoturnaus netistä

Peli hakee päivän kuvan ja viikkoturnauksen viisi kuvaa netistä tiedostosta `manifest.json`.
Siinä lukee, mikä kuva on minäkin päivänä ja viikkona sekä kuvan nimi ja tekijätiedot.
Kun lisäät kuvan palvelimelle, se näkyy kaikille pelaajille noin 10 minuutissa ilman pelipäivitystä.

- Peli lataa vain manifestissa luetellut kuvat ja vain samasta kansiosta (ei mitään muuta netistä).
- Ladattu kuva tallentuu puhelimeen, joten se toimii myöhemmin myös ilman nettiä.
- Jos päivälle ei ole kuvaa (tai pelaaja on ensimmäisellä kerralla offline), peli käyttää omia kuviaan kuten ennenkin.
- Manifestissa voi käyttää myös pelin omia kuvia (`"resource"`), joten niitä ei tarvitse ladata palvelimelle.

## Vuodenajat ja julkaisupäivä

Kuvat on jaettu vuodenaikoihin (`"seasons"`): talvi (joulu–helmikuu), kevät, kesä ja syksy. Jokaisena päivänä
peli ottaa vuodenajan listasta seuraavan kuvan, ja kun lista loppuu, se alkaa alusta. Viikkoturnaus ottaa viisi
kuvaa samasta listasta eri kohdasta. Näin kuvia riittää koko vuodeksi, eikä aikataulua tarvitse täyttää päivä kerrallaan.

- **Lisää kuva vuodenaikaan**: lisää kuvan id vuodenajan `"pictures"`-listaan. Mitä enemmän kuvia, sitä harvemmin
  ne toistuvat (esim. 30 kuvaa = sama kuva noin kerran kuukaudessa). Lisää uudet kuvat listan **loppuun**, jotta
  jo pelatut päivät eivät muutu.
- **Kuvan poisto tai järjestyksen muutos**: lukitse ensin jo pelatut päivät `"daily"`-listaan ja kuluvan viikon
  turnaus `"weekly"`-listaan (niin tehtiin 19.12.2026), muuten menneiden päivien kuvat vaihtuvat. Vältä lähes
  yksivärisiä kuvia (esim. valkoinen eläin lumessa): 5×5-laudalla palat näyttävät samoilta.
- **Juhlapäivät** (joulu, uusivuosi, vappu, juhannus...): laita kuva päivälle `"daily"`-listaan. Nimetty päivä
  menee aina vuodenajan listan edelle. Samoin `"weekly"` tietylle viikolle ja `"themes"` teemaviikoille.
- **Julkaisupäivä `"startDate"`**: tästä päivästä päivän kuva on #1 ja vuodenaikojen listat alkavat alusta.
  **Julkaisua varten vaihda se Play-kaupan julkaisupäiväksi** (esim. `"startDate": "2027-03-01"`). Sen voi vaihtaa
  etukäteen: ennen sitä päivää peli toimii kuten nyt, ja julkaisupäivänä numerointi alkaa alusta. Pelaajien
  testiaikana tallentuneet päivän kuvan tulokset nollautuvat silloin.

## Kertaluonteinen käyttöönotto (GitHub Pages, ilmainen)

1. Avaa https://github.com/new (tili NextStepGames)
2. Nimeksi `rotate-pictures`, valitse **Public** (ilmainen Pages vaatii julkisen repon) ja paina **Create repository**.
3. Paina **uploading an existing file** ja raahaa tämän `PictureServer`-kansion sisältö sinne:
   `manifest.json`, `.nojekyll` ja `kuvat`-kansio. Paina **Commit changes**.
   (`.nojekyll` on piilotiedosto. Jos Windows ei näytä sitä, luo GitHubissa tyhjä tiedosto nimeltä `.nojekyll`.)
4. Repossa **Settings → Pages**. Kohtaan **Source** valitse **Deploy from a branch**, haara **main** ja kansio **/ (root)**. Paina **Save**.
5. Odota minuutti ja avaa selaimessa https://nextstepgames.github.io/rotate-pictures/manifest.json.
   Jos näet tekstiä, palvelin toimii. Peli käyttää juuri tätä osoitetta (`OnlinePictures.ManifestUrl`).

## Uuden kuvan lisääminen

1. **Valitse kuva, jonka lisenssi sallii käytön**: CC0, Public domain tai CC BY (tekijä mainittava).
   Hyviä lähteitä: Wikimedia Commons, Finna, Openverse, Unsplash, Pexels.
2. **Rajaa kuva neliöksi** ja pienennä kokoon 1024 × 1024. Tallenna JPG:ksi, mieluiten alle 500 kt.
3. **Nimeä tiedosto** pienillä kirjaimilla ilman ääkkösiä ja välilyöntejä, esim. `joulukuusi.jpg`.
4. **Lataa kuva** GitHubissa `rotate-pictures`-repon `kuvat`-kansioon (avaa kansio → **Add file → Upload files**).
5. **Lisää kuva manifestiin**: avaa `manifest.json` GitHubissa ja paina kynäkuvaketta (Edit).
   Lisää `"pictures"`-listaan rivi:
   ```json
   {"id": "joulukuusi", "file": "kuvat/joulukuusi.jpg", "name": "Joulukuusi", "author": "Matti Meikäläinen", "source": "Wikimedia Commons", "license": "CC BY 4.0"},
   ```
6. **Laita kuva päiväksi** lisäämällä `"daily"`-listaan rivi:
   ```json
   {"date": "2026-12-24", "picture": "joulukuusi"},
   ```
   Jos päivällä on jo kuva, vaihda vain sen rivin `"picture"`.
   **Viikkoturnaukseen** viisi kuvaa `"weekly"`-listaan:
   ```json
   {"week": "2026-W52", "pictures": ["joulukuusi", "kettu", "revontulet", "joutsen", "linna"]},
   ```
   **Teemaviikolle** nimi ja seitsemän kuvaa `"themes"`-listaan (listan voi lisätä tiedoston loppuun
   `"weekly"`-listan perään, katso valmis `manifest.json`):
   ```json
   {"week": "2026-W51", "title": "Joulu", "pictures": ["joulukuusi", "kettu", "revontulet", "joutsen", "linna", "majakka", "ruska"]},
   ```
   **Uusi maailma tasokartalle**: nimi, tyyli ja kymmenen kuvaa `"worlds"`-listaan. Palvelimen maailmat tulevat
   kartalla pelin kuuden oman maailman jälkeen (taso 61 alkaen), ennen kuin maailmat alkavat alusta ("Meri 2").
   `"style"` valitsee taustan ja värit: Meri, Metsä, Kaupunki, Vuoret, Aavikko tai Revontulet. Kartan viimeisen
   tason läpäisystä saa ison arkun. Lisää maailmat aina listan loppuun, jotta pelaajien kartta ei muutu.
   ```json
   "worlds": [
     {"title": "Joulumaa", "style": "Revontulet", "pictures": ["joulukuusi", "kettu", "revontulet", "joutsen", "linna", "majakka", "ruska", "kanjoni", "vuori", "ranta"]}
   ]
   ```
   Viikko, jolle on teema, on aina teemaviikko. Muuten viikkotapahtumat vuorottelevat maanantaisin:
   teemaviikko, tähtijahti, nopeusviikko, turnausviikko. Jos teemaviikolle ei ole teemaa palvelimella,
   peli käyttää omaa teemaansa pelin kuvista.
7. Paina **Commit changes**. Valmis: pelaajat saavat kuvan noin 10 minuutissa.

### JSON-vinkit
- Rivien väliin tulee pilkku, mutta listan viimeisen rivin perään **ei** pilkkua.
- Kaikki tekstit lainausmerkkeihin `"..."`.
- `id` on vapaa lyhyt nimi, jolla kuvaan viitataan. Sama id vain kerran.
- Päivämäärä muodossa `2026-12-24`, viikko muodossa `2026-W52` (ISO-viikkonumero, kuten suomalaisessa kalenterissa).
- Pelin oman kuvan saa päiväksi näin: `{"id": "kettu", "resource": "Kettu", "name": "Kettu"}`
  (`resource` = tiedoston nimi kansiossa `Assets/Resources/RotatePictures` ilman päätettä).

## Tarkistus Unityssä ennen julkaisua (suositus)

1. Kopioi uusi kuva ja muokattu `manifest.json` myös pelin projektin `PictureServer`-kansioon.
2. Unityssä **Tools → Kuvapalvelin → Tarkista manifesti**. Se kertoo virheet (puuttuva kuva, väärä päivämäärä,
   puuttuva tekijä tai lisenssi, liian iso kuva) ja mitkä lähipäivät ovat vielä ilman kuvaa.
3. Halutessasi **Tools → Kuvapalvelin → Testaa paikallisella kansiolla** ja paina Play: peli lukee kuvat
   `PictureServer`-kansiosta netin sijaan. Ota valinta pois, kun olet valmis.
   **Tyhjennä ladatut kuvat** poistaa koneelle ladatut kuvat, jos haluat testata alusta.

## Säännöt, jotta kaikki näkevät saman kuvan

- **Älä vaihda tämän päivän tai menneiden päivien kuvaa.** Pelaajat ovat ehkä jo ratkaisseet sen.
  Sama koskee kuluvaa turnausviikkoa.
- **Älä korvaa kuvatiedostoa samalla nimellä.** Puhelimet muistavat vanhan kuvan. Anna korjatulle kuvalle uusi nimi.
- **Älä poista vanhoja kuvia** heti: arkistosta voi pelata vanhoja päiviä. Puhelimet siivoavat itse yli 45 päivää vanhat kuvat.
- Älä järjestä vuodenajan listaa uudelleen kesken vuodenajan: lisää uudet kuvat loppuun.

Valmiissa `manifest.json`-tiedostossa on pelin 40 omaa kuvaa ja 81 palvelimen kuvaa jaettuna vuodenaikoihin (28–34 kuvaa
kuhunkin, tekijät CREDITS.md-tiedostossa) ja julkaisupäivänä 29.11.2026. Lisää vuodenaikoihin omia kuvia vapaasti.
