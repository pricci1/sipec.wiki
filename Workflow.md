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

### Algunos estándares y buenas prácticas:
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
### Commitizen
