Existe un componente que envuelve toda la aplicación llamado *APIProvider*. Este componente permite que cualquier componente que quiera realizar algún tipo de request al backend lo pueda hacer sin tener que preocuparse del token, solo necesita llamar al método api.get o api.post según requiera:
```js
api.post(ruta_backend, payload);
```
El *APIProvider* provee una instancia de la clase API ('/lib/API.js') que actúa como [single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth), mediante el uso del [Context API](https://reactjs.org/docs/context.html) de React.

El componente que quiera hacer request debe consumir del APIProvider usando el contexto APIContext. En clases funcionales esto se puede hacer con el hook `useContext`:

```js
import React, { useContext } from "react";
import APIContext from "../../APIProvider"; // <--- IMPORTO EL CONTEXTO

const myComponent = () => {
  const api = useContext(APIContext);  // <--- OBTENGO LA INSTANCIA DE LA API

  ....
  const sendStuffToBackend = (payload) => {
    api.post(ruta_backend, payload);  // <--- USO
  }
  ....
}

```

Probablemente las operaciones que deben realizar al enviar u obtener cosas del backend se empiecen a complejizar o deben ser reutilizadas, por lo que convenga agrupar todas en una archivo aparte (que no es un componente de React):

```js
// en ./components/Diio/DiioAPI.js

export const getAllDiios = async apiInstance => {
  await apiInstance.get(...);
  ...
};

export const getDiiosRange = (apiInstance, from, to) => {
  apiInstance
    .get(...)
    .then(...);
  ...
};

export const postDiio = async (apiInstance, diio) => {
  await apiInstance.post(...);
  ...
};

export const anotherThingYouCanDoWithDiios = async (apiInstance, stuff, andMore) => {
  await apiInstance.get(...);
  await apiInstance.post(...);
  ...
};
```
Como `DiioAPI.js` no es un componente, no puede consumir del proveedor de un contexto, por ende no puede recibir una instancia de la API por si solo. Por esto es necesario que uno le pase la instancia de la API al utilizar alguna de las funciones en un componente:

```js
import React, { useContext, useState } from "react";
import APIContext from "../APIProvider";
import { getDiiosRange } "./DiioAPI";                       // <--- IMPORTO UTILIDADES

const Diio = () => {
  const api = useContext(APIContext);
  const [diios, setDiios] = useState([]);

  ....
  getDiiosRange(api, 1000, 1123).then(setDiios); // <--- LE PASO api
  ....
}

```