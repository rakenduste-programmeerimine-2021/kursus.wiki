## 1. Tarkvara
Paigalda endale algse keskkonna käivitamiseks vajaminev tarkvara

* [Node.js](https://nodejs.org/en/)
* [Docker](https://www.docker.com/)
* [Postman](https://www.getpostman.com/apps)
* [IntelliJ Ultimate](https://www.jetbrains.com/idea/download)
* [MongoDB Compass](https://www.mongodb.com/products/compass)

Koodiredaktoriks kasuta seda, mis rohkem meeldib nt [vscode](https://code.visualstudio.com/).
Java koodiredaktoriks kasuta IntelliJ Ultimate

## Abikäsud

**Uuesti build**
1. `docker-compose build --no-cache SERVICE_NAME`
```
docker-compose.yml

services:
  app: <----------- SERVICE_NAME
```

**Loendid**
1. `docker image ls` - kõik image'id
1. `docker ps` - kõik aktiivse konteinerid
1. `docker ps -a` - kõik konteinerid

**Konteinerisse ühenduse loomine**
1. `docker exec -it CONTEINER_NAME_OR_ID bash` - '-it' võimaldab käsurida kasutada

**Kustutamine**
1. `docker rmi IMAGE_NAME_OR_ID` - ühe või mitme image'i kustutamine, lisa tühikuga järjest lõppu
1. `docker rm CONTEINER_NAME_OR_ID` - ühe või mitme conteiner'i kustutamine, lisa tühikuga järjest lõppu

**Ilma otsese konsoolita**
1. `docker-compose up -d` - detached mode (võib konsooli kinni panna)
1. `docker logs -f CONTEINER_NAME_OR_ID` - eraldi konsoolist konteineri logi (-f tähistab follow)

**Kustuta kõik konteinerid ja image'id**
1. `docker stop $(docker ps -a -q)`
1. `docker rm $(docker ps -a -q)`
1. `docker rmi $(docker images -a -q)`

Veel põnevat lugemist **[How To Remove Docker Images, Containers, and Volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes)**

# Ülesanne
* Proovi panna tööle mongoDB andmebaas [docker hub mongo](https://hub.docker.com/_/mongo) ja vaadata kas saad sinna ligi, nt kasutades https://www.mongodb.com/products/compass tarkvara

(Romil Rõbtšenko)