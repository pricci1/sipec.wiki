El modal está implementado como un custom hook `useModal`.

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
