## Análisis del Uso de Cypress y ResembleJS en Pruebas E2E y VRT sobre CMS Ghost

Cypress y ResembleJS son herramientas poderosas en el ámbito de las pruebas E2E (End-to-End) y VRT (Visual Regression Testing), respectivamente. Si bien existen otras herramientas como Kraken, para la cual se disponía de una suite de pruebas que tomaba screenshots de las funcionalidades seleccionadas (ver semana 5), se optó por Cypress por su facilidad de uso y su interfaz gráfica amigable, así como por ResembleJS sobre BackstopJS porque, según una investigación preliminar, resultaba más fácil de integrar con Cypress, e igualmente, permitía crear nuestro código para presentar los reportes HTML. En este análisis, examinaremos cómo se utilizaron estas herramientas en el contexto de pruebas sobre dos versiones diferentes del CMS Ghost, centrándonos en características como la ejecución de pruebas, la estructura del código, la generación de informes, para finalmente, dar nuestras conclusiones derivadas de esta práctica.

### Ejecución de pruebas con Cypress en dos versiones del CMS Ghost
Cypress se utiliza para ejecutar pruebas en dos versiones distintas de Ghost (5.74.0 y una versión modificada), abordando escenarios de la semana 5, relacionados con la funcionalidad de **Iniciar sesión** y **Crear miembros**. La selección de los 10 escenarios de prueba correspondientes a estas dos funcionalidades nos permite una buena cobertura para la exploración de las herramientas, así como la implementación de código de las emana 5 y la mejora del mismo. Así, esta estrategia nos proporciona una visión clara de cómo se comporta cada versión frente a diversas situaciones.

### Patrones Given When Then y Page Object en pruebas de Cypress
El uso de los patrones Given When Then, implementados en la semana 5 y retomados en esta semana, nos proporciona una estructura clara y legible para las pruebas. El código está diseñado, además, siguiendo el patrón Page Object, lo que facilitó el mantenimiento y la escalabilidad del conjunto de pruebas. La modularidad inherente a Page Object permitió una fácil adaptación a los cambios en la interfaz de usuario sin afectar significativamente las pruebas existentes, así como la implementación de mejoras en las pruebas, como por ejemplo, la toma de screenshots luego de cada setep.

### Captura de screenshots y estructura de carpetas en Cypress
La modificación del código para que Cypress capture automáticamente un screenshot después de cada step es una adición valiosa. La organización de estos screenshots en carpetas separadas para cada versión de Ghost proporciona una clara distinción visual. Este enfoque nos permite un empalme simple con la otra herramienta, al facilitar la comparación visual posterior con ResembleJS.

### Generación de reporte HTML con ResembleJS
La generación de un reporte HTML utilizando ResembleJS es un paso crítico en el proceso de VRT. Este reporte muestra comparaciones visuales detalladas de los screenshots capturados en ambas versiones de Ghost. La capacidad de ver imágenes individuales y las comparaciones lado a lado ofrece una visión holística de las discrepancias entre las versiones.

### Comparación visual al nivel de cada Step y Escenario
El análisis visual se realiza a nivel de cada paso y escenario. Esto proporciona información granular sobre las diferencias entre las versiones, permitiendo una identificación precisa de posibles problemas. La comparación visual al nivel de cada paso facilita la localización y corrección eficiente de errores.

### Funcionalidades Bajo Prueba y escenarios seleccionados
Las funcionalidades bajo prueba son críticas para cualquier sistema, y las seleccionadas para este análisis incluyen iniciar sesión y crear miembros, dos funcionalidades que nos permiten captar diferencias de manera suficiente. Además, los escenarios cubren una amplia gama de casos de uso, desde credenciales incorrectas hasta la creación de miembros con datos válidos e inválidos. Este enfoque integral garantiza la robustez y la fiabilidad de las pruebas.

## Pros y Contras del Uso de Cypress y ResembleJS

A continuación, y basados tanto en las consideraciones anteriores como en nuestra experiencia de esta semana con el uso de las herramientas, daremos un análisis de los pros y contras de Cypress y ResembleJS para ejecutar las pruebas E2E y de regresión visual (VRT) correspondientes a esta semana: 

### Pros de Cypress:
**Facilidad de Uso**: Cypress es fácil de instalar y configurar, lo que reduce la barrera de entrada.
**Rápido Tiempo de Ejecución**: La ejecución rápida de las pruebas permite ciclos de retroalimentación rápidos durante el desarrollo.
**Interfaz de Usuario Amigable**: La interfaz gráfica de usuario de Cypress facilita la depuración y la comprensión de los resultados de las pruebas.

### Contras de Cypress:

**Limitado a navegadores web**: Cypress está diseñado principalmente para navegadores web, lo que puede ser una limitación en entornos más complejos.
**No admite pruebas en paralelo de forma gratuita**: La ejecución en paralelo requiere la versión de pago de Cypress.


### Pros de ResembleJS:

**Comparación visual precisa**: ResembleJS ofrece una comparación visual precisa, identificando incluso pequeñas discrepancias.
**Integración fácil**: La integración sencilla con Cypress y la capacidad de generar informes HTML simplifican la visualización de resultados.

### Contras de ResembleJS:

**Sensibilidad a cambios menores**: ResembleJS puede ser demasiado sensible a cambios mínimos, generando falsos positivos en algunas situaciones.
Dependencia de Imágenes de Referencia: La calidad de las imágenes de referencia puede afectar la precisión de las comparaciones.

## Conclusiones y consideraciones finales

El uso combinado de Cypress y ResembleJS para pruebas E2E y VRT en las dos versiones del CMS Ghost nos proporcionó una metodología sólida y efectiva. Cypress ofrece una ejecución rápida y una interfaz amigable, mientras que ResembleJS permite una comparación visual detallada y, a nuestro modo de ver, muy versátil por permitir crear el script para generar el reporte HTML. Sin embargo, es crucial comprender las limitaciones de cada herramienta y ajustar las configuraciones según las necesidades del proyecto. Concretamente, para este sprint de la semana 6, escogimos Cypress sobre Kraken a pesar de que debimos implementar la captura de screenshots en Cypress y en Kraken ya se cuenta con captura de pantalla, pero teniendo en cuenta que se pudo integrar fácilmente con ResembleJS, nos pareció una buena decisión.

En resumen, este enfoque de prueba ofrece una alta confiabilidad y visibilidad en cuanto a la integridad visual de las dos versiones de Ghost. La combinación de Cypress y ResembleJS nos resultó una estrategia efectiva para obtener resultados en términos de consistencia visual y funcional para esta suite de pruebas de 10 escenarios sobre la ABP Ghost.