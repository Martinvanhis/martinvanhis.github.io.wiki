## Martin vanhiksen webbisivut

Tämä on ohje Turun Martin koulun vanhempainyhdistyksen webbisivujen muokkaamiseen ja ylläpitoon. Sivusto löytyy osoitteesta
[martinvanhis.github.io](https://martinvanhis.github.io).

Sivusto koostuu kahdesta osasta:
- [Itse verkkosivut](https://martinvanhis.github.io), joita sivustolla käyvät voivat lukea.
- [Ylläpitonäkymä](https://github.com/Martinvanhis/martinvanhis.github.io), jossa vanhiksen aktiivit, joilla on käyttöoikeudet, voivat muokata sivustoa.

## Miten sivuston muokkaaminen toimii?

Vanhiksella on Github-palvelussa oma organisaatio, [Martinvanhis](https://github.com/Martinvanhis), jonka alla voi olla useita projekteja.
Verkkosivusto on projekti nimeltä [martinvanhis.github.io](https://github.com/Martinvanhis/martinvanhis.github.io), eli projektin
nimenä on verkkosivuston osoite.

Projektin sisältö koostuu useammasta kansiosta ja tiedostosta. Aina kun näitä tiedostoja muokataan, järjestelmä julkaisee hetken päästä
muokatun version verkkosivustosta.

## Mitä nuo kaikki tiedostot ovat?

Aivan. Projektissa on paljon tiedostoja. Osa tiedostoista määrittelee, miltä verkkosivusto näyttää ja miten se toimii. Osa puolestaan
on itse sivuston sisältöä, tekstiä ja kuvia, eli sivuja. Lyhyesti seuraavasti.

**Sivuston sisältö** (Eli ne tiedostot, joita haluat muokata.)
- `index.md` on verkkosivuston etusivu. Sivun alussa on tekstiä, videota yms. Loppuun tulee automaattisesti lista blogi-postauksista.
- `johtokunta.md`-sivu luettelee johtokunnan jäsenet. Sivun alussa on tekstiä ja lopussa "koodia", joka näyttää automaattisesti listan johtokunnan jäsenistä. **Koodia ei kannata muuttaa.**
- `materiaalit.md` on sivu, jonne voi koota linkkejä erilaisiin materiaalitiedostoihin, joita halutaan jakaa vanhemmille. Esimerkiksi ohje luokkatilin avaamiseen.
- `säännöt.md` sisältää yhdistyksen rekisteröidyt säännöt.
- `toiminta.md`-sivulla kuvataan, minkälaista toimintaa yhdistys harjoittaa. Sivulla voi esimerkiksi kuvailla toimintaa yleisesti tai linkittää tapahtumasivuille.
- `Yhdistyksestä.md`-sivulla on yleistä tietoa yhdistyksestä.
- `_johtokunta`-kansiossa on oma tiedosto kullekin yhdistyksen johtokunnan jäsenelle (jos haluaa oman nimensä näkyviin). Näiden tiedostojen sisällöistä kootaan automaattisesti `johtokunta.md`-sivulle aakkosellinen luettelo. Näitä tiedostoja voi luoda, poistaa ja muokata sen mukaan, keitä johtokunnassa on. Tiedostoissa on kussakin:
    - Alussa osio, jossa on nimi ja asema. (`name` ja `position`)
    - Vapaamuotoinen teksti
- `_posts`-kansiossa ovat yhdistyksen blogi-postaukset, eli sivut, joille on kullekin päivämäärä ja jotka näytetään postauslistassa päivämäärän mukaan järjestettyinä. Näiden kanssa kannattaa ottaa mallia aiemmista, eli:
    - Tiedostonimen alkuun päivämäärä.
    - Tiedoston sisällön alkuun osio, jossa `layout`, `title` ja `date`.
- `kuvat`-kansiossa ovat ... no ... kuvat. Kuvia voi lisätä tänne ja niihin voi sitten viitata sivuilla.
- `tiedostot`-kansiossa on muita tiedostoja, joihin voi linkittää. Esimerkiksi nuo `materiaalit.md`-sivulla luetellut.


**Sivuston ulkoasu** 
(Teknisiä juttuja. Näitä ei kannata muuttaa, ellei tiedä, mitä on tekemässä.)
- `_includes`-kansiossa on sivulla näkyvien osien määrittelyitä.
- `_layouts`-kansiossa määritellään pohjat eri tyyppisille sivuille (sivut, blogi-postaukset,...)
- `_sass`-kansiossa ovat ulkoasun tyylittelyt. (Tekstien koot ja värit, kuvien asettelut, otsikoiden tyylit yms.)
- `_assets`-kansio liittyy myös tyylittelyihin.
- `.gitignore` on tekninen nörttien tiedosto. :smile_cat: 
- `404.html` on sivu, joka näytetään, kun pyydettyä sivua ei löydy.
- `README.md` on projektin tiedostoluettelon alla näkyvä ohjeteksti.
- `_config.yml` määrittelee, miten järjestelmä julkaisee näistä kaikista tiedostoista verkkosivuston.