# Practica 1 - Devsecops

## Reflexiones obligatorias

1. ¿Qué aporta ejecutar las pruebas en GitHub Actions en vez de solo localmente?
Se pueden detectar errores que el mismo autor no lo hubiese encontrado en el momento del desarrollo. Estos errores pueden ser por configuraciones propias de la máquina, entorno, versiones de librerias o lenguajes de programación, etc, o evitar errores humanos ya que el testing local depende en gran medida de las precauciones que defina el desarrollador; mientas que en actions se establecen obligatoriamente las pruebas determinadas por la organización. 

Además se prueba sobre un mismo entorno y no sobre múltiples entornos, si cada desarrollador tiene uno en específico. 

2. ¿Qué sucede cuando un Pull Request contiene un fallo?
Es un riesgo de incluir nuevos bugs o errores al código estable. Con los tests cargados en actions se puede alertar de estos errores, corregirlos y si fuera el caso aprobar el PR y realizar el merge sobre la rama correspondiente.

3. ¿Para qué sirve proteger main?
Evita que se realicen commits directos sin previa validación/testeo, a rama que puede contener la versión estable de un proyecto o que está conectada al entorno de producción de una aplicación. Esto está relacionado con posibles pérdidas de disponibilidad, fallas en producción, etc. 

4. ¿En qué se diferencian CI, Continuous Delivery y Continuous Deployment?
En CI, cada cambio se integra al proyecto y se prueba. En CD, se genera un asset listo para desplegar, una vez que se ha tageado una versión en específica; este proceso de entrega también se automatiza. En CD, se automatiza el despliegue a producción. 

5. ¿Es suficiente superar cuatro pruebas para desplegar software en un robot físico? Justifica tu
respuesta.
No debería porque solo se ha probado la calidad del código como mucho, en su parte lógica, no necesariamente sobre los componentes físicos en donde se debe considerar posiblles fallos del sensor, integración con otros componentes, o condiciones del entorno que cambien el comportamiento esperado. 

Acá sería mucho más importante la prueba en un entorno controlado, como simuladores de los componentes en donde se teste la nueva versión. 