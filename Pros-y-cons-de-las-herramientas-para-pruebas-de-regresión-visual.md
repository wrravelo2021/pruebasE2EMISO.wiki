## Resemble JS
| Pros                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| Permite ajustar el algoritmo de comparación y mpultiples opciones de comparación                                           |
| A pesar de haberse diseñado y contruido para uso de la librería de regresión visual PhantomCSS, se puede ejecutar para cualquier tipo de análisis de imágenes que tengamos en el navegador.                                                                                                                   |

| Cons                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| Al ser usado con PhantomCSS, este debe poder ignorar el suavizado, ya que esto causaría diferencias entre las capturas de pantalla derivadas de diferentes máquinas.                                                                                                                                     |

## Backstop JS

| Pros                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------|
| Integra la comparación de imágenes con el manejo de escenarios y su ejecución en un navegador.                                               |
| Los reportes son generados de forma automática en un formato sólido de HTML.                                                                 |

| Cons                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------|
| Al estar basado en Puppeteer, su uso se limita a las pruebas automatizadas en los navegadores de Chrome únicamente.                          |