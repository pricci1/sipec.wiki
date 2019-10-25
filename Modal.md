El modal está implementado como un custom hook `useModal`.

> Si no está actualizados con master, agregarlo en otra branch: 
> `git cherry-pick a6b169ea90c57a151e1f98abd83d33ddf1cc7c41`

## Uso modal
```js
...
import useModal from "../Modal"; // Modal está en src/components/Modal

const MyComponent = () => {
  // obtenemos el componente modal, en este caso le cambio el nombre a 'Modal'
  const { modal: Modal, modalIsOpened, toggleModal } = useModal();

  return (
    <>
      <button onClick={toggleModal}>
        Boton para abrir el modal
      </button>
      {modalIsOpened && (
        <Modal>
          <h1>Contenido del modal...</h1>
          <p>...más cosas dentro del modal</p>
        </Modal>
      )}
    </>
  );
}
```
## Como se ve
![modal](https://i.snipboard.io/yOnmAE.jpg)
