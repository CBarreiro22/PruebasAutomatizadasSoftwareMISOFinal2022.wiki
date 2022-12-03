## Pros

* Permite configurar los umbrales de prueba con opciones como "misMatchThreshold", que permite al momemto del reporte analizar la informacion de las pruebas de regresión, con las comparaciones que fallan en relación a los umbrales por superar este mismo que fueron configurados en las pruebas previamente.
* Los reportes son generados de forma automática en un formato sólido de HTML
* Integra la comparación de imágenes con el manejo de escenarios y su ejecución en un navegador.
* Es un herramienta robusta que cuenta con buena documentacion para su uso.

## Contras

* Cuando se tiene varias imagenes por analizar puede ser un proceso largo, porque se debe codificar con javascript las pruebas de los escenarios, para poder ejecutar correctamente los analisis de las imagenes y encontrar diferencias para hacer regresión. 
* Al estar basado en Puppeteer, su uso se limita a las pruebas automatizadas en los navegadores de Chrome.
* Se requiere intervención de un humano para definir si los hallazgos de estas pruebas corresponden a problemas de interfaz.
