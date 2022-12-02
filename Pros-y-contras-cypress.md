<h1 align="center">Pruebas con Cypress</h1>


## Analisis
EN el desarrollo con la herramientas se evidencio lo siguiente:
### Ventajas
<ol>
<li> Durante el desarrollo de cypress se pudo evidenciar que puede recorre una secuencias de pasos y probarlos de acuerdo a las indicaciones</li>
<li>Al ser un herramienta de automacizacion puede facilitar la validacion de varias funcionalidades horas/maquina que depronto al realizarlas manualmente puede tardar mas tiempo de acuerdo a las horas/persona</li>
<li>Al implementar los patrones give when then, nos da aconocer muchas veces que queremos esperar de los procesos que la maquina realiza en sus validaciones</li>
<li>Al implementar el patron page object nos ayuda a la organizacion del codigo y a su entendimiento para un desarrollo de pruebas mas entendible</li>
<li>Con esta herramienta les permite tener conexion con el navegador, y se puede realizar las pruebas teniendo en cuentas los atributos de la etiqueta</li>
</ol>

### Descentajas
<ol>
<li>Dependiendo de la maquina este proceso puede quedarse colgado si no se especifican tiempos de espera , haciendo la herramiento tome bastante tiempo en procesos que manualmente puede tardar menos</li>
<li> Al momento del desarrollo el codigo se puede volver muy extenso debido a que toca ser especifico en cada etiqueta de HTML con sus clases, u atributos</li>
<li>Si se toman atributos que son variables en el HTML como el id, esto puede causar que el validacion no funciones , provocando demoras de tiempo para observar las funcionalidades </li>
<li>En caso de crear pruebas ligadas una con la otra, en caso de haber definido un mala etiqueta, probocara que la prueba para y no continua con las demas</li>
<li>Dependiendo de la maquina y de la prueba, el proceso puede ser demorado o no </li>
<li> No se pueden ejecutar pruebas al mismo tiempo</li>
</ol>