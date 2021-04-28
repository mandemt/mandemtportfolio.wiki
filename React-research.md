## React


React runt in de browser. Een normale server stuurt aangevraagde bestanden naar de client. 
Met react bouw je een single page app, alle javascript code die gestuurd wordt, wordt ingeladen door de browser in plaats van de server. Dit zorgt voor een hogere snelheid.

Voor het maken van routes is een extra package nodig. 

React wordt gebruikt om een structuur te krijgen in je user interface. Je kunt onderdelen uit javascript opnieuw gebruiken en eigen data geven. 

JSX wordt gebruikt om dynamische HTML te schrijven. De DOM kan worden geupdate zonder de pagina opnieuw te laden. Met andere servers zoals express, moet je de pagina opnieuw laden om iets van CRUD terug te kunnen zien in de browser.

Met React zie je de user interface als losse onderdelen zodat je weet waar welke aanpassing gedaan kan worden.



Voor het herhaaldelijk gebruiken van componenten wordt een class gebruikt.

Allereerst wordt een pagina gerenderd in de javascript code. Dit gebeurt zo:

```js

render() {
return (
<h1>html pagina </h1>
);
}

```

Om de componenten in te laden doe je dit:

```js
export default class className extends Compontent{
<h1> wat er in dit compontent zit </h1>
}
```

De compontenten hebben een state. Je kunt dan bepalen hoe een component zich gedraagt. Als de state global of app is, geldt het voor alle componenten.

React hooks are functions that let us hook into the react state and lifecycle features from function components.
useState
useEffect
useContext
useReducer etc.

In JSX gebruik je in plaats van class className. 

### React app creeeren

Een pagina die gerender wordt heeft de volgende opbouw:

```js

function App() {

return(
/* alle html code. Er kan ook javascript in de HTML code gezet worden zodat deze variabelen gerenderd  en beïnvloed worden. /*
)
}


```

voor componenten doe je 
```js
import Componentnaam from bestemming
```

Zo kun je dus ook dynamische elementen weergeven als een h1 met daarin de titel van de pagina.

### styling

Styling kan zowel inline als buiten de elementen. inline gaat als volgt:

```js


<h1 style={{padding:0})> titel </h1>
```

Buiten de elementen:
```js
const h1style = { padding:0}

<h1 style={h1style}> titel </h1>
```