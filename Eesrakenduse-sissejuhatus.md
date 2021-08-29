# Lingid abiks:
* [Getting started React docs](https://reactjs.org/docs/getting-started.html)
* [React for beginners by Tania Rascia](https://www.taniarascia.com/getting-started-with-react/)
* [React for designers](https://reactfordesigners.com/)
* [Main concepts step by step (starting with Hello World)](https://reactjs.org/docs/hello-world.html)

Installida browseris **React Developer Tools** ja saame sellega hiljem vaadata, kuidas meie state/props muutub.

# Ülesseadmine
Webpack ja projekti üles seadmine https://github.com/facebook/create-react-app

## JSX ja kuidas pealt näha htmli `<h1>Hello World</h1>` muutub javascriptiks
* Tagataustal muudetakse see React.createElement 'iks. Saate proovida [https://babeljs.io/](https://babeljs.io/) ja "Try it out" ja vasakule poole panna `<h1>Hello World</h1>` ja paremalt poolt on näha `React.createElement("h1", null, "Hello World");`

# Tunnitöö

## Muudame `App.js` faili
* Avada `App.js` ja muuta sisu vastavaks:
```javascript
import React from 'react';
import './App.css';

function App() {
  return (
    <div className="App">
    </div>
  );
}

export default App;
```
Miks on className camelCaseina? "class is a keyword in javascript and JSX is an extension of javascript. That's the principal reason why React uses className instead of class."

Miks me jätame `<div className="App"></div>` alles? Kuna Reacti komponentidel on vaja parent elementi, antud juhul see div jääb meil parentiks. 
Kui panna mitu `<div>` elementi ühele tasemele, siis ta peaks viskama ka errori, et peab olema parent element, selleks on mitu võimalust. 
1. Jätta mingisugune html element parentiks (nagu meil praegu on)
2. Tekitada enne ja pärast <React.Fragment> (aga hetkel muutub ka see, et ei ole enam ekraani keskel, mis on okei)
```javascript
function App() {
  return (
    <React.Fragment>
    </React.Fragment>
  );
}
```
3. Või silmale ilusamalt võib lisada ka tühja teemantsulgudega <> </>
```javascript
function App() {
  return (
    <>
    </>
  );
}
```

* Siis lisada näiteks üks h1, et vaadata, kas kõik ikka töötab ilusasti
```javascript
function App() {
  return (
    <div className="App">
      <h1>Hello World</h1>
    </div>
  );
}
```

* Kuid selleks, et mitte muuta App faili, tekitame uue komponendi, selleks:
1. Loo uus kausta `src` kaust `components` ehk näeks välja: `src/components`
2. Sinna kausta loo fail `Greetings.js`
3. Mine `App.js` faili ja pärast `import React from 'react';` kirjuta: `import Greetings from "./components/Greetings"` (.js ei pea lisama, ta tunneb ise ära)
4. Seejärel lisa parent elemendi sisse ka `Greetings` komponent, et seda kuvataks (see on normaalne, et tekib error, kuna meil ei ole veel Greetings faili)
```javascript
function App() {
  return (
    <div className="App">
      <Greetings/>
    </div>
  );
}
```
Võib ka kirjutada `<Greetings></Greetings>` kuid antud näite puhul meil ei ole seda vaja, seda kirjeldame hiljem, milleks võib kasutada

## Muudame `src/components/Greetings.js` faili
1. Lisame kohe `import React from 'react';` kõige üles
2. Samuti hetkel lisame kõige alla `export default Greetings`
3. Seejärel käime läbi alguses, kuidas React patternid container/view container/presentation smart/dumb meile üle kandub - antud juhul meie `Greetings.js` on view/presentation/dumb komponent, sest ta ei tee mitte midagi

### Proovime läbi klassidega (korraks näitan ka milline on kogu fail, aga muutma hakkame ainult seda keskmist osa, algus ja lõpp jäävad)
* Klassidega, kus extendime `React.Component 'i` võimalik on ka kirjutada `extends Component`, aga siis tuleb täiendada `import` rida järgmiselt: ``import React, { Component } from 'react';``
```javascript
import React from "react"

class Greetings extends React.Component {
  render(){
    return <h1>Greetings</h1>
  }
}

export default Greetings
```
* Saab ka arrow funktsiooniga veidi lühemaks teha see (lisasin ka importi `{ Component }` juurde vaata eelmise punkti selgitust)
```javascript
class Greetings extends Component {
  render = () => <h1>Greetings</h1>
}
```
* Funktsiooniga saab sama asja saavutada järgmiselt:
```javascript
function Greetings(){
  return <h1>Greetings</h1>
}
```
* Nagu aru saada, saab teha ka arrow funktsiooniga lühemalt:
```javascript
const Greetings = () => <h1>Greetings</h1>
```

### Siin oli koht, kus inimesed jaotati breakout roomidesse ja igal ühel oli vaja teha enda uus komponent `src/components` kausta ning lisada see samale tasemele `App.js` failis ning pärast kontrollisime, kuidas kellelgi välja tuli

## Järgmisena loome ühe näite, kus me tekitame mingisuguse `state`i, et saada informatsiooniga ringi käia (lugeda, kirjutada, muuta). Klassi puhul on meil `state` kättesaadav läbi `this.state` ja state on objekt. 

Lisame `<h1>` elemendile onclick funktsionaalsuse ja Reactis on ta camelCaseina ehk `onClick`

Samuti on `onClick={this.increaseCounter}` tähtis just nii ja mitte `onClick={this.increaseCounter()}` muidu iga renderdusega ta kutsub kohe seda funktsiooni välja ja siis toimub re-render ja saate `Error: Maximum update depth exceeded.`

Reactis funktsioone ja muutujaid on võimalik kätte saada loogeliste sulgudega ehk näteisk järgmises näites on `{this.state.counter`.
**NB!** Me ei muuda `this.state.counter`it käsitsi ehk ei kirjuta ka järgmist `this.setState({ counter: this.state.counter++ })` kuna see samuti suurendab `this.state.counter`it. Selleks on vaja meil kasutada funktsiooni `this.setState()`, kuid antud juhul see esimene kood meil ei hakka tööle ja viskab errori: **`TypeError: can't access property "setState", this is undefined`**
* Klassiga ilma `constructor()`ita
```javascript
class Greetings extends Component {
  state = {
    counter: 0
  }

  increaseCounter() {
    this.setState({ counter: this.state.counter + 1 })
  }

  render(){
    return <h1 onClick={this.increaseCounter}>Greetings counter {this.state.counter}</h1>  }
}
```

**Miks ta viskab selle errori?** See on JSi omapära, kus this käitub erinevalt kui teistes keeltes, kuna JSis on tähtis ka, et kust kohast midagi välja kutsutakse, ehk võib öelda, et this muutub pidevalt. Antud juhul sealt, kus kutsutakse seda välja, ei ole `setState` funktsioon kättesaadav ehk `undefined`. Selle lahendamiseks on mitu võimalust:
1. Lisada konstruktor (ja `super()` calli) ja kirjutada sinna `this.increaseCounter = this.increaseCounter.bind(this)` ehk bindime this-i ära selle funktsiooni puhul olenemata, kes seda kusagilt kutsub.
```javascript
class Greetings extends Component {
  state = {
    counter: 0
  }

  constructor(){
    super()
    this.increaseCounter = this.increaseCounter.bind(this)
  }

  increaseCounter() {
    this.setState({ counter: this.state.counter + 1 })
  }

  render(){
    return <h1 onClick={this.increaseCounter}>Greetings counter {this.state.counter}</h1>  }
}
```
Kuid peaks ütlema, et see lahendus on tülikas ja selle jaoks ongi püütud edasi liikuda ja luua paremaid võimalusi
2. Teine võimalus on muuta `increaseCounter()` funktsioon arrow funktsiooniks ja see on hea lahendus, mida kasutada.
```javascript
class Greetings extends Component {
  state = {
    counter: 0
  }

  increaseCounter = () => {
    this.setState({ counter: this.state.counter + 1 })
  }

  render(){
    return <h1 onClick={this.increaseCounter}>Greetings counter {this.state.counter}</h1>  }
}
```
Veel on võimalusi, kuid piirduks praegu nendega.
* Klassiga on võimalik state kirjutada ka konstruktori sisse:
```javascript
class Greetings extends Component {
  constructor(){
    super()
    this.state = {
      counter: 0
    }
  }

  increaseCounter() {
    this.setState({ counter: this.state.counter + 1 })
  }

  render(){
    return <h1 onClick={this.increaseCounter.bind(this)}>Greetings counter {this.state.counter}</h1>      
  }
}
```

Nüüd teeme sama asja (arrow) funktsioonidega ja hook'idega:
1. Selleks muuda/täienda üleval `import` rida vastavalt: `import React, { useState } from "react"`. Toimub `useState`iga initial value paika panemine ehk antud juhul `0` (võib ka olla string, boolean, array jne)
```javascript
const Greetings = () => {
  const [counter, setCounter] = useState(0)

  return <h1 onClick={() => setCounter(counter+1)}>Greetings counter {counter}</h1>
}
```
**NB!** Siin samamoodi kui kirjutada kohe funktsiooni `onClick`i (`onClick={setCounter(counter+1)}`) siis saate errori `Error: Too many re-renders. React limits the number of renders to prevent an infinite loop.`, kuna ta kutsub pidevalt seda funktsiooni kohe välja kui render käib ja iga kord see kutsub omakorda uue renderi välja.

Ideaalis neid funktsioone võiks kirjutada eraldi, aga teeme seda järgmistel tundidel, hetkel näidete põhjal näidatuna on lihtsalt ilma eraldi funktsioonideta.

Miks on selle nimi "React hooks"? React docsis on hea kirjeldus selle kohta, et "Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes." 

Mis asjad on lifecycles? Lifecycles on klasside puhul arusaadavam, näiteks on `render()` üks lifecycle meetod, veel on populaarsemad `componentDidMount()`, `componentDidUpdate()`, `componentWillUnmount()`.
![](https://i2.wp.com/programmingwithmosh.com/wp-content/uploads/2018/10/Screen-Shot-2018-10-31-at-1.44.28-PM.png?resize=1024%2C567&ssl=1)

Millal neid kasutada? 
* `componentDidMount()` näiteks võib kasutada kui Sul weather-app, kus kui kliendil on Sinu leht laetud (mounted), siis ta fetchib APIst informatsiooni temperatuuride kohta. 
* `componentDidUpdate()` näiteks kui vaja midagi kontrollida iga kord kui komponent ennast uuendab, näiteks mingisuguste andmete kaasaegsust
* `componentWillUnmount()` näiteks kui oled lisanud `componentDidMount()`iga mingisuguse eventListeneri ja kui klient navigeerib ära lehekülje pealt, siis võetakse eventListenerid ära.

Meie selles aines käsitleme `hook`e ehk hakkame rohkem kasutama `useEffect`i, mis on palju dünaamilisem ja lahendab probleeme, mida te hetkel ei tea, et eksisteerivad.

## Järgmine tähtis teema on `props` (properties)
* Komponentidele on võimalik kaasa anda `props`e lisaks näiteks `href`, `src`, jne-le.
* `App.js`-is tehke vastav muudatus:
`<Greetings/>` asemel kirjutage `<Greetings name={"Raimo"}/>`
* Klasside puhul saab antud `name` propsi kätte `this.props.name`
```javascript
class Greetings extends React.Component {
  state = {
    counter: 0
  }

  increaseCounter = () => {
    this.setState({ counter: this.state.counter + 1 })
  }

  render(){
    return <h1 onClick={this.increaseCounter}>Greetings {this.props.name}, counter {this.state.counter}</h1>  }
}
```
* Arrow funktsiooniga saab kahel viisil:
1. Tavalist viisi
```javascript
const Greetings = (props) => {
  const [counter, setCounter] = useState(0)

  return <h1 onClick={() => setCounter(counter+1)}>Greetings {props.name}, counter {counter}</h1>
}
```
2. Mugavamalt ja soovitataval viisil kui juba argumentide juures deconstructida
```javascript
const Greetings = ({ name }) => {
  const [counter, setCounter] = useState(0)

  return <h1 onClick={() => setCounter(counter+1)}>Greetings {name}, counter {counter}</h1>
}
```
või pikemalt:
```javascript
const Greetings = (props) => {
  const [counter, setCounter] = useState(0)
  const { name } = props;

  return <h1 onClick={() => setCounter(counter+1)}>Greetings {name}, counter {counter}</h1>
}
```

### Samuti lisaks jõudsime natuke käsitleda ühte viisi, kuidas toimib `conditional rendering`, samuti kuidas saada peita/näidata informatsiooni läbi boolean väärtuse muutmise ja kuidas selle kuvamine käib (see on see conditional rendering). Lisaks dünaamiliselt muuta mingisugust välja väärtust.
```javascript
const Greetings = ({ name }) => {
  const [counter, setCounter] = useState(0)
  const [info, setInfo] = useState("no info")
  const [loading, setLoading] = useState(false)

  return (
    <>
      <h1>Name: {name}</h1>
      <h1>Info: {info}</h1>
      <h1>Counter: {counter}</h1>
      <input 
        type="text" 
        onChange={event => setInfo(event.target.value)}
      /><br/>
      <button onClick={() => setLoading(!loading)}>Toggle Loading true/false</button>
      { loading ? 
          <div>loading true</div>
          : 
          <div>loading false</div> 
      }
    </>
  )
}
```

Mis on üks näide, kuidas saada Reactiga mugavamalt asju teha kui vanilla javascriptiga? Võid näiteks minna `App.js` faili ja dubleerida `<Greetings name={"Raimo"}/>` paar korda ja muuta ka nime, et oleks:
```javascript
function App() {
  return (
    <div className="App">
      <Greetings name={"Raimo"}/>
      <Greetings name={"Mati"}/>
      <Greetings name={"Kati"}/>
      <Greetings name={"Mari"}/>
    </div>
  );
}
```

Mida see tegi? Nüüd on iga `Greetings` komponendil enda individuaalne `state` ehk igal ühel on enda informatsioon ja enda counter ja saab enda true/false toggelida.

### Kodus
* Lugege kindlasti React docsi algusest natuke, et rohkem aru saada, seal on väga hästi kõik kirjeldatud, et mida kasutada ja miks või miks mitte. 
* Luua 1-2 komponenti juurde, kus te annate mingisuguseid `props` kaasa ja kuvate seda informatsiooni või teete mingisuguseid arvutusi.
* Proovige ise luua ka mingisugune `conditinal rendering`, kas `ternary operator`iga või `short-circuit` operaatoriga `(&&, ||)`. React docsist quote: `"It works because in JavaScript, true && expression always evaluates to expression, and false && expression always evaluates to false."`

(Raimo Pregel)