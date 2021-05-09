## Playwright
| Pros                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| Mantenido por Microsoft                                                                                                    |
| Soporta chromium, webkit y firefox                                                                                         |
| Al ser las sentencias asincrónicas se hace posible el uso de callbacks mas fácilmente                                      |
| Separa cada tab del browser en pages diferentes con su contexto por lo que permite manejar cada tab de forma independiente |

| Cons                                                                                                                                                  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Su versión original es mantenida únicamente en javascript por lo cual para programadores que utilizan otros lenguajes será difícil iniciar            |
| No contiene aserciones de forma nativa                                                                                                                |
| No contiene reporteador nativo                                                                                                                        |
| Necesita de un test engine para poder ejecutar de forma secuencial y separar los escenarios de prueba como se haría con otras herramientas de testing |

## Kraken

| Pros                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------|
| Soporta la comunicación entre browsers que se ejecutan en paralelo                                                                           |
| Utiliza lenguaje natural para especificar sus escenarios por lo cual se hace mas fácil de leer para cualquier persona de la organización     |
| Utiliza lenguaje natural para especificar sus escenarios por lo cual se hace mas fácil de escribir para cualquier persona de la organización |
| No es necesario agregar un test engine ya que lo contiene nativamente                                                                        |
| Contiene un reporteador de forma nativa                                                                                                      |

| Cons                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------|
| No realiza auto waiting de los componentes antes de hacer una interacción con un elemento por lo cual hay que programarlo manualmente |
| No contiene aserciones unitarias de forma nativa                                                                                      |
| Al ser sincrónicas las sentencias no maneja callbacks                                                                                 |
| No maneja los tabs de forma independiente por lo cual hay que programar las sentencias para cambiar de tab                            |