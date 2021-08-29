[npm](https://www.npmjs.com/)

[nvm](https://github.com/nvm-sh/nvm)

Projekti alustamiseks käsk
```
npm init

npm init -y <--------- kiirversioon
```

Package'ite paigaldus
```
npm i -S packageName <--------- paigaldab dependency
npm i -D -S packageName <--------- paigaldab dev dependency

npm i -g packageName <--------- paigaldab globaalselt
```

Vajalik on lisada `.gitignore` fail nt sellise sisuga
```
node_modules
npm-debug.log
.env
.DS_Store
```