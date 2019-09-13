# Workflow (en construcción)
## [GitHub flow](https://guides.github.com/introduction/flow/)
Básicamente, cada *feature* se trabaja en su propio *branch* y cuando se quiere hacer *merge* con master se abre un "Pull Request" que va a ser aceptado/rechazado sugiriendo algún tipo de cambio.

Cada vez que se pushea a master, automáticamente se va deployear usando [TravisCI](https://travis-ci.com/pricci1/sipec). 

## Mensajes commit
Es importante que los mensajes de los commits sean significativos para que uno mismo y otros entiendan que es lo que hace dicho código.

La estructura básica de mensaje de commit es:
```
Subject: largo no superior a 86 chars
<BLANK LINE>
Body: tratar de continuar en la siguinte linea cuando un párrafo usa más de 100 chars
para que se vea bien en Github
<BLANK LINE>
Footer: explicado más abajo
```

### Algunos estándares y buenas prácticas generales:
#### Escribir el *subject* en imperativo
El mensaje del commit describe lo que el cambio *hace* y no lo que se *hizo*. Por lo tanto hay que usar imperativo, no pasado.
``` 
# Ejemplo:
Add form validation
```
> Si es aplicado, este commit va a \<mensaje\>
>
> e.g: If applied, this commit will add form validation
#### El *subject* tiene que ser un resumen de qué hace el commit
#### En el *body* se pone información adicional como: *por qué*, *para qué* y *cómo* 
``` 
# Ejemplo:
Add form validation

Using a validator that is run after the user gets out of the input or clicks the "Send" button
- You can use a list too
- Like this
```
#### En el *footer* se menciona si el commit arregla algún issue (abrieta en GitHub)
``` 
# Ejemplo:
Add form validation

Using a validator that is run after the user gets out of the input or clicks the "Send" button

Closes #22
```
GitHub automáticamente cierra el issue al detectar esa linea.
### Estándar para nuestro proyecto
> Más o menos el [Git Commit Message Conventions de Angular](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit)

El *subject* del mensajes los vamos a escribir con la siguiente estructura:
`tag(contexto): resto del subject`

Tags, según lo que hace el commit
- feat: cuando se está trabajando en un feature
- fix: arregla algún error
- docs: modifica documentación (e.g. el README)
- style: arregla el formating del código, pero no se cambia su funcionalidad 
- refractor: se refracta el código pero no cambia funcionalidad (e.g se convierte un componente de clase a función / se extrae un pedazo de código y se hace una función) 
- chore: otras cosas cómo añadir dependencias

Contexto: generalmente el nombre del branch en que se está trabajando, que es el feature
> chore(deps): update react to version 16.9

### Commitizen

## Ejemplo Workflow
1. Se crea un branch para trabajar en la pagina principal, llamado `landing-page`
2. Se hacen modificaciones y se crea el commit: `feat(landing-page): add a meaningful title`
3. Como ya está todo listo. se crea un Pull Request a master
![PR a master](https://i.snipboard.io/PQ9xuN.jpg)
3. Se discute el PR y se sugieren cambios si es necesario. También creé un Issue como ejemplo
![](https://i.snipboard.io/vIJf8A.jpg)
4. Se arregla el problema y se pushea el cambio al mismo branch
```
fix(landing-page): typo in title

Something in the body just as example

Closes #2
```
5. Como ahora está todo bien se acepta el PR
![](https://i.snipboard.io/17cu0S.jpg)
![](https://i.snipboard.io/xXOMa8.jpg)
GitHub se da cuenta de que el último commit arreglaba el issue #2 así que lo cierra
![](https://i.snipboard.io/QewFEW.jpg)
6. Listo!
