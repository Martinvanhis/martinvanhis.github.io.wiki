# Martin vanhiksen webbisivut

Tämä on ohje Turun Martin koulun vanhempainyhdistyksen webbisivujen muokkaamiseen ja ylläpitoon. Sivusto löytyy osoitteesta
[martinvanhis.github.io](https://martinvanhis.github.io).

Sivusto koostuu kahdesta osasta:
- [Itse verkkosivut](https://martinvanhis.github.io), joita sivustolla käyvät voivat lukea.
- [Ylläpitonäkymä](https://github.com/Martinvanhis/martinvanhis.github.io), jossa vanhiksen aktiivit, joilla on käyttöoikeudet, voivat muokata sivustoa.

# Miten sivuston muokkaaminen toimii?

Vanhiksella on Github-palvelussa oma organisaatio, [Martinvanhis](https://github.com/Martinvanhis), jonka alla voi olla useita projekteja.
Verkkosivusto on projekti nimeltä [martinvanhis.github.io](https://github.com/Martinvanhis/martinvanhis.github.io), eli projektin
nimenä on verkkosivuston osoite.

Projektin sisältö koostuu useammasta kansiosta ja tiedostosta. Aina kun näitä tiedostoja muokataan, järjestelmä julkaisee hetken päästä
muokatun version verkkosivustosta. **Muokkauksen jälkeen kestää hetki ennen kuin ne näkyvät verkkosivulla.**

# Kuka sivuja voi muokata?

Sivujen muokkaamiseen tarvitaan:
- Käyttäjätunnus Github-palveluun.
- Käyttäjätunnus pitää olla lisättynä "Martinvanhis"-organisaatioon sopivalla roolilla, jolla on oikeudet.

Organisaation etusivu on osoitteessa https://github.com/orgs/Martinvanhis/ ja sillä kohdasta "People" käyttäjä, jolla on "owner"-rooli, pääsee kutsumaan muita käyttäjiä mukaan organisaatioon.

![kuva](https://github.com/user-attachments/assets/13a31f7c-bce0-4c9b-8d14-5abc5d201d7f)

Napilla "Invite member" pääsee hakemaan käyttäjätunnuksia ja kutsumaan organisaation jäseneksi. Mahdollisia rooleja ovat "owner" ja "member". Näistä "ownerilla" on laajemmat oikeudet muun muassa hyväksyä uusia jäseniä.

![kuva](https://github.com/user-attachments/assets/eaa48d32-708d-4a3d-a05c-6f62f560c2e4)

# Mitä nuo kaikki tiedostot ovat?

Aivan. Projektissa on paljon tiedostoja. Osa tiedostoista määrittelee, miltä verkkosivusto näyttää ja miten se toimii. Osa puolestaan
on itse sivuston sisältöä, tekstiä ja kuvia, eli sivuja.

# Mitä sivuja uskallan muokata?

**Sisältöä**, eli niitä tiedostoja, joita haluat muokata, ovat:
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


# Mitä nuo loput sitten ovat?

Loput ovat **sivuston ulkoasua** määritteleviä teknisiä juttuja. Näitä ei kannata muuttaa, ellei tiedä, mitä on tekemässä.
Näitä voi olla tarvetta muokata, jos halutaan muuttaa sivuston ulkoasua ja asettelua. Esimerkiksi taustakuvaa, värejä, fonttikokoja jne.

- `_includes`-kansiossa on sivulla näkyvien osien määrittelyitä.
- `_layouts`-kansiossa määritellään pohjat eri tyyppisille sivuille (sivut, blogi-postaukset,...)
- `_sass`-kansiossa ovat ulkoasun tyylittelyt. (Tekstien koot ja värit, kuvien asettelut, otsikoiden tyylit yms.)
- `_assets`-kansio liittyy myös tyylittelyihin.
- `.gitignore` on tekninen nörttien tiedosto. :smile_cat: 
- `404.html` on sivu, joka näytetään, kun pyydettyä sivua ei löydy.
- `README.md` on projektin tiedostoluettelon alla näkyvä ohjeteksti.
- `_config.yml` määrittelee, miten järjestelmä julkaisee näistä kaikista tiedostoista verkkosivuston.

# Missä muodossa sivujen sisällöt ovat?

Sivujen sisältö on kirjoitettu mahdollisimman yksinkertaisesti Markdown-tekstinä. Lue [tarkemmat ohjeet erilliseltä sivulta](Markdown).
Tavoitteena on, ettei kirjoittajan tarvitse miettiä fonttikokoja yms. vaan voi vain kirjoittaa otsikoita, tekstiä, luetteloita sekä
korostaa tekstiä lihavoinnilla ja linkeillä. Myös kuvia ja Youtube-videoita voi lisätä tekstin sekaan.

# Miten muokkaan sivua?

Githubia jo ennestään käyttäneet nörtit tietävät omat keinonsa, mutta seuraavalla tavalla sivuja voi muokata sellainenkin,
jota ei kiinnosta tutustua "koodaamiseen".

**1. Avaa tiedosto**

Avaa haluamasi `.md`-päätteinen tiedosto, joka edustaa sivua, jota haluat muokata. Esimerkiksi `_johtokunta`-kansion oma tiedostosi.
Sivu näkyy, kuten kuvassa alla. Siinä näkyy aluksi taulukkona ns. "frontmatter", jossa voi olla joitain sivulle annettuja tietoja. Tässä tapauksessa `name`, joka on "Petri Salmela" ja `position`, joka on "jäsen". Näitä tietoja käytetään esimerkiksi, kun koostetaan `johtokunta`-sivu. Näitä käytetään myös esimerkiksi blogi-postauksissa päivämäärän merkitsemiseen.

![kuva](https://github.com/user-attachments/assets/dcca67a8-8a88-4317-9962-e4832a8a836a)

Oikeassa reunassa on kynä-kuvake, jota klikkaamalla pääsee muokkaamaan sivua.

**2. Klikkaa kynää**

Kun klikkaat kynää, sivun sisältö näkyy muokkaustilassa. Tässä tilassa "frontmatter" näkyy osiona, joka alkaa ja loppuu rivillä, jossa on kolme vaakaviivaa, `---`.

![kuva](https://github.com/user-attachments/assets/6f06a225-92b6-4053-955a-a64d3b84f9cc)

**3. Tee muokkaukset**

**4. Tallenna muokkaukset**

Tallentaminen tapahtuu vihreällä napilla, jossa lukee "Commit changes...". Tämä tarkoittaa suomeksi: "Toimeenpane muutokset". Jos jostain syystä haluatkin peruuttaa tekemäsi muutokset, klikkaa "Cancel changes".


# Miten poistan sivun?

Sivustolla voi olla ylimääräinen sivu, jonka haluat poistaa. Esimerkiksi henkilö, joka ei ole enää johtokunnassa. Tiedoston poistaminen tapahtuu seuraavasti:

**Avaa poistettava tiedosto**

Sivun oikeassa yläkulmassa on `···`-nappi, josta klikkaamalla aukeaa valikko. Valikossa on kohta "Delete file". Valitse se.

![kuva](https://github.com/user-attachments/assets/317b529b-8d4f-44c3-bc89-7242f4b2e2f1)

Järjestelmä näyttää vielä tällaisen varmistusnäkymän:

![kuva](https://github.com/user-attachments/assets/9eb999bd-a217-4852-bfee-2ba7bea7ec2e)

Vihreä "Commit changes..." -nappi toimeenpanee sivun poistamisen. "Cancel changes" -nappi puolestaan peruu muutoksen.
Tämän jälkeen järjestelmä kysyy vielä yhden varmistuksen, johon voi kirjoittaa muutoksen kuvaukseksi esimerkiksi, miksi tiedosto on poistettu.

![kuva](https://github.com/user-attachments/assets/f80bf0b8-1dfe-4b30-941b-b1b3d5918b79)


# Miten lisään uuden sivun?

Uusien sivujen lisääminen on myös oleellinen toiminto.

**1. Avaa kansio**

Avaa ensin kansio, johon haluat lisätä uuden tiedoston / sivun. Sivun oikean yläkulman `···`-valikosta löytyy nyt kohta "+ Create new file". Valitse se.

![kuva](https://github.com/user-attachments/assets/ad8abd4b-30cd-4a28-8ce6-c61bd8dde809)

**2. Anna tiedostolle nimi**

Uudelle tiedostolle tarvitaan nimi. Kirjoita se kuvassa näkyvään kenttään. **Muista, että sivutiedostot päättyvät `.md`!**

![kuva](https://github.com/user-attachments/assets/7e3d2859-ad5f-4985-b0af-d0865b30cdba)

**3. Kirjoita tiedoston sisältö ja tallenna**

Kirjoita sivun sisältö ja tallenna painamalla "Commit changes...". Tallennuksessa kysytään taas vapaaehtoinen viesti / kuvaus muutokselle.

![kuva](https://github.com/user-attachments/assets/ec5c2321-c5a5-47a6-ad80-8247a9c547b7)

# Miten lisään kuvia tai ladattavia tiedostoja?

Kuvien ja muiden tiedostojen, esimerkiksi pdf-dokumenttien, lisääminen tapahtuvat molemmat samalla tavalla. Erona on vain se, että kuvat on tarkoitus laittaa `kuvat`-kansioon ja muut tiedostot `tiedostot`-kansioon.

**1. Avaa kansio**

Avaa kansio, johon haluat lisätä tiedoston. Esimerkiksi `kuvat`-kansio.

**2. Lähetä tiedosto**

Kansion oikeassa yläkulmassa on taas `···`-valikko, jossa on valinta "Upload files". Valitse se.


![kuva](https://github.com/user-attachments/assets/a9b138cb-b36f-4f88-ba4e-d1bd3c034742)

Lisää tiedosto tai tiedostot joko raahaamalla tai valitsemalla laitteeltasi. "Commit changes" suorittaa taas muutokset, eli lisää tiedostot kansioon. Tämänkin muutoksen yhteyteen voi lisätä tekstimuotoisen viestin / kuvauksen, mitä on tehty.

![kuva](https://github.com/user-attachments/assets/af679193-013d-41a8-9200-dd22b487bc04)


# Miten lisään blogi-merkinnän?

Kaikki blogi-postaukset ovat kansiossa `_posts`. Uuden postauksen voi tehdä luomalla tuohon kansioon uuden tiedoston ja se ilmestyy automaattisesti näkyviin etusivun luetteloon.

Blogi-postauksille ominaista on päivämäärä, jolloin ne on luotu. Päivämäärä onkin niiden tiedostonimissä sekä tiedoston alussa olevassa "frontmatterissa". Tiedostonimestä muodostuu suoraan postauksen osoite. Esimerkiksi kansiossa olevan tiedoston `2021-11-28-menninkäisjahti.md`
osoitteeksi tulee `https://martinvanhis.github.io/2021/11/28/menninkäisjahti.html`.

Kunkin postauksen alkuun tulee "frontmatter", eli `---`-riveillä eroteltu osio, joka kertoo järjestelmälle, että sivun asettelu on blogi-postauksen mukainen, sivulla näytettävän otsikon, päivämäärän sekä asiatunnisteet. Postauksen alku näyttää esimerkiksi tältä:

```
---
layout: post
title:  "Martin Menninkäisjahti oli menestys"
date:   2021-11-28 19:30:00 +0200
tags:   tapahtuma marrasmartti menninkäisjahti
---


Vanhis järjesti jo toisen kerran syksyisen heijastintapahtuman, **Martin Menninkäisjahdin**,
ja tapahtuma oli viime kerran tapaan menestys!
```
