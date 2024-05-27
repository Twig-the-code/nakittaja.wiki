# Nakittaja-projektin muistiinpanot
Viikkopalaverit sunnuntaisin klo 10:00 Twig the Code:n Slackissä #nakittajaprojekti-kanavalla


## 2024-03-03

**Päätettiin jakaa Nakittaja-sovelluksen kehitys kahteen osaan:**
1. MVP1 lokaali yhden käyttäjän sovellus (ei ylläpitokustannuksia, helpommin hallittava ja aloitettava)
2. MVP2 useamman käyttäjän sovellus tietokantoineen (ylläpitokustannukset, monimutkaisempi arkkitehtuuri, tietokannat ja tietoturva)

**Tehtiin työsuunnitelmaa Mirossa:**

<img width="691" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/a9316570-62c8-4543-8a37-5dac68c55a98">

**Tehtiin Balsamiq:ssa wireframe, eli ns. rautalankamalli:**

<img width="1136" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/c0335049-f565-4a0f-8d9e-7e18101dd2ab">

### TO DO:
- Piirretään prototyyppi valmiiksi / Laura
- Suunnitellaan arkkitehtuurimalli / Henna
- Selvitetään, miten sovellusta kannattaa testata / Katri
- Selvitetään, mitä tietokantaa MVP1:ssä kannattaa käyttää / Noora
- Työsuunnitelman ylläpito / Henna, kaikki
- Nakittajan muistiinpanojen ylläpito / Katri, kaikki

Suunniteltiin lähipäivää huhtikuulle.

## 2024-03-10

Tehtiin Figmalla UI-suunnitelmaa ja pohdittiin miten tehtäviä/nakkeja nimetään.

[Prototyyppi](https://www.figma.com/file/Gs7z0WjtxIloICOcGGitum/nakittaja-mvp?type=design&node-id=15%3A207&mode=design&t=N3pYNM4VuzmPdhbh-1) on valmistunut.

Tutkittiin React Native apin testausta ja testauksen mahdollisuuksia:
1. Koodin luettavuus ja luotettavuus
2. Toimintojen yksikkötestaus
3. Suorituskykytestaus
4. Tietoturvatestaus

Päätettiin kuitenkin käyttää JavaScriptiä ensimmäisen version tekoon, sillä se on helpompi aloittelijoille. Sen jälkeen voidaan tehdä toinen versio TypeScriptillä.

Aloitettiin teknisen dokumentin kasaus.

Huhtikuun lähipäivä Helsingissä 20.4.

## 2024-03-24

Käytiin läpi projektin tehtävälistaa ja suljettiin valmiita tehtäviä.

Luotiin uusia tehtäviä:

- Päivitetään nakkien editointi leiskat (Laura)
- Selvitetään, miten fronttia halutaan testata ja voidaanko commitien yhteydessä ajaa testejä (Katri)
- Selvitetään miten ReactNative sovelluksessa olisi hyvä hallita lokaalia dataa (Noora)
- Selvitetään mitä development workflota halutaan käyttää (Henna)
- Selvitetään ja dokumentoidaan versionhallinnan käytänöt (Henna)
- Selvitetään millä muutokset dataan halutaan hoitaa
- Yksittäisen nakin tietojen näyttäminen
- Kovakoodattu JSON data
- Nakkilistan näyttäminen
- Nakkien todo lista
- Nakkien filtteröinti
- Näytetään sovelluksen logo pienellä kun nakkilista on näkyvissä
- Nakkien etenemispalkin esittäminen
- Kaikki nakit tehty näkymä
- Nakkilistaa pystyy scrollaamaan
- Nakkien editointi näkymä
- Nakin lisäys
- Nakin editointi
- Nakin poistaminen
- Selvitetään miten koodia olisi hyvä kommentoida

Komponenttien testausohje:
https://docs.cypress.io/guides/component-testing/react/overview

Trunk-based development -> yksi maini, mihin kaikki tekee muutoksia. Periaatteena, että saa olla keskeneräinen, mutta pitää toimia, eikä saa rikkoa vanhaa. "Trunk-based development is a version control management practice where developers merge small, frequent updates to a core “trunk” or main branch."

Aina kun tarpeellista, niin tehdään uusi taski projektiin ja muutenkin käytetään aktiivisesti kommentointia sekä projektissa, että koodissa.

Pyritään kertomaan #nakittajaprojekti Slack-ryhmässä, kun otetaan jokin task työn alle, niin vältytään konflikteilta.

## 2024-03-31

Laura selvitteli, miten saisi tehyä omaa taskia eteenpäin ja luki siihen liittyviä ohjeita.

Noora mietti tietokantoja, joita voi käyttää paikallisesti ja keskusteltiin niistä.

Katri oli tehnyt testaussuunnitelmaa, jossa näkyy laajempi suunnitelma. Nakittajaprojektin ensimmäisessä lokaalissa vaiheessa suunnitelmasta tarvitaan vain yksikkö- ja komponenttitestausta. Todettiin, että Test Drive Development [TTD](https://en.wikipedia.org/wiki/Test-driven_development) ei ole välttämättä ole meille vielä tässä vaiheessa järkevää. Linkki suunnitelmaan [Muralissa](https://app.mural.co/t/katri0200/m/katri0200/1673347948106/08140f7846c78eefcf6d7cc9e667319ea6bd0dd5?sender=uf3e3311f133cf04448f40253).

<img width="1553" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/13bd442c-4691-424b-ad3b-6ca45ad234ce">

## 2024-04-07

Tehtiin Figmalla [UI-suunnitelmaan](https://www.figma.com/file/Gs7z0WjtxIloICOcGGitum/nakittaja-mvp?type=design&node-id=15-207&mode=design) puuttuvia osia (uuden nakin lisäys).

Asennettiin Android Studio, jotta saadaan näkymä sovelluksesta tietokoneelle emulaattorin avulla.
Vastaava työkalu MacOS:lle on XCode.

Asennettiin Android studion kautta Samsung laite.

Asennettiin Expo Go ja luotiin tili sitä varten.

### Nakittajan uusinta

Nakittajaprojekti ei toiminut, projektissa oli konflikti Typescriptin ja Javascriptin välillä ja päätimme uusia nakittajan.

`npc create-expo-app Github/nakittaja` -> Luotiin uusi puhdas asennus ja poistettiin vanhat repot ja riippuvuudet.

`npx expo start` -> Käynnistettiin Expo.

### npm audit

`npm install --save better-npm-audit` -> asennettiin Better npm audit (koska ongelmia npm audit:n kanssa)

Better npm audit havainnoi paremmin haavoittuvuudet, lisätietoa:
* [better npm audit](https://www.npmjs.com/package/better-npm-audit)
* [npm audit - broken by design](https://overreacted.io/npm-audit-broken-by-design/)
* https://github.com/expo/expo-webpack-integrations/issues/20

Audtioinnin jälkeen [semver](https://semver.org/) -versio oli haavoittuvainen, eikä [Expo](https://github.com/expo/expo-webpack-integrations/issues/20) (issue 20 Githubissa) ole julkaissut sille päivitystä. Siksi laitettiin package.json -tiedostoon skripti, joka ylikirjoittaa vanhan semver -version (uusi korjattu versio on 7.5.4).

### Eslint

Asennettiin eslint näillä ohjeilla: https://fullstackopen.com/osa3/validointi_ja_es_lint#lint
Kofiguroitiin käyttämään common modules.

Käytettiin konfigurointiin [ohjeita](https://reintech.io/blog/how-to-use-react-native-with-eslint).

Asetuksia voi myöhemmin [muuttaa](https://eslint.org/docs/latest/use/configure/).

`npm run lint` -> testaa toimiiko konfiguraatio.

Luotiin .eslintignore -tiedosto.

### Tutkittiin [npm](https://docs.npmjs.com/cli/v8/commands/npm-update) -komentoja

`npm update` ei asenna, vaan kertoo vain tilanteen.

`npm update --save` päivittää package.json versionumerot, mutta ei asenna muutoksia vielä.

`npm i` -> ajetaan aina package.json muutosten jälkeen, jotta versionumeropäivitykset myös asentuu oikeasti.

## 2024-04-14

### Eslint

Vertasimme sekä uutta sekä vanhaa tapaa tehdä konfiguraatiot ja miksi uusi ns. [flat config](https://eslint.org/blog/2022/08/new-config-system-part-2/) on parempi.

**Ominaisuuksia/eroja listattuna:**

- vanha konfiguraatiotiedosto käytti yleensä **eslintrc.json** muotoa tai jotain muuta, kun uudessa se on aina sama standardi **eslint.config.js**. Molempia versioita vielä tuetaan, mutta oletuksena etsitään aina ensin uutta tiedostoa.
- **eslint.config.js** voi kirjoittaa käyttäen CJS tai ESM, kun taas vanhassa **eslintrc.json** toimii vain CJS. ESM on uusi standardoitu tapa ladata ja suorittaa moduuleita.
- uudessa versiossa ei voi enää palauttaa objektia, vaan taulukon (array).

Lue myös [tämä](https://www.raulmelo.me/en/blog/migration-eslint-to-flat-config) tarkempi selostus eroihin liittyen. Sekä tämä ESM ja CJS [vertailu](https://www.hoeser.dev/blog/2023-02-21-cjs-vs-esm/).

Tutkimme myös, että mitä erilaiset eslint -konfiguraatiot tekevät. Suosituksia ja ohjeita on paljon ja niistä valitseminen voi olla aluksi haastavaa.

Kerrataan 1. vaiheen tavoite -> tehdään toimiva sovellus, jota käytetään yhdellä laitteella.

Jaetaan:
- Expon kautta
- iOS Test flight -kutsun kautta
- Android Play kauppa demo app

Luotiin dataa varten tiedostot:

- screens/MainScreen.jsx
- src/components/Nakkiitem.jsx
- NakkiList.jsx

Ensi kerran livetapaamista varten kannattaa käydä läpi Full Stack open -kurssin osiot [2](https://fullstackopen.com/osa2) ja [10](https://fullstackopen.com/osa10).

## 2024-04-20

Live -tapaaminen ja yhteiskoodausta Helsingissä.

Ladattiin kaikille Nakittajan päivitetyt paketit Githubista ja asennettiin kehitysympäristöjä kuntoon.

Kohdattiin ongelma, jossa eslintin asetukset eivät toimineet kaikkien koneella (parse error, eslint valitti sanasta “import”, joka oli varattuna jollekin muulle tehtävälle). Tämän vuoksi päivitettiin paketti vielä kerran uusiksi.

Opittiin, että jos haluaa uusia koodipohjan, niin ei kannata poistaa koko kansiota, eikä gitignore-tiedostoa ja Git -kansiota. Jos ne poistaa, niin yhteys GitHubissa olevaan repoon häviää. Kannattaa siis säilyttää alkuperäinen kansio ja siellä oleva gitignore -tiedosto ja Git -kansio!

Asennettiin Expo, päivitettiin ja Pushattiin Githubiin.

Asennettiin Expon ohjeiden mukaan Eslint ja Prettier (Expo Docs). Ohjeita näiden asennukseen on monia, mutta jos haluaa niiden toimivan Expolla, niin kannattaa noudattaa Expon ohjeita. Tehtiin .eslintrc.js -tiedosto, johon kopioitiin tiedot Expo Docs:sta ja päivitettiin package.json -tiedosto.

Tämän jälkeen korjattiin lintin ehdottamia merkkejä toisiin.

Päätettiin käyttää selvyyden vuoksi kansiorakennetta, jossa frontend ja backend -tiedostot ovat eri kansioissa. Siirrettiin tämän hetkiset tiedostot frontend -kansioon.

Tehtiin komponenteille oma hakemisto frontend/src/assets/components ja sinne tiedosto NakkiList.js, johon luodaan nakkien listauksessa tarvittavat komponentit.

Tehtiin näkymiä varten oma kansio frontend/src/screens ja sinne tiedosto Main.js

Päätettiin ottaa mukaan MongoDB ja kokeilla saataisiinko siitä ilmaisversio twiggareiden käyttöön. Katja ja Noora jatkavat selvitystyötä tämän osalta.

<img width="1114" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/059590d8-7d88-46c3-81b0-c9eb9a3281b5">

## 2024-04-28

Päätettiin ottaa tästä eteenpäin käytännöksi tehdä aina branch ja pull request muutoksien yhteydessä.

Poimittiin värikoodit Figman layoutista käytettäväksi tyylitiedostossa.

Lisättiin dataa eli nakkeja NakkiList.js -tiedostoon ja tehtiin listasta pidempi, jotta ruutua voi skrollata.

Asennettiin Xcode -simulaattori ja siihen iPhone SE, iOS 17.2. Nyt kehityksessä on mukana sekä Android, että iOS simulaattorit tietokoneilla sekä mobiililaitteilla.

[Teknisestä dokumentaatiosta](https://github.com/Twig-the-code/nakittaja/wiki/Technical-Documentation) näkee, että miten projektiin voi osallistua.

Todo:
- Päätettiin lisätä ensin yksi tyylitiedosto ja tarvittaessa jakaa tyylejä omiin tiedostoihin jos rakenne monimutkaistuu -> Katri

<img width="584" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/18be16a6-2e6e-46df-9c43-9458b04faab3">

## 2024-05-05

Lisättiin tyylitiedosto AppStyles.js, johon siirrettiin tyylejä.

Mietittiin tyyleistä:

- [Flexboxin](https://reactnative.dev/docs/flexbox) toimintaa, jolla saa sijoiteltua elementtejä. Tähän oli myös hyvä harjoittelupeli [Flexbox Froggy](https://flexboxfroggy.com)
- [Pressable](https://reactnative.dev/docs/pressable) käyttöä painettavissa napeissa. Joissakin tutoriaaleissa on käytetty [TouchableOpacity](https://reactnative.dev/docs/touchableopacity), joka on vanha, ei suositeltava tapa tehdä.

Todo: Otetaan tyyleissä käyttöön teema (theme.js)

Tavoite: saada sovelluksesta ennen kesää sellainen versio, jossa sovellus näyttää oikealta (tyylit ovat valmiit) ja nakkeja pystyy lisäämään (toiminnallisuus nakkien lisäykseen).

## 2024-05-12

Parikoodausta VSCoden LiveShare avulla.

Siirsimme päätyylejä theme.js tiedostoon. Teemaa käytettäessä, päätyylit tulevat theme.js tiedostosta ja yksittäiset komponentit tyylitellään siellä, missä ne sijaitsevat. Tämän avulla ns. globaaleja tyylejä ei tarvitse tyylitellä yksittäisissä komponenteissa, vaan niitä kutsutaan nimillä (esim. taustavärit: bgPrimary ja bgSecondary).

Saimme lisättyä myös tumman sinisen taustavärin koko sovellukselle App.js -tiedostoon.

Käytimme spread syntaksia (...props) Text.js tiedostossa. Siitä lisää [tässä ohjeessa](https://react.dev/learn/passing-props-to-a-component).

<img width="415" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/491d4966-af78-484f-a543-425ff3e8a092">

### TO DO:
- tyylien lisäystä ja muokkausta
- toiminnallisuuden lisääminen

## 2024-05-19

Tutkimme koodia ja totesimme siinä olevia bugeja konsolin logien avulla.

Huomasimme, että uudet nakit eivät vielä tallennu oikein:

<img width="874" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/de122c21-055c-4c1c-b63d-b959cf04daa7">

Koodia on muutettava siten, että nakit tallentuvat oikein. Myös yksilöllinen tunniste (id) on tässä vaiheessa vielä numero ja se muutetaan paremmin yksilöiväksi.

### TO DO:

- Tutki tehtyä koodia ja korjaa virheitä
- Tee Checkboxin toiminta valmiiksi
- Kommentoi koodia

### Linkkejä:

- [Reaction oma](https://reactnative.dev/docs/debugging) ohje debuggaukseen
- Full Stack Open, osa 1 [React debugging](https://fullstackopen.com/osa1/monimutkaisempi_tila_reactin_debuggaus)
- Full Stack Open, osa 10, [React Native debugging](https://fullstackopen.com/en/part10/introduction_to_react_native#debugging)
- useState ja handlePress, Fullstack, [osa 1](https://fullstackopen.com/osa1/komponentin_tila_ja_tapahtumankasittely), [osa 7](https://fullstackopen.com/osa7/custom_hookit)

### Eteneminen:

<img width="1116" alt="image" src="https://github.com/Twig-the-code/nakittaja/assets/111054270/3f4e470c-2723-44c7-b15f-82b747bba0c0">

## 2024-05-26

Lyhyt tapaaminen tänään, paikalla vain pari tyyppiä. Tajuttiin, että parikoodauksen takia viimeisimmät muutokset ovat jääneet yhdelle koneelle ja pushaamatta esim omaan haaraan. 

### TO DO:
- Kirjoittaa ohjeet ja muistaa käyttää haaroja. 
- Tehdä suunnitelma back-endiä varten. 
