# Documento de diseño - Casos de uso

## UC-005 - Envío de insumos a sector interno

### Descripción

 Este caso de uso permite al usuario registrar en el sistema un envío de insumos a un sector del hospital.

### Precondiciones

 - El usuario debe estar logueado.

### Secuencia normal

 1. El sistema genera un formulario con opciones para seleccionar insumos y sus cantidades, para eliminar insumos pre cargados, para seleccionar el sector de destino y para generar un pdf.
 2. El usuario agrega y elimina insumos según su conveniencia, modifica las cantidades de los mismos, selecciona el sector al que se enviarán los insumos y por último confirma el envío del formulario.
 3. El sistema valida los datos ingresados y registra el envío.

### Postcondiciones
 - El sistema obtiene un nuevo envío a un sector.

### Excepciones

#### Excepción paso PASO 3
 Si la cantidad cargada de un insumo supera al stock actual de dicho insumo

 1. El sistema emite un mensaje de alerta y restablece el formulario.
 2. El caso de uso queda sin efecto.
