# Especificación de requisitos de software

**Proyecto: Sistema de Gestión de Insumos - Hospital "San Martín"**

# 1. Introducción

El presente documento contiene información detallada respecto del sistema de gestión de insumos para el Hospital "San Martín". Se trata de un documento informativo en el cual se detalla específicamente cada aspecto del sistema a desarrollar.   

## 1.1. Propósito

El objetivo principal del documento consiste en clarificar y especificar los requerimientos funcionales y no funcionales del sistema a desarrollar.

## 1.2. Alcance

Esta especificación está dirigida al usuario del sistema a desarrollar de manera tal de dar a conocer las funcionalidades que dispondrá el mismo como así también sus restricciones.

## 1.3. Personal involucrado

Las personas trabajando en este documento son:
 - Amaro Darchez
 - Leandro Chorolque
 - Milton Sosa
 - Ricardo Gamarra

Las personas responsables de validar y corroborar las especificaciones del sistema son:
 - Dr. Luis Medesani

## 1.4. Definiciones acrónimos y abreviaturas

 - Sistema: Usamos este término para referirnos a "sistema de software", herramienta informática diseñada para resolver una problemática particular adaptada al dominio del problema.

 - Insumo: Cada uno de los productos que el sector "cardiología" del hospital "San Martín" usa y desea gestionar mediante el sistema.

 - Envío de insumos a sectores del hospital: Es la operación que representa el despacho de un conjunto de insumos a otro sector del hospital.

 - Pedido de insumos a un proveedor: Es la operación que representa el pedido de un conjunto de insumos a un proveedor. 

 - Cierre de un pedido: Es la operación que se produce al recibir físicamente un pedido de insumos a un proveedor.

 - Stock Crítico: Representa el estado de un insumo en el cual su stock actual es menor al stock mínimo.

 - Php: Lenguaje de programación de uso general. Diseñado originalmente para el desarrollo web de contenido dinámico.

 - Framework: Estructura conceptual y tecnológica de soporte definido que puede servir de base para la organización y desarrollo de software.   

 - Symfony: Framework diseñado para optimizar el desarrollo de aplicaciones web.  

 - MySQL: Sistema de gestión de bases de datos.

 - Navegador Web: Programa que permite el acceso y visualización de contenido WEB de manera amigable para el usuario.

 - HTML: Lenguaje de marcado para la elaboración de páginas web.

 - CSS: Lenguaje usado para definir y crear la presentación de un documento estructurado escrito en HTML.

 - Sistema Operativo: Programa o conjunto de programas de un sistema informático que gestiona los recursos de hardware y provee servicios a los programas de aplicación de software.  

 - Servidor Web: Programa informático que procesa una aplicación del lado del servidor, realizando conexiones con el cliente y generando una respuesta en cualquier lenguaje o aplicación del lado del cliente.

 - Apache: Servidor web HTTP de código abierto utilizado principalmente para enviar páginas web a la WWW.

 - Hardware: Partes físicas tangibles de un sistema informático.  

 - Software: Conjunto de componentes lógicos necesarios que hacen posible la realización de tareas específicas, en contraposición a los componentes físicos que son llamados hardware.  

 - WWW: World Wide Web o Red Informática Mundial.

## 1.5. Referencias

 - https://standards.ieee.org/findstds/standard/830-1998.html

## 1.6. Resumen

El presente documento contiene información detallada acerca del sistema de gestión de insumos para el sector "Cardiología" del hospital "San Martín".

Contiene un listado de cada una de las funcionalidades que brindará el sistema a desarrollar. Además, se detallan las características de los usuarios que podrán acceder al mismo.

# 2. Descripción general

## 2.1. Perspectiva del producto

Se trata de un producto diseñado para funcionar de manera totalmente independiente a otros sistemas. No forma parte de un sistema mayor.

## 2.2. Funcionalidad del producto

El sistema se desarrollará con el propósito de proveer información precisa acerca de los insumos que el sector "cardiología" del hospital "San Martín" utiliza, almacena y distribuye a distintos sectores internos. Así también se busca facilitar la información de los pedidos de insumos a proveedores,  los envíos de insumos a sectores internos, como así también suministrar información sobre el historial del consumo de los insumos.

## 2.3. Características de los usuarios

Tipo de usuario: Administrador  
Actividades: Podrá utilizar todas las funcionalidades que permite realizar el sistema.

## 2.4. Restricciones

El sistema funcionará como aplicación WEB sobre una arquitectura Cliente-Servidor. 

Los equipos Cliente deberán contar con un navegador WEB con soporte de HTML5 y CSS3. Podrá utilizarse cualquier sistema operativo que soporte un navegador con las características mencionadas.

La aplicación será desarrollada con el lenguaje de programación PHP (utilizando framework Symfony2).

## 2.5. Suposiciones y dependencias

Para la puesta en funcionamiento del sistema se requerirá la existencia de una computadora la cual deberá contar con un sistema operativo igual o superior Windows 7 o Ubuntu 15.

## 2.6. Evolución previsible del sistema

El sistema estará desarrollado de forma tal que se puedan agregar funcionalidades en un futuro.

# 3. Requisitos específicos

## 3.1. Requisitos funcionales

### [RQF-001] - El sistema permitirá incorporar nuevos insumos.
Sera necesario registrar: nombre, stock actual, stock mínimo y stock ideal.

### [RQF-002] - El sistema permitirá modificar insumos existentes.
Modificar insumos nos permitirá cambiar el stock actual, stock mínimo, stock ideal y el nombre de cualquier insumo, en caso de ser necesario.

### [RQF-003] - El sistema permitirá desactivar insumos existentes.
Los insumos ya no aparecerán en los listados de insumos, pero serán conservados para referenciar estadísticas pasadas.

### [RQF-004] - El sistema permitirá Activar insumos.
El sistema permitirá visualizar un listado con los insumos desactivados y una opción para activarlos.


### [RQF-005] - El sistema permitirá ver listados de los insumos existentes.
El listado mostrará el nombre de los insumos junto a su código, stock actual, stock mínimo y stock ideal.

### [RQF-006] - El sistema permitirá registrar el envío de insumos a un sector.
Se registrará el sector a donde se dirigen los insumos, el responsable del sector, y la lista de insumos y cantidades que hayan sido requeridos.

### [RQF-007] - El sistema permitirá emitir pedidos de insumos a un proveedor.
Se deberá especificar: el proveedor al que se realiza el pedido y una lista de insumos con la cantidad que se necesita de cada uno.

### [RQF-008] - El sistema permitirá cerrar un pedido de insumos a un proveedor.
Para cerrar un pedido sera necesario registrar la cantidad de cada insumo recibida físicamente del proveedor.

### [RQF-009] - El sistema permitirá modificar de forma ágil el stock actual de un conjunto de insumos.

### [RQF-010] - El sistema permitirá agregar proveedores.
Será necesario registrar el nombre del proveedor, una descripción e información de contacto.

### [RQF-011] - El sistema permitirá modificar proveedores.
Se podrá modificar cualquier dato perteneciente a un proveedor existente.

### [RQF-012] - El sistema permitirá eliminar proveedores.
Los proveedores se eliminarán parcialmente, ya no se podrán referenciar en futuros pedidos, pero aparecerán en los registros históricos de pedidos ya realizados.

### [RQF-013] - El sistema permitirá agregar sectores.
Será necesario registrar el nombre del del sector, una descripción y una lista de responsables del mismo.

### [RQF-014] - El sistema permitirá modificar sectores.
Se podrá modificar cualquier dato perteneciente a un sector existente.

### [RQF-015] - El sistema permitirá eliminar sectores.
 Los sectores se eliminarán parcialmente, ya no se podrán referenciar en futuros envíos, pero aparecerán en los registros históricos de envíos ya realizados.

### [RQF-016] - El sistema permitirá listar los envíos a otros sectores.
Se mostrará un listado con el nombre del sector al que fue enviado el pedido, el responsable que solicitó el envío, la fecha y hora del envío, y la opción de acceder a los detalles del mismo, para ver los insumos enviados junto a su cantidad.

### [RQF-017] - El sistema permitirá listar los pedidos realizados a proveedores.
Se mostrará un listado con el nombre del proveedor, la fecha del pedido, si el pedido fue cerrado o está pendiente, y la opción de acceder al detalle, donde se verán los insumos involucrados, la cantidad solicitada y recibida (en caso de que el pedido esté cerrado) de cada insumo.

### [RQF-018] - El sistema permitirá visualizar estadísticas de envíos y pedidos entre un rango de fechas especificado.

### [RQF-019] - El sistema permitirá visualizar una lista con los insumos que se encuentren por debajo del stock mínimo.

### [RQF-020] - El sistema emitirá alertas de stock crítico.
Estas alertas surgirán luego de registrar un envío (RQF-006) y en caso de que alguno de los insumos haya quedado por debajo del stock mínimo.

### [RQF-021] - El sistema modificará automáticamente el stock de los insumos.
El stock de los insumos será modificado automáticamente tanto en los envíos (RQF-006) como en los pedidos (RQF-007).
>>>>>>> 84d0384fb0f14867e9c09011d5a473750b9b50eb

## 3.2. Requisitos no funcionales

### [RQN-001] - El idioma del sistema deberá estar en español, como única lengua.

### [RQN-002] - Se garantizará el correcto funcionamiento del sistema sobre los navegadores: Google Chrome versión 37 o superior, Firefox versión 27 o superior.
