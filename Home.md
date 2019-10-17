Ver menú lateral ------------------------------->

Sistema de Información Pecuaria
===============================
[CodeSandbox](https://codesandbox.io/s/github/pricci1/sipec)
## Uso
### Requisitos previos
- [Node](nodejs.org) 10.16.x+
- npm 6.x.x+

### Instalar
- Clonar repo: `git clone https://github.com/pricci1/sipec.git`
- Dentro del path del repo: `npm install`

### Iniciar dev server
`npm run dev`
#### Iniciar dev server con login desactivado
`npm run dev-nl`
> Si están trabajando en un branch no actualizado con master desde que se introdujo esta feature:
>
> `git cherry-pick e92cde03ed01f220fd0e6f122a210cb1645471b4` 

## Setup recomendado
### [VS Code](https://code.visualstudio.com/)
#### Extensiones necesarias
- ESLint `dbaeumer.vscode-eslint`
- Prettier `esbenp.prettier-vscode`
#### Extensiones recomendadas
- React Hooks Snippets `alduncanson.react-hooks-snippets`
- TabOut `alduncanson.react-hooks-snippets`
- Bracket Pair Colorizer 2 `alduncanson.react-hooks-snippets`
#### VS Code config
> `ctrl + shift + p` > `json settings`
```json
    "editor.formatOnSave": true,
    "prettier.requireConfig": true,
```
