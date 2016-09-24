# Especificación de requisitos de software
**Proyecto: Sistema de Gestión de Insumos - Hospital "San Martín"**

# 1. Introducción
****El siguiente documento contiene información detallada respecto del sistema gestión de insumos para el Hospital "San Martín". Se trata de un documento informativo en el cual se detalla específicamente cada aspecto del sistema en cuestión.   
**Usted podrá guiarse a través de las distintas secciones para encontrar información de su interés de manera precisa.**

## 1.1. Propósito
**Se intenta que el lector pueda resolver cualquier duda o problema tocante al sistema usando éste documento. Cualquier cuestión relacionada con el funcionamiento del sistema, su propósito original y diseño, buscará ser explicada de manera relativamente profunda, con el fin de que el lector entienda y tenga en su poder información suficiente para usar el sistema y satisfacer cualquier necesidad que surga de tal uso.**

## 1.2. Alcance
**El presente documento fue realizado pensando en la provisión de información precisa acerca de los insumos que el sector "cardiología" del hospital "San Martín" tiene físicamente en su poder y almacena y distribuye a distintos sectores del mismo hospital. Así también se busca facilitar la información de los pedidos de insumos a proveedores que se realizan; y los envíos de insumos a sectores del mismo hospital.**      
**Además se pretende suministrar información pertinente al stock de dichos insumos de manera exacta y automática.**

## 1.3. Personal involucrado
**Las personas trabajando en éste documento son:**
 - Amaro Darchez
 - Leandro Chorolque
 - Milton Sosa
 - Ricardo Gamarra

**Las personas trabajando en el sector "cardiología" del hospital "San Martín" son:**
 - Dr. Luis Medesani

## 1.4. Definiciones acrónimos y abreviaturas
 - Sistema: Usamos éste término para referirnos a "sistema de software", herramienta informática diseñada para resolver una problemática particular, adaptada al dominio del problema.

 - Insumo: Cada uno de los productos que el sector "cardiología", del hospital "San Martín", usa y desea gestionar mediante el sistema.

 - Envío de insumos a sectores del hospital: Es la operación que representa el despacho de un conjunto de insumos a otro sector del hospital. El sistema registra el envío y, en la misma instancia, descuenta el stock de cada uno de los insumos detallados en tal envío, en la cantidad correspondiente a la informada para cada uno.

 - Pedido de insumos a un proveedor: Es la operación que representa en dos intancias, la recepción de insumos desde algún proveedor. EL sistema registra el pedido de un conjunto de insumos, con determinadas cantidades pedidas para cada uno y, en una segunda instancia, registra, para el mismo pedido, las cantidades recibidas de cada insumo (las cuales podrían o no ser diferentes a las cantidades pedidas).

 - Cierre de un pedido: Es la operación en la cual, al recibir físicamente un pedido hecho con anterioridad y ya registrado en el sistema, se modifican las cantidades recibidas de cada insumos datallado en el pedido. Se confirma la operación para que el sistema registre el movimiento, que representa un aumento en el stock de cada insumo correspondiente a las cantidades recibidas de cada uno.

 - Stock Crítico: Representa el estado de un insumo, en el cual su stock actual es menor al stock mínimo.

 - Php:Lenguaje de programación de uso general. Diseñado originalmente para el desarrollo web de contenido dinámico.
  
 - Framework: Estructura conceptual y tecnológica de soporte definido, que puede servir de base para la organización y desarrollo de software.   

 - Symfony: Framework diseñado para optimizar el desarrollo de aplicaciones web.  

 - MySQL: Sistema de gestión de bases de datos.

 - Bootstrap: Framework para diseño de sitios y aplicaciones web.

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
**El presente documento contiene información detallada acerca del sistema de gestión de insumos para el sector "Cardiología" del hospital "San Martín". A continuación, el lector podrá ver un listado con cada una de las funcionalidades que abarca el sistema. Además, se detallan las características de los usuarios que podrán acceder al mismo. Mas adelante, en éste mismo documento, se verá un detalle de las funcionalidades del sistema en el cual el lector podrá notar bien definidas las distintas operaciones que el sistema le permitirá realizar.**