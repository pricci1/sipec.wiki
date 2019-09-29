Existe un componente que envuelve toda la aplicación llamado *APIProvider*. Este componente permite que cualquier componente que quiera realizar algún tipo de request al backend lo pueda hacer sin tener que preocuparse del token, solo necesita llamar al método api.get o api.post según requiera:
```js
api.post(ruta_backend, payload);
```
El *APIProvider* provee una instancia de la clase API ('/lib/API.js') que actúa como [single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth), mediante el uso del [Context API](https://reactjs.org/docs/context.html) de React.

El componente que quiera hacer request debe consumir del APIProvider usando el contexto APIContext. En clases funcionales esto se puede hacer con el hook `useContext`:

```js
import React, { useContext } from "react";
import APIContext from "../APIProvider";

const myComponent = () => {
  const api = useContext(APIContext);

  ....
  const sendStuffToBackend = (payload) => {
    api.post(ruta_backend, payload);
  }
  ....
}

```