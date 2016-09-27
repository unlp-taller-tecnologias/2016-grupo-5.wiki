> Este es un párrafo de ayuda para guiar en la confección del documento de especificación de requerimientos.
El documento finalizado no debería contener ninguno de los párrafos de ayuda.

# Especificación de requisitos de software
**Proyecto: NOMBRE+DEL+PROYECTO**

**Proyecto: Sistema de Gestión de Insumos - Hospital "San Martín"**

# 1. Introducción
> En esta sección se encuentra el texto introductorio sobre el documento de especificación de requisitos de software

****El siguiente documento contiene información detallada respecto del sistema gestión de insumos para el Hospital "San Martín". Se trata de un documento informativo en el cual se detalla específicamente cada aspecto del sistema en cuestión.   
**Usted podrá guiarse a través de las distintas secciones para encontrar información de su interés de manera precisa.**

## 1.1. Propósito
> Esta sección define el propósito del documento de especificación de requisitos

**Se intenta que el lector pueda resolver cualquier duda o problema tocante al sistema usando éste documento. Cualquier cuestión relacionada con el funcionamiento del sistema, su propósito original y diseño, buscará ser explicada de manera relativamente profunda, con el fin de que el lector entienda y tenga en su poder información suficiente para usar el sistema y satisfacer cualquier necesidad que surga de tal uso.**

## 1.2. Alcance
> Esta sección especifica el alcance del documento, es decir, a qué perfil de lector está dirigido y la cobertura temática del mismo

**El presente documento fue realizado pensando en la provisión de información precisa acerca de los insumos que el sector "cardiología" del hospital "San Martín" tiene físicamente en su poder y almacena y distribuye a distintos sectores del mismo hospital. Así también se busca facilitar la información de los pedidos de insumos a proveedores que se realizan; y los envíos de insumos a sectores del mismo hospital.**      
**Además se pretende suministrar información pertinente al stock de dichos insumos de manera exacta y automática.**

## 1.3. Personal involucrado
> Esta sección define el personal involucrado en el desarrollo del documento y el proyecto de software en general

**Las personas trabajando en éste documento son:**
 - Amaro Darchez
 - Leandro Chorolque
 - Milton Sosa
 - Ricardo Gamarra

**Las personas trabajando en el sector "cardiología" del hospital "San Martín" son:**
 - Dr. Luis Medesani

## 1.4. Definiciones acrónimos y abreviaturas
> Esa sección contiene definiciones de términos técnicos o específicos del dominio para evitar ambig&uuml;edades

 - Sistema: Usamos éste término para referirnos a "sistema de software", herramienta informática diseñada para resolver una problemática particular, adaptada al dominio del problema.

 - Insumo: Cada uno de los productos que el sector "cardiología", del hospital "San Martín", usa y desea gestionar mediante el sistema.

 - Envío de insumos a sectores del hospital: Es la operación que representa el despacho de un conjunto de insumos a otro sector del hospital. El sistema registra el envío y, en la misma instancia, descuenta el stock de cada uno de los insumos detallados en tal envío, en la cantidad correspondiente a la informada para cada uno.

 - Pedido de insumos a un proveedor: Es la operación que representa en dos instancias, la recepción de insumos desde algún proveedor. EL sistema registra el pedido de un conjunto de insumos, con determinadas cantidades pedidas para cada uno y, en una segunda instancia, registra, para el mismo pedido, las cantidades recibidas de cada insumo (las cuales podrían o no ser diferentes a las cantidades pedidas).

 - Cierre de un pedido: Es la operación en la cual, al recibir físicamente un pedido hecho con anterioridad y ya registrado en el sistema, se modifican las cantidades recibidas de cada insumos detallado en el pedido. Se confirma la operación para que el sistema registre el movimiento, que representa un aumento en el stock de cada insumo correspondiente a las cantidades recibidas de cada uno.

 - Stock Crítico: Representa el estado de un insumo, en el cual su stock actual es menor al stock mínimo.

 - Php:Lenguaje de programación de uso general. Diseñado originalmente para el desarrollo web de contenido dinámico.
  
 - Framework: Estructura conceptual y tecnológica de soporte definido, que puede servir de base para la organización y desarrollo de software.   

 - Symfony: Framework diseñado para optimizar el desarrollo de aplicaciones web.  

 - MySQL: Sistema de gestión de bases de datos.

 - AdminLTE: Framework para diseño de sitios y aplicaciones web.

 - Navegador Web: Programa que permite el acceso a la web, interpretando la información de distintos tipos de archivos y sitios web para que estos puedan ser visualizados. 
 
 - HTML: Lenguaje de marcado para la elaboración de páginas web.

 - CSS: Lenguaje usado para definir y crear la presentación de un documento estructurado escrito en HTML.

 - Sistema Operativo: Programa o conjunto de programas de un sistema informático que gestiona los recursos de hardware y provee servicios a los programas de aplicación de software.  

 - Servidor Web: Programa informático que procesa una aplicación del lado del servidor, realizando conexiones con el cliente y generando una respuesta en cualquier lenguaje o Aplicación del lado del cliente.

 - Apache: Servidor web HTTP de código abierto utilizado principalmente para enviar páginas web a la WWW.

 - Hardware: Partes físicas tangibles de un sistema informático.  

 - Software: Conjunto de componentes lógicos necesarios que hacen posible la realización de tareas específicas, en contraposición a los componentes físicos que son llamados hardware.  

 - WWW: World Wide Web o Red Informática Mundial.

## 1.5. Referencias
> Esta sección contiene referencias a otros documentos o bibliografía relacionada. Un ejemplo es la referencia al estándar IEE 830.

## 1.6. Resumen
> Esta sección contiene un resumen del contenido del documento

**El presente documento contiene información detallada acerca del sistema de gestión de insumos para el sector "Cardiología" del hospital "San Martín". A continuación, el lector podrá ver un listado con cada una de las funcionalidades que abarca el sistema. Además, se detallan las características de los usuarios que podrán acceder al mismo. Mas adelante, en éste mismo documento, se verá un detalle de las funcionalidades del sistema en el cual el lector podrá notar bien definidas las distintas operaciones que el sistema le permitirá realizar.**

# 2. Descripción general

## 2.1. Perspectiva del producto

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

 - El sistema permitirá ver estadística de entrada y salida de insumos.

 - El sistema indicara cuando un un articulo quede con stock critico.

 - El sistema modificara automáticamente el stock de los insumos.

## 2.3. Características de los usuarios

**Tipo de usuario:** Administrador  
**Formación:**       
**Actividades:** Podrá utilizar todas las funcionalidades que permite realizar el sistema. 

## 2.4. Restricciones

**El sistema será desarrollado con el lenguaje de programación PHP (utilizando framework Symfony versión 2.8 - 3). Para la gestión de la base de datos se utilizará MySQL. Para el diseño del lado del cliente se utilizará AdminLTE.
Debe ejecutarse en navegadores web, sin necesidad de tener acceso a internet, que soporten PHP 5.6 HTML 5 y CSS 3.
El sistema puede ejecutarse en cualquier sistema operativo.**

## 2.5. Suposiciones y dependencias

**Para el correcto funcionamiento del sistema, se deberá poseer un servidor web que tenga instalado HTTP Apache 2.4 y navegadores que soporten la versión utilizada de PHP.**

## 2.6. Evolución previsible del sistema

**El sistema está desarrollado de forma tal que se puedan agregar funcionalidades en un futuro.**

# 3. Requisitos específicos

## 3.1. Requisitos funcionales

 - **[RQF-001]** - El sistema permitirá incorporar nuevos insumos a los ya precargados, que servirán para ser referenciados en los futuros envíos y pedidos.
 - **[RQF-002]** - El sistema permitirá modificar insumos existentes, esto nos permitirá cambiar el stock actual, mínimo, ideal y el nombre de cualquier insumo, en caso de ser necesario.
 - **[RQF-003]** - El sistema permitirá eliminar insumos existentes, los insumos podrán ser eliminados parcialmente, ya no aparecerán en los listados de insumos, pero serán conservados para referenciar estadísticas pasadas.
 - **[RQF-004]** - El sistema permitirá ver listados los insumos existentes, el listado mostrará el nombre de los insumos junto a su código, stock actual, stock mínimo y stock ideal.

 - **[RQF-005]** - El sistema permitirá registrar el envío de insumos desde el lugar de trabajo, hasta alguno de los sectores, en éstos envíos se registrarán el sector a donde se dirigen, el responsable del sector, y la lista de insumos que hayan sido requeridos, junto a la cantidad enviada de cada insumo.

 - **[RQF-006]** - El sistema permitirá realizar pedidos de insumos a un proveedor, en los pedidos se deberán especificar, el proveedor al que se realiza el pedido, una lista de insumos con la cantidad que se necesita de cada uno.
 - **[RQF-007]** - El sistema permitirá cargar insumos correspondientes a un pedido hecho a un proveedor. Como la cantidad de insumos recibidos de los proveedores puede ser distinta a la solicitada, se permitirá registrar la cantidad de insumos recibida en el pedido correspondiente, ya creado con anterioridad.

 - **[RQF-008]** - El sistema permitirá modificar de forma manual el stock de un insumos, se podrá modificar el stock actual de cualquier insumo.

 - **[RQF-009]** - El sistema permitirá agregar proveedores, sera necesario registrar el nombre del proveedor, una descripción e información de contacto.
 - **[RQF-010]** - EL sistema permitirá modificar proveedores, se podrán modificar cualquiera de los datos pertenecientes a un proveedor existente.
 - **[RQF-011]** - El sistema permitirá agregar sectores, sera necesario registrar el nombre del del sector, una descripción y una lista de responsables del mismo.

 - **[RQF-012]** - El sistema permitirá listar los pedidos enviados a los sectores, se mostrara un listado con el nombre del sector al que fue enviado el pedido, el responsable que solicito el envío, la fecha y hora del envío, y la opción de acceder a los detalles del mismo, para ver los insumos enviados juntos a su cantidad.
 - **[RQF-013]** - El sistema permitirá listar los pedidos hechos a proveedores, se mostrara un listado con el nombre del proveedor, la fecha del pedido, si el pedido fue cerrado o esta pendiente, y la opción de acceder a el detalle, donde se verán los insumos involucrados, la cantidad solicitada, y recibida(en caso de que el pedido este cerrado) de cada insumo.
 - **[RQF-014]** - El sistema permitirá cerrar los pedidos hechos a proveedores, se podrá abrir un pedido realizado a un proveedor (no cerrado) y se podrá completarla cantidad recibida de cada insumo solicitado. 

 - **[RQF-011]** - El sistema permitirá ver estadística de entrada y salida de insumos, sera necesario indicar un rango de fechas y un insumo en especial, el sistema mostrara estadísticas sobre la entrada y la salida hacia los sectores de dicho insumo
 - **[RQF-011]** - El sistema indicará cuando un un articulo quede con stock crítico. El sistema poseerá un indicador en la interfaz principal que advertirá sobre la existencia de insumos por debajo del stock mínimo. Se podrá acceder al detalle para ver cuáles son los insumos que están por debajo del stock mínimo, y su stock actual.
 - **[RQF-011]** - El sistema modificará automáticamente el stock de los insumos, frente a cualquier operación que requiera una salida o entrada de insumos.

## 3.2. Requisitos no funcionales
> Esta sección contiene el listado de los requisitos no funcionales del proyecto. Cada requisito debe estar codificado con el prefijo ```RQN-``` y un valor numérico incremental.

 - **[RQN-001]** - El sistema debera ser capaz de funcionar con o sin una conexión a internet
 - **[RQN-002]** - El sistema debera consumir menos de 500 MB de RAM
 - **[RQN-003]** - El sistema deberá ser web y funcionara sobre un navegador.
 - **[RQN-004]** - La interfaz de usuario será responsive y se garantizara su correcta visualización para navegadores web que soporten HTML5, CSS3 y JavaScript.
 - **[RQN-005]** - El idioma del sistema deberá estar en español, como única lengua
 - **[RQN-006]** - Para el funcionamiento del sistema no se necesitara mas que una computadora con moderados recursos.
 - **[RQN-007]** - El sistema deberá tener una disponibilidad del 99.99% cuando el usuario intente utilizarlo.
 - **[RQN-008]** - Todas las funcionalidades del sistema debe responder al usuario en menos de 7 segundos.