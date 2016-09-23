> Este es un párrafo de ayuda para guiar en la confección del documento de especificación de requerimientos.
El documento finalizado no debería contener ninguno de los párrafos de ayuda.

# Especificación de requisitos de software
**Proyecto: NOMBRE+DEL+PROYECTO**

# 1. Introducción
> En esta sección se encuentra el texto introductorio sobre el documento de especificación de requisitos de software

## 1.1. Propósito
> Esta sección define el propósito del documento de especificación de requisitos

## 1.2. Alcance
> Esta sección especifica el alcance del documento, es decir, a qué perfil de lector está dirigido y la cobertura temática del mismo

## 1.3. Personal involucrado
> Esta sección define el personal involucrado en el desarrollo del documento y el proyecto de software en general

## 1.4. Definiciones acrónimos y abreviaturas
> Esa sección contiene definiciones de términos técnicos o específicos del dominio para evitar ambig&uuml;edades

## 1.5. Referencias
> Esta sección contiene referencias a otros documentos o bibliografía relacionada. Un ejemplo es la referencia al estándar IEE 830.

## 1.6. Resumen
> Esta sección contiene un resumen del contenido del documento

# 2. Descripción general

## 2.1. Perspectiva del producto
> Esta sección describe las características generales del producto de software a desarrollar

**Se trata de un producto diseñado para funcionar de manera totalmente independiente a otros sistemas. No forma parte de un sistema mayor.**

## 2.2. Funcionalidad del producto

 - El sistema permitirá incorporar nuevos insumos.
 - El sistema permitirá modificar insumos existentes.
 - El sistema permitirá eliminar insumos existentes.
 - El sistema permitirá ver listados los insumos existentes.

 - El sistema permitirá registrar el envío de insumos desde el lugar de trabajo, hasta alguno de los sectores.

 - El sistema permitirá realizar pedidos de insumos a un proveedor.
 - El sistema permitirá cargar insumos correspondientes a un pedido hecho a un proveedor .

 - El sistema permitirá modificar de forma manual el stock de un insumos.

 - El sistema permitirá agregar proveedores.
 - EL sistema permitirá modificar proveedores.
 - El sistema permitirá agregar sectores.

 - El sistema permitirá listar los pedidos enviados a los sectores.
 - El sistema permitirá listar los pedidos hechos a proveedores.
 - El sistema permitirá cerrar los pedidos hechos a proveedores.

 - El sistema permitira ver estadistica de entrada y salida de insumos.
 - El sistema indicara cuando un un articulo quede con stock critico.
 - El sistema modificara automáticamente el stock de los insumos.

**El sistema permitirá incorporar nuevos insumos, como así también modificar, eliminar y listar los insumos existentes.
El stock de los insumos se modificará de forma automática cuando se realicen ingresos y egresos, pero permitirá al usuario modificarlo de forma manual. También se informará al usuario cuando un insumo quede con stock crítico.
El sistema permitirá llevar un registro de los pedidos realizados desde los distintos sectores, y de los pedidos realizados a un proveedor.
El usuario podrá realizar listados sobre los insumos existentes, los pedidos  hechos desde los sectores, los pedidos hechos a proveedores, y también podrá visualizar estadísticas de entrada y salida de insumos.
El usuario podrá agregar y modificar proveedores, como así también agregar y modificar sectores.**

## 2.3. Características de los usuarios
> Esta sección especifica los perfiles, formación y actividades de los usuarios que utilizarán la aplicación

**Tipo de usuario:** Administrador  
**Formación:**       
**Actividades:**     Podrá utilizar todas las funcionalidades que permite realizar el sistema. 

## 2.4. Restricciones
> Esta sección contiene cualquier restricción o aclaración técnica o relacionada con el proceso de desarrollo que valga la pena aclarar (interacción con otro sistema, tecnología específica a utilizar, etc)

**El sistema será desarrollado con el lenguaje de programación PHP (utilizando framework Symfony versión 2.8). Para la gestión de la base de datos se utilizará MySQL. Para el diseño del lado del cliente se utilizará Bootstrap.
Debe ejecutarse en navegadores web, sin necesidad de tener acceso a internet, que soporten PHP 5.6 HTML 5 y CSS 3.
El sistema puede ejecutarse en cualquier sistema operativo.**

## 2.5. Suposiciones y dependencias
> Esta sección contiene cualquier suposición que sea necesario asumir para asegurar que el desarrollo y la puesta en producción no tenga problemas. Por ejemplo se pueden mencionar los requisitos que debe tener el hardware donde se ejecutará el sistema y el hecho de que la infraestructura de hardware deberá estar disponible al momento de la instalación

**Para el correcto funcionamiento del sistema, se deberá poseer un servidor web que tenga instalado HTTP Apache 2.4 y navegadores que soporten la versión utilizada de PHP.**

## 2.6. Evolución previsible del sistema
> Esta sección contiene información sobre futuras mejoras que quedan por fuera del proyecto actual pero que pueden ser integradas mas adelante

**El sistema está desarrollado de forma tal que se puedan agregar funcionalidades en un futuro.**

# 3. Requisitos específicos

## 3.1. Requisitos funcionales
> Esta sección contiene el listado de los requisitos funcionales del proyecto. Cada requisito debe estar codificado con el prefijo ```RQF-``` y un valor numérico incremental.

 - **[RQF-001]** - El sistema permitirá incorporar nuevos insumos a los ya precargados, que servirán para ser referenciados en los futuros envíos y pedidos.
 - **[RQF-002]** - El sistema permitirá modificar insumos existentes, esto nos permitirá cambiar el stock actual, minimo, ideal y el nombre de cualquier insumo, en caso de ser necesario.
 - **[RQF-003]** - El sistema permitirá eliminar insumos existentes, los insumos podrán ser eliminados parcialmente, ya no aparecerán en los listados de insumos, pero serán conservados para referenciar estadísticas pasadas.
 - **[RQF-004]** - El sistema permitirá ver listados los insumos existentes, el listado mostrara el nombre del producto junto a su código, stock actual, stock mínimo y stock ideal.

 - **[RQF-005]** - El sistema permitirá registrar el envío de insumos desde el lugar de trabajo, hasta alguno de los sectores, en estos envíos se registraran el sector a donde van, el responsable del sector, y la lista de insumos q hayan sido requeridos, junto a la cantidad enviada de cada insumo.

 - **[RQF-006]** - El sistema permitirá realizar pedidos de insumos a un proveedor, en los pedidos se deberán especificar el proveedor al q se realiza el pedido, una lista de insumos con la cantidad necesitada de cada uno.
 - **[RQF-007]** - El sistema permitirá cargar insumos correspondientes a un pedido hecho a un proveedor, como la cantidad de productos recibidos de los proveedores puede ser distinta a la solicitada, se permitirá registrar la cantidad de productos recibida en el pedido correspondientes, ya creados con anterioridad.

 - **[RQF-008]** - El sistema permitirá modificar de forma manual el stock de un insumos, se podrá modificar el stock actual de cualquier insumo.

 - **[RQF-009]** - El sistema permitirá agregar proveedores, sera necesario registrar el nombre del proveedor, una descripción e información de contacto.
 - **[RQF-010]** - EL sistema permitirá modificar proveedores, se podrán modificar cualquiera de los datos pertenecientes a un proveedor existente.
 - **[RQF-011]** - El sistema permitirá agregar sectores, sera necesario registrar el nombre del del sector, una descripción y una lista de responsables del mismo.

 - **[RQF-012]** - El sistema permitirá listar los pedidos enviados a los sectores, se mostrara un listado con el nombre del sector al que fue enviado el pedido, el responsable q solicito el envío, la fecha y hora del envío, y la opción de acceder a los detalles del mismo, para ver los insumos enviados juntos a su cantidad.
 - **[RQF-013]** - El sistema permitirá listar los pedidos hechos a proveedores, se mostrara un listado con el nombre del proveedor, la fecha del pedido, si el pedido fue cerrado o esta pendiente, y la opción de acceder a el detalle, donde se verán los insumos involucrados, la cantidad solicitada, y recibida(en caso de que el pedido este cerrado) de cada insumo.
 - **[RQF-014]** - El sistema permitirá cerrar los pedidos hechos a proveedores, se podrá abrir un pedido realizado a un proveedor (no cerrado) y se podrá completarla cantidad recibida de cada insumo solicitado. 

 - **[RQF-011]** - El sistema permitirá ver estadística de entrada y salida de insumos, sera necesario indicar un rango de fechas y un insumo en especial, el sistema mostrara estadísticas sobre la entrada y la salida  hacia los sectores de dicho insumo
 - **[RQF-011]** - El sistema indicara cuando un un articulo quede con stock critico, el sistema poseerá un indicador en la interfaz principal q advertirá sobre la existencia de productos por debajo del stock mínimo, se podrá acceder a el detalle para ver q productos están por debajo del stock mínimo, y su stock.
 - **[RQF-011]** - El sistema modificara automáticamente el stock de los insumos, frente a cualquier operación que requiera una salida o entrada de insumos.

## 3.2. Requisitos no funcionales
> Esta sección contiene el listado de los requisitos no funcionales del proyecto. Cada requisito debe estar codificado con el prefijo ```RQN-``` y un valor numérico incremental.

 - **[RQN-001]** - [Descripción del requisito no funcional]
 - **[RQN-002]** - [Descripción del requisito no funcional]
 - **[RQN-003]** - [Descripción del requisito no funcional]


