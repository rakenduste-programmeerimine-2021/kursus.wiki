## Kodutööd

#### 2021-09-06

1. Front-end kujundus Reactis. Katseta ja otsi iseseisvalt kuidas erinevaid elemente kujundada. Vaata, kuidas kujundamise menüüriba (navbar).

Lae üles Githubi readme.md faili pildid kuidas rakenduse kujundasid ja saada Githubi repositooriumi link. Ilma piltideta repositooriumi readme-s kodutööd esitatuks ei loeta.

Tähtaeg 25.10.2021 loengu ajaks

#### 2021-10-01
##### Tunnitöö:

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

Tähtaeg: 15.10.2021 (hea oleks tutvuda nende asjadega järgmiseks meie tunniks)

#### 2021-09-20

2. Reacti frontendis tee kõik täpselt järgi nagu tegime Item'ga, Category'ga. Testi, et kategooriad oleksid lisatavad ja nähtavad kui GET requesti teed. Proovi teha ka CategoryType valimine < select>< option>< option>< select> abil, mis võib vabalt jäädagi ainsaks erinevuseks Item-i flowga.

Ülesehitus on vabalt valida, kas kategooriate juurde pääseb Home lehelt nupu kaudu või navbarist.

Ülesehituse näide: 
Home kõrval on nupp "Vaata kategooriaid", mis suunab CategoryList Page-le.
CategoryList page üleval on nupp "Lisa kategooria", mis suunab AddCategory Page-le. 

Lae üles Githubi ja saada meile Githubi repositooriumi link või lühike sõnum e-mailina, et kood on üleval sinu Githubis.

Tähtaeg 01.10.2021

#### 2021-09-06

1. Java backendis tee kõik täpselt järgi nagu tegime Item'ga, Category'ga. Testi Postmanis.

Lae üles Githubi ja saada meile Githubi repositooriumi link.

Tähtaeg 17.09.2021