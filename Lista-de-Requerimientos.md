#Lista de Requerimientos
##Sistema de gestión de Insumos
###Hospital San Martín

> [gcaseres - 20/09/2016] El sistema en sí es la herramienta, deberían modificar las redacciones a algo como: El sistema permitirá registrar nuevos artículos.

> [gcaseres - 20/09/2016] Yo modificaría la acción "dar de alta" por "registrar". Sobretodo porque en el dominio donde nos encontramos (hospitales) "dar de alta" se usa para otra cosa.

 - El sistema debe proveer una herramienta para dar de alta nuevos artículos.
 - El sistema debe proveer una herramienta para dar modificar artículos existentes.
 - El sistema debe proveer una herramienta para eliminar artículos existentes.
 - El sistema debe proveer una herramienta ver listados los artículos existentes.
 - El sistema debe proveer una herramienta para realizar pedidos de artículos desde un sector.

> [gcaseres - 20/09/2016] Este requerimiento lo veo mas como dos en uno. También prestaría atención al uso de los verbos (responder, enviar) ya que es ambiguo y deberíamos utilizar uno solo (y si no es claro definirlo en el glosario).

> [gcaseres - 20/09/2016] Propongo entonces definir un requerimiento como "El sistema permitirá registrar el envío de artículos a un sector a partir de un pedido"

> [gcaseres - 20/09/2016] Otro requerimiento aparte sería "El sistema mantendrá el control automático del stock de los artículos" (que obviamente luego en la descripción debería mencionar que el stock cambiará automáticamente en función de los ingresos/egresos de artículos.

 - El sistema debe proveer una herramienta para responder (enviar) pedidos de artículos hechos desde un sector, descontando el stock actual de cada artículo contenido.

 - El sistema debe proveer una herramienta para realizar pedidos de artículos a un proveedor.


> [gcaseres - 20/09/2016] En este caso nuevamente dejaría en el otro requerimiento la parte del stock

 - El sistema debe proveer una herramienta para cargar pedidos de artículos que lleguen desde un proveedor, incrementando el stock actual de cada artículo contenido.

 - El sistema debe proveer una herramienta para modificar de forma manual el stock de un artículo.

> [gcaseres - 20/09/2016] Ojo con esto, o definen las operaciones ABM por separado en requerimientos distintos o las definen todas juntas, pero no mezclen ambas estrategias. 

> [gcaseres - 20/09/2016] Yo definiría todo por separado aunque sea redundante pues el sistema no es tan grande y está bueno ser específico en los requerimientos.

 - El sistema debe proveer una herramienta para agregar y modificar los proveedores
 - El sistema debe proveer una herramienta para agregar y modificar los sectores
 - El sistema debe proveer una herramienta para listar los pedidos hechos desde sectores, con sus datos más relevantes.
 - El sistema debe proveer una herramienta para listar los pedidos hechos a proveedores, con sus datos más relevantes.
 - El sistema debe proveer una herramienta para modificar los pedidos hechos desde sectores.
 - El sistema debe proveer una herramienta para modificar los pedidos hechos a proveedores.

> [gcaseres - 20/09/2016] El hecho de que un pedido cerrado no puede ser modificado debería ser algo pertinente a la descripción del requerimiento y no al título.

 - El sistema debe proveer una herramienta para cerrar los pedidos hechos desde sectores y, una vez cerrado, no permitir modificaciones.
 - El sistema debe proveer una herramienta para cerrar los pedidos hechos a proveedores y, una vez cerrado, no permitir modificaciones.

 - El sistema debe proveer una herramienta para realizar estadísticas de pedidos a proveedores o de sectores en un periodo de tiempo

> [gcaseres - 20/09/2016] Entiendo este requerimiento aunque le daría una vuelta de tuerca al enunciado para que se entienda bien a qué se refiere.

 - El sistema debe proveer una herramienta de indicadores de articulos con stock crítico

> [gcaseres - 20/09/2016] En general el concepto de pedido se vuelve redundante cuando hay pedidos hacia proveedores o desde sectores. Si bien en general fueron específicos estaría bueno que se defina en el glosario del SRS lo que es un "pedido a proveedor" y lo que es un "pedido desde sector" y luego en el resto del documento se haga referencia a los pedidos exactamente de esa manera y que no aparezca algo "nuevo" como "pedido hacia proveedor", "pedido hecho por un sector", etc.




