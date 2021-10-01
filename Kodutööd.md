## Kodutööd

#### 2021-09-06

1. Java backendis tee kõik täpselt järgi nagu tegime Item'ga, Category'ga. Testi Postmanis.

Lae üles Githubi ja saada meile Githubi repositooriumi link.

Tähtaeg 17.09.2021

#### 2021-09-20

2. Reacti frontendis tee kõik täpselt järgi nagu tegime Item'ga, Category'ga. Testi, et kategooriad oleksid lisatavad ja nähtavad kui GET requesti teed. Proovi teha ka CategoryType valimine < select>< option>< option>< select> abil, mis võib vabalt jäädagi ainsaks erinevuseks Item-i flowga.

Ülesehitus on vabalt valida, kas kategooriate juurde pääseb Home lehelt nupu kaudu või navbarist.

Ülesehituse näide: 
Home kõrval on nupp "Vaata kategooriaid", mis suunab CategoryList Page-le.
CategoryList page üleval on nupp "Lisa kategooria", mis suunab AddCategory Page-le. 

Lae üles Githubi ja saada meile Githubi repositooriumi link või lühike sõnum e-mailina, et kood on üleval sinu Githubis.

Tähtaeg 01.10.2021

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
9. Nüüd tehke `POST` päring `localhost:8081/api/item/create` pihta ja peaksite saama vastuseks `yay`
10. Kontrollige nüüd `MongoDB Compassiga`, kas `if18` andmebaasi (või kui te ära muutsite, ja saate seda veel muuta `docker-compose.yml` failis `MONGODB_URI` väärtuses `mongodb://root:root@mongo/if18?authSource=admin` kohta kus asub `if18`) tekkis `collection` nimega `items` ja kas seal on tekkinud kirje. Kui ei, võib uuesti teha päring selle endpoindi kohta, siis uuesti kontrollida.
11. ...