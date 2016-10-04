# Especificación de requisitos de software

**Proyecto: Sistema de Gestión de Insumos - Hospital "San Martín"**

# 1. Introducción

El siguiente documento contiene información detallada respecto del sistema gestión de insumos para el Hospital "San Martín". Se trata de un documento informativo en el cual se detalla específicamente cada aspecto del sistema a desarrollar.   

## 1.1. Propósito

El presente documento tiene propósito clarificar y especificar el funcionamiento del sistema a desarrollar.

## 1.2. Alcance

El presente documento tiene como alcance especificar las funcionalidades que dispondrá  el sistema a desarrollar como así también sus restricciones.

## 1.3. Personal involucrado

Las personas trabajando en éste documento son:
 - Amaro Darchez
 - Leandro Chorolque
 - Milton Sosa
 - Ricardo Gamarra

Las personas trabajando en el sector "cardiología" del hospital "San Martín" son:
 - Dr. Luis Medesani

## 1.4. Definiciones acrónimos y abreviaturas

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

 - Navegador Web: Programa que permite el acceso a la web, interpretando la información de distintos tipos de archivos y sitios web para que estos puedan ser visualizados.

 - HTML: Lenguaje de marcado para la elaboración de páginas web.

 - CSS: Lenguaje usado para definir y crear la presentación de un documento estructurado escrito en HTML.

 - Sistema Operativo: Programa o conjunto de programas de un sistema informático que gestiona los recursos de hardware y provee servicios a los programas de aplicación de software.  

 - Servidor Web: Programa informático que procesa una aplicación del lado del servidor, realizando conexiones con el cliente y generando una respuesta en cualquier lenguaje o aplicación del lado del cliente.

 - Apache: Servidor web HTTP de código abierto utilizado principalmente para enviar páginas web a la WWW.

 - Hardware: Partes físicas tangibles de un sistema informático.  

 - Software: Conjunto de componentes lógicos necesarios que hacen posible la realización de tareas específicas, en contraposición a los componentes físicos que son llamados hardware.  

 - WWW: World Wide Web o Red Informática Mundial.

## 1.5. Referencias

  - Norma IEEE 830.

## 1.6. Resumen

El presente documento contiene información detallada acerca del sistema de gestión de insumos para el sector "Cardiología" del hospital "San Martín".

Contiene un listado con cada una de las funcionalidades que abarca el sistema. Además, se detallan las características de los usuarios que podrán acceder al mismo.

# 2. Descripción general

## 2.1. Perspectiva del producto

Se trata de un producto diseñado para funcionar de manera totalmente independiente a otros sistemas. No forma parte de un sistema mayor.

## 2.2. Funcionalidad del producto

El sistema se desarrollara con el propósito de proveer información precisa acerca de los insumos que el sector "cardiología" del hospital "San Martín" utiliza, almacena y distribuye a distintos sectores internos. Así también se busca facilitar la información de los pedidos de insumos a proveedores,  los envíos de insumos a sectores internos, como así también suministrar información sobre el historial del consumo de los insumos.

## 2.3. Características de los usuarios

Tipo de usuario: Administrador  
Actividades: Podrá utilizar todas las funcionalidades que permite realizar el sistema.

## 2.4. Restricciones

El sistema solo se podrá ejecutarse en navegadores web, con soporte a HTML5 y CSS3. Será desarrollado con el lenguaje de programación PHP (utilizando framework Symfony).

El sistema puede ejecutarse en cualquier sistema operativo.

## 2.5. Suposiciones y dependencias

Para la puesta en funcionamiento del sistema se requerira la existencia de una computadora, la cual debera constar con un sistema operativo, windows >= 7 o Ubuntu >= 15.
El sistema tendra como dependencia un

## 2.6. Evolución previsible del sistema

El sistema está desarrollado de forma tal que se puedan agregar funcionalidades en un futuro.

# 3. Requisitos específicos

## 3.1. Requisitos funcionales

 - [RQF-001] - El sistema permitirá incorporar nuevos insumos.
 	Sera necesario registrar: nombre, stock actual, stock minimo y stock ideal.
 - [RQF-002] - El sistema permitirá modificar insumos existentes.
	Modificar insumos nos permitirá cambiar el stock actual, stock mínimo, stock ideal y el nombre de cualquier insumo, en caso de ser necesario.
 - [RQF-003] - El sistema permitirá eliminar insumos existentes.
 	Los insumos podrán ser eliminados parcialmente, ya no aparecerán en los listados de insumos, pero serán conservados para referenciar estadísticas pasadas.
 - [RQF-004] - El sistema permitirá ver listados los insumos existentes.
 	El listado mostrará el nombre de los insumos junto a su código, stock actual, stock mínimo y stock ideal.
 - [RQF-005] - El sistema permitirá registrar el envío de insumos.
 	En éstos envíos se registrarán el sector a donde se dirigen, el responsable del sector, y la lista de insumos que hayan sido requeridos, junto a la cantidad enviada de cada insumo.
 - [RQF-006] - El sistema permitirá emitir pedidos de insumos.
 	En los pedidos a emitir, se deberán especificar: el proveedor al que se realiza el pedido y una lista de insumos con la cantidad que se necesita de cada uno.
 - [RQF-007] - El sistema permitirá cerrar un pedido.
 	Para cerrar un pedido sera necesario registrar la cantidad dne cada insumos recibida de los proveedores, correspondientes a el pedido emitido correspondiente al RQF-007.
 - [RQF-008] - El sistema permitirá modificar de forma manual el stock de un insumos.
 - [RQF-009] - El sistema permitirá agregar proveedores.
 	Sera necesario registrar el nombre del proveedor, una descripción e información de contacto.
 - [RQF-010] - EL sistema permitirá modificar proveedores.
 	Se podrá modificar cualquier dato perteneciente a un proveedor existente.
 - [RQF-011] - EL sistema permitirá eliminar proveedores.
	 Los proveedores se eliminaran parcialmente, ya no se podrán referenciar en futuros pedidos, pero aparecerán en los registros históricos de pedidos ya realizados.
 - [RQF-012] - El sistema permitirá agregar sectores.
	 Sera necesario registrar el nombre del del sector, una descripción y una lista de responsables del mismo.
 - [RQF-013] - EL sistema permitirá modificar sectores.
	Se podrá modificar cualquier dato perteneciente a un sector existente.
 - [RQF-014] - EL sistema permitirá eliminar sectores.
 	Los sectores se eliminaran parcialmente, ya no se podrán referenciar en futuros envíos, pero aparecerán en los registros históricos de envíos ya realizados.
 - [RQF-015] - El sistema permitirá listar los pedidos enviados a los sectores.
 	Se mostrara un listado con el nombre del sector al que fue enviado el pedido, el responsable que solicito el envío, la fecha y hora del envío, y la opción de acceder a los detalles del mismo, para ver los insumos enviados juntos a su cantidad.
 - [RQF-016] - El sistema permitirá listar los pedidos hechos a proveedores.
 	Se mostrara un listado con el nombre del proveedor, la fecha del pedido, si el pedido fue cerrado o esta pendiente, y la opción de 	acceder a el detalle, donde se verán los insumos involucrados, la cantidad solicitada, y recibida(en caso de que el pedido este cerrado) de cada insumo.
 - [RQF-017] - El sistema permitirá visualizar estadística de envíos y pedidos entre un rango de fechas dado.
 - [RQF-018] - El sistema permitirá visualizar una lista con los insumos que se encuentren por debajo del stock minimo.
 - [RQF-019] - EL sistema emitirá alertas de stock critico.
 	Estas alertas surgirán luego de registrar un envío (RQF-005) y en caso de que alguno de los insumos haya quedado por debajo del stock mínimo.
 - [RQF-020] - El sistema modificará automáticamente el stock de los insumos.
 	El stock de los insumos sera modificado automáticamente tanto en los envíos (RQF-005) como en los pedidos (RQF-006).

## 3.2. Requisitos no funcionales

 - [RQN-001] - El idioma del sistema deberá estar en español, como única lengua.
 - [RQN-002] - Se garantizara el correcto funcionamiento del sistema sobre los navegadores: Google Chrome versión 37 o superior, Firefox versión 27 o superior.