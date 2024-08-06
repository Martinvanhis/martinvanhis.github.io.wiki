# Mikä on Markdown?

Markdown on yksinkertainen tapa lisätä tekstiin otsikoita, luetteloita, lihavointeja ja muita korostuksia sellaisessa editoriympäristössä, joka tukee vain pelkkää tekstiä. Se on yritetty toteuttaa mahdollisimman luonnollisesti, eli niin kuin ihmiset muutenkin kirjoittaisivat korostukset ja muotoilut tällaisessa ympäristössä. Esimerkiksi ennen kuin sähköpostiohjelmat tukivat tuotoiluja, luettelot kirjoitettiin vain laittamalla rivin alkuun "ranskalainen viiva" tai "tähtisymboli". Nämä toimivat suoraan Markdownissa.

# Miten kirjoitan otsikot?

Otsikon saa kirjoittamalla rivin alkuun `#`-merkin ja välilyönnin. `#`-merkkien määrä kuvaa otsikon tasoa Esimerkiksi:

```
# Otsikko
## Alaotsikko
### Ala-alaotsikko
```

Tuottaa ensimmäisen toisen ja kolmannen tason otsikot:
# Otsikko
## Alaotsikko
### Ala-alaotsikko

# Miten kirjoitan luettelon?

Numeroimattoman "palluraluettelon" saa aikaan aloittamalla rivin joko `-`-merkillä tai `*`-merkillä. Alatasoja saa tehtyä luetteloon lisäämällä rivin alkuun välilyöntejä. Esimerkiksi:

```
- Kissa
    - Mirri
    - Pörrö
- Koira
    - Musti
    - Halli
* Mangusti
* Pesukarhu
```

Saa aikaan listan:
- Kissa
    - Mirri
    - Pörrö
- Koira
    - Musti
    - Halli
* Mangusti
* Pesukarhu

Numeroitu luettelo puolestaan syntyy myös luonnollisesti aloittamalla rivi luvulla ja pisteellä. Huomaa, että lukujen suuruudella ei ole väliä. Kaikki saavat olla vaikka ykkösiä. (Tämä helpottaa, jos luettelon järjestystä täytyy myöhemmin muuttaa.) Myös numeroidussa luoettelossa saa aliluetteloita sisentämällä Esimerkiksi:
```
1. Ruusu
2. Tulppaani
3. Vuokko
    1. Valkovuokko
    1. Sinivuokko
    1. Keltavuokko
4. Kissankello
```
Ja lopputuloksena:
1. Ruusu
2. Tulppaani
3. Vuokko
    1. Valkovuokko
    1. Sinivuokko
    1. Keltavuokko
4. Kissankello

# Miten korostan tekstiä?

Korostuksia voi tehdä **lihavoinnilla** tai _kursivoinnilla_. Kaikki, mikä on kirjoitettu kahden tähtisymbolin `**` ympäröimänä lihavoidaan ja kaikki teksti, jonka ympärillä on yhdet alaviivat `_` kursivoidaan. Esimerkiksi:
```
Hiukan **lihavoitua tekstiä** ja _kursivoitua tekstiä_.
```
Ja tuloksena: Hiukan **lihavoitua tekstiä** ja _kursivoitua tekstiä_. (Oikeasti sillä ei ole väliä, käyttääkö `*`- vai `_`-merkkejä. Vain määrä merkitsee. Kaksi: lihavointi, yksi: kursivointi.)

# Entä linkit?

Linkin voi kirjoittaa näin: `[Martin vanhis](https://martinvanhis.github.io)`. Hakasulkeissa on siis teksti, jonka on tarkoitus näkyä linkkinä ja heti sen perään tavallisiin kaarisulkeisiin kirjoitettuna osoite, johon linkki johtaa.

Lopputulos näyttää tältä: [Martin vanhis](https://martinvanhis.github.io)

**Sivuston sisäiset linkit** kannattaa kirjoittaa suhteellisina viittauksina, eli suhteessa sivun omaan osoitteeseen. Esimerkiksi sivulla "martinvanhis.github.io/materiaalit.html" on linkki luokkatilin avaamisesta kertovaan pdf-tiedostoon "martinvanhis.github.io/tiedostot/luokkatili-esite-a4.pdf". Tässä linkissä osoite on kirjoitettu muodossa:
```
[Luokkatilin avaaminen](tiedostot/luokkatili-esite-a4.pdf)
```

# Ja miten lisään kuvia?

Tämä ei ole varsinaisesti Markdownia, mutta vanhiksen sivustolla kuvien lisääminen on tehty seuraavasti.
1. Lisää kuvatiedosto projektin `kuvat`-kansioon. Varmista tässä vaiheessa, että kuva ei ole turhan suuri. Ettei tartte latailla hirveästi ja mahtuu sivulle nätisti.
2. Sivulla, jolla haluat käyttää kuvaa, viittaa kuvatiedostoon seuraavanlaisella "koodilla". Voit kopioida sen vaikka tästä:
```
{% include image.html
   src="kynä_ja_kumi.jpg"
   title="Kynä ja kumi"
   alt="Kynä ja kumi"
   caption="Kuva kynästä ja kumista. Kuvaaja xxx."
   class="right-image"
   url="https://github.com"
%}
```
Tässä
- `src`:n kohdalle tulee tiedoston nimi. Tämä kuva täytyy olla `kuvat`-kansiossa.
- `srcabs` on vaihtoehto `src`:lle. Silloin täytyy käyttää kuvan koko verkko-osoitetta.
- `title` on teksti, joka tulee näkyviin, kun hiiren vie kuvan päälle.
- `alt` on teksti, jolla kuva korvataan esimerkiksi näkövammaisten ruudunlukijoissa.
- `caption` asettaa kuvan alapuolelle kuvatekstin.
- `class` tyylittelee kuvaa.
    - `right-image` asettelee kuvan tekstin oikealle puolelle.
    - `left-image` tekstin vasemmalle puolelle.
    - `center-image` asettaa kuvan keskelle ja teksti jatkuu sen jälkeen.
- `url`: Tämän lisäämällä kuvasta voi tehdä linkin haluttuun osoitteeseen.

Näistä pakollinen on vain `src` tai vaihtoehtoisesti `srcabs`. Loput ovat lisäominaisuuksia. Eli kuvan saa näkyviin myös pelkällä:
```
{% include image.html src="kynä_ja_kumi.jpg" %}
```

# No entä videot?

Youtube-videon voi lisätä sivulle kirjoittamalla:
```
{% include yt.html id="CzhhkCga9ug" %}

Tässä `id` on Youtube-sivun id. Esimerkiksi videon https://www.youtube.com/watch?v=CzhhkCga9ug id on tuo osoitteen lopussa oleva kirjain- ja numerokoodi `CzhhkCga9ug`.