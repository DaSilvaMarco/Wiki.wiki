## Base
React utilise le **virtualDom** contrairement à Angular et vue qui utilisent le ShadowDom

Les composants React peuvent être fonctionnels ou de class

```javascript
class MonComposant {
  constructor (props) {
    super(props)
    this.props = props;
  }
}
```

```javascript
const MonComposant = () => {
  
  return (

  );
};
```

## Hooks
Appeler les hooks toujours à la racine du composant.
Jamais de boucle avec un hook à l'intérieur.
Le nombre de hooks renvoyé doit toujours être identique.

- **useState** : 

## Create

Create a simple react app, move to directory and run localhost:3000
``` bash
npx create-react-app my-app
cd my-app
npm start
```

Create a react app with typescript
```bash
npx create-react-app my-app --template typescript
```

![](https://drive.google.com/drive/u/0/folders/1ZEDRSWO1fY2u8fHOIYYsoi38h136ZVUD)




