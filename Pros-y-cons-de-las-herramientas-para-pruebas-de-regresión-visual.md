## Resemble JS
| Pros                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| Tiene una opción web que permite ajustar el algoritmo y múltiples opciones de comparación                                  |
| A pesar de haberse diseñado y contruido para uso de la librería de regresión visual PhantomCSS, se puede ejecutar para cualquier tipo de análisis de imágenes que tengamos en el navegador.                                                                                                                   |

| Cons                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| Al ser usado con PhantomCSS, este debe poder ignorar el suavizado, ya que esto causaría diferencias entre las capturas de pantalla derivadas de diferentes máquinas.                                                                                                                                     |
| Se requiere intervención de un humano para definir si los hallazgos de estas pruebas corresponden a problemas de interfaz. |

## Backstop JS

| Pros                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------|
| Integra la comparación de imágenes con el manejo de escenarios y su ejecución en un navegador.                                         |
| Los reportes son generados de forma automática en un formato sólido de HTML.                                                           |
| Es una herramienta mas robusta, cuenta con mayor documentación y mas funcionalidades que ResembleJS. |

| Cons                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------|
| Al estar basado en Puppeteer, su uso se limita a las pruebas automatizadas en los navegadores de Chrome.                          |
| Se requiere intervención de un humano para definir si los hallazgos de estas pruebas corresponden a problemas de interfaz. |