# Documento de diseño - Casos de uso

## UC-005 - Envío de insumos a sector interno

### Descripción

 Este caso de uso permite al usuario registrar en el sistema un envío de insumos a un sector del hospital.

### Precondiciones

 - El usuario debe estar logueado.

### Secuencia normal

 1. El sistema muestra un selector de insumos, uno para el sector de destino, una opcion de descarga de pdf y una opcion de guardar pedido.
 2. El usuario selecciona selecciona los insumos que va a enviar
 3. El sistema va mostrando tuplas de insumos a medida que el usuario las va selecctionando. Cada tupla tontiene una etiqueta con el nombre del insumo, un campo con la cantdad quese desea enviar del mismo, y un icono  de eliminacion por tupla.
 4. El usuario completa el formulario y guarda los cambios.
 5. El sistema valida los datos ingresados y registra el envío.

### Postcondiciones
 - El sistema obtiene un nuevo envío a un sector.
 - El stock de los insumos especificados en el envio se decrementan en funcion de las cantidades definidas.

### Excepciones

#### Excepción paso PASO 5
 Si la cantidad cargada de un insumo supera al stock actual de dicho insumo

 1. El sistema emite un mensaje de alerta y restablece el formulario.
 2. El caso de uso queda sin efecto.
