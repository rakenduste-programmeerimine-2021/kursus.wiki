## Kodutööd

### 5️⃣ 🌞 2021-10-15

‼️ **Tuletan endiselt meelde, et kõik kodutööd peavad olema esitatud õigeaegselt ja selle kohta saata e-mail meile mõlemale, kui te mingil tervislikel põhjustel peaksite hilinema kodutööga, andke kindlasti teada, oleme mõistlikud 😊 `08.11` kuupäevaks peavad olema kindlasti kõik kodutööd esitatud ja oma projektiga alustamisest teada anda, vastasel juhul on aine läbi kukutud** ‼️

Seekord on mahukam ja rohkem iseseisvat tööd sisaldav kodutöö:

Viimane versioon, kus pooleli jäime: https://github.com/rakenduste-programmeerimine-2021/lessons/tree/main/2021-10-15

##### ⭐ 1. osa - Lisada Ant Design UI library 
**(Pärast `08.11` projekti võite kasutada ükskõik millist UI teeki, igasuguseid valikuid leiab https://github.com/bradtraversy/design-resources-for-developers#react-ui-libraries ja tutvuge üldse igasuguste nende erinevate disaini ressurssidega seal lehel)**

1. Tutvuda https://ant.design/docs/react/introduce ja lisada projekti
2. Luua üldine layout lehel kasutades https://ant.design/components/layout/ abi
3. Lisada ka menüü sellisel kujul, et oleks headeris saadaval ja header oleks eraldi loodud komponent (`components/Header.js` kohas näiteks, mis kajastub kõikidel lehtedel, selleks muuda `App.js` koodi vastavalt:

```JS
<BrowserRouter>
  <Route path="/" component={Header}/>
  <Switch>
    <Route exact path="/" component={ShowMagic} />
    <Route exact path="/posts" component={Posts} />
  </Switch>
</BrowserRouter>
```

Ehk nüüd on header alati saadaval igal `/` pathil lisaks teistele ja muidugi muuda muud `route`id ka ära ja `ShowMagic` pole meil enam vaja :) Headeris oleksid lingid teistele komponentidele läbi `route pathi` kasutades `react-router-dom` `linkimist` (ehk mitte käsitsi `<a href..`) https://reactrouter.com/web/api/Link

4. Loo ka postide kuvamiseks eraldi leht, kus esitad tabeli (https://ant.design/components/table/) kujul tulemused ja postidele oleks vaja juurde lisada veel informatsiooni (näiteks kasutaja, kes lisas/muutis postitust, kuupäev) ja võimalusel lisada ka postituse muutmise funktsionaalsus :)

5. Selleks oleks vaja luua sisse logimise ja registreerumise komponendid ka (ei pea otseselt olema kaitstud lehti veel, aga et need komponendid oleksid olemas). Pärast sisse logimist võiks token ja user info olla salvestatud globaalsesse state-i selleks läbitehtud kohta.

6. Lisaks postituse kuvamise tabeli lehele võib lisada kas samale kuvamisele lehel uute postituste lisamise funktsionaalsus ja ka olenevalt kuidas lahendad postituste muutmise lehe, et kas teed läbi tabeli (mida Ant Designil näidete abil saaks teha) või loote viisi, et vajutades postituse juures loodavale `edit` nupule suunatakse teid eraldi lehele, kus oleks võimalik postituse informatsiooni muuta näiteks :)

**PS! Kasutage Ant Designi nuppe https://ant.design/components/button/ ja ikoone https://ant.design/components/icon/ jms**

##### ⭐ 2. osa - Täiendada backendi funktsionaalsust ja viia muudatused ka sünkrooni frontendiga

1. Muuta `item` `controllers/models/routes` postituse omaks näiteks (võite ka mingi muu teema üldse peale postituste ka valida nt todo list vms)

2. Muuta `kontrolleri` loogikat, et oleks olemas `GET`, `POST`, `PUT` ja `DELETE`, dünaamiline lisamine andmebaasi kasutades `req.body` nagu tunnis tegime saates registreerumisel `JSON` kujul objekti, hetkel meil on seal `controllers/item.js` `createItems` funktsioon hardcoded, aga see tuleks siis muuta nii, et saab andmed `req.body`st (kordan ennast igaks juhuks)

3. Teha lõpuni ja korrigeerida `globaalses states` `POSTS_UPDATE`, kus oleks võimalik backendist fetchida kogu list postitustest (või enda valitud asjadest) ning komponendi (antud juhul `pages/Posts.js`) laadimisel toimuks päring backendi ja muutuks `contexti põhjal global state` ja oleksid andmed kuvatud (tuleb korreigeerida ka `store/actions.js`, ja soovi korral `posts` võtmasõna igal pool)

##### ⭐ 3. osa - Tutvuda erinevate valideerimise meetoditega

1. Vaadata kriitiliselt üle `routes/auth.js` `express-validator` <sup>(express-validator is a set of express.js middlewares that wraps validator.js validator and sanitizer functions)</sup> `validator` meetodid https://github.com/validatorjs/validator.js

2. Teha muudatusi ja täiendusi, et ei oleks korduseid või üleliigsusi (hetkel seal on) ning lisada vajalikke juurde (näiteks võiks mõelda, et kas tasub lisada `password`ile `isStrongPassword`

3. Samuti peaks registreerumisele lisama teistekordse parooli kontrollimise (`password confirmation`) ja teha selle kohaline validatsioon ka, et kas 2 parool vastab esimesele

4. Samuti võiks lisada `escape` meetodi (püüa ka aru saada, et miks).

##### ⭐ 4. osa (VALIKULINE) - turvalisus

1. Uurida iseseisvalt XSS rünnakute kohta

2. Võib mõelda https://github.com/cure53/DOMPurify kasutamisele (või millegi muu sarnase, mida leiate)

3. Tutvuda https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html

**👉 Tähtaeg: 05.11.2021**

### 4️⃣ 🌞 2021-10-04

1. Front-end kujundus Reactis. Katseta ja otsi iseseisvalt kuidas erinevaid elemente kujundada. Vaata, kuidas kujundamise menüüriba (navbar).

Saada vähemalt 3 pilti ning kindlasti peavad vähemasti kõik nupud ja sisestusväljad kujundatud olema.

Lae üles Githubi readme.md faili pildid kuidas rakenduse kujundasid ja saada Githubi repositooriumi link. Ilma piltideta repositooriumi readme-s kodutööd esitatuks ei loeta.

**👉 Tähtaeg 25.10.2021 loengu ajaks**

### 3️⃣ 🌞 2021-10-01
#### ⭐ Tunnitöö

1. Käivitage `local-dev`is endale https://github.com/rakenduste-programmeerimine-2021/lessons/tree/main/2021-09-17
2. Vaadake Dockerist, et nii frontend, mongo kui ka backend töötavad
3. Ühendage MongoDB Compassiga mongo andmebaasi (kasutaja/parooliga root, mida me määrasime `docker-compose.yml` failis)
* Avada `MongoDB Compass`
* Hostname: `localhost` (see, mis on by default)
* Port: `27017` (see, mis on by default)
* Authentication valida `Username / Password`
* Username: `root`
* Password: `root`
* Vajutada `Connect`
4. Kui kõik toimis, nüüd pullige endale alla https://github.com/rakenduste-programmeerimine-2021/lessons/tree/main/2021-10-01
5. Tutvuge [backendis](https://github.com/rakenduste-programmeerimine-2021/lessons/tree/main/2021-10-01/backend-node/src) tehtud muudatustega võrreldes `2021-09-17`-ga ja räägime nendest täpsemalt järgmine kord üle
6. Installige korralikult kõik ära vastavalt `README`-le `Lokaalne setup`
7. Nüüd on meil endpointe rohkem, tehke `GET` päring `Postman`-ga `localhost:8081/api/item/` ja peaksite saama tühja massiivi `[]`
8. Vaadake, kus asub koodis see koht, mis selle GET endpoindi eest vastutab
9. Nüüd tehke `POST` päring `localhost:8081/api/item/create` pihta ja peaksite saama vastuseks `yay`, millele järgneb ID
10. Kontrollige nüüd `MongoDB Compassiga`, kas `if18` andmebaasi (või kui te ära muutsite, ja saate seda veel muuta `docker-compose.yml` failis `MONGODB_URI` väärtuses `mongodb://root:root@mongo/if18?authSource=admin` kohta kus asub `if18`) tekkis `collection` nimega `items` ja kas seal on tekkinud kirje. Kui ei, võib uuesti teha päring selle endpoindi kohta, siis uuesti kontrollida.
11. Vaadake, kus asub koodis see koht, mis selle POST endpoindi eest vastutab.
12. Nüüd tutvuge, mis asi on see `Item`, mida sisse impordime ja mis `schema` endast kujutab ja kas see on arusaadav
13. Nüüd proovige koodist aru saada ja leida vastav endpoint, et teha DELETE päring ja kustutada `item`.
14. Tutvuge üldse koodi ja failide struktuuriga.

#### ⭐ Kodutöö
**Koduseks** tööks jääks täiendada `UPDATE` endpointi, et oleks võimalik muuta. Üks võimalus oleks lihtsalt teha mingisugune muutus näiteks:
* Leida vastav kirje kui eksisteerib
* Suurendada näiteks kvaliteedi numbrit ühe võrra iga kord kui `UPDATE` toimub (las läheb üle 99)
* Salvestada uuesti sama item

Või lisada veidi keerulisem lahendus
* Saada body-ga kaasa JSON objekt millega tahetakse üle kirjutada
* Võib toimuda ülekirjutamine

Võib ka alternatiivina lisada skeemasse `updatedAt` ja lihtsalt uuendada seda, kui uuendus toimub :)

Seoses eelmise reedese (17.09) kodutöö mitte andmisega on vaja teha järgmised asjad:
* Tutvuda põhjalikult lingiga https://github.com/rakenduste-programmeerimine-2021/kursus/wiki/Eesrakenduse-sissejuhatus 
* Tutvuda ja läbi vaadata `Lingid abiks`
* Teha läbi seal olevad näited `input fieldiga`, et kuidas lahtrisse kirjutamisel `state` pidevalt uueneks
* Teha ka seal all pool toodud `Kodus` ülesanded läbi

**👉 Tähtaeg: 15.10.2021 (hea oleks tutvuda nende asjadega järgmiseks meie tunniks)**

### 2️⃣ 🌞 2021-09-20

2. Reacti frontendis tee kõik täpselt järgi nagu tegime Item'ga, Category'ga. Testi, et kategooriad oleksid lisatavad ja nähtavad kui GET requesti teed. Proovi teha ka CategoryType valimine < select>< option>< option>< select> abil, mis võib vabalt jäädagi ainsaks erinevuseks Item-i flowga.

Ülesehitus on vabalt valida, kas kategooriate juurde pääseb Home lehelt nupu kaudu või navbarist.

Ülesehituse näide: 
Home kõrval on nupp "Vaata kategooriaid", mis suunab CategoryList Page-le.
CategoryList page üleval on nupp "Lisa kategooria", mis suunab AddCategory Page-le. 

Lae üles Githubi ja saada meile Githubi repositooriumi link või lühike sõnum e-mailina, et kood on üleval sinu Githubis.

**👉 Tähtaeg 01.10.2021**

### 1️⃣ 🌞 2021-09-06

1. Java backendis tee kõik täpselt järgi nagu tegime Item'ga, Category'ga. Testi Postmanis.

Lae üles Githubi ja saada meile Githubi repositooriumi link.

**👉 Tähtaeg 17.09.2021**