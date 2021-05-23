# Estrategias usadas

Para el uso de herramientas de generación de datos se realizaron 120 escenarios con ayuda de la herramienta Playwright con una distribución de técnicas de generación descrita a continuación al igual que las herramientas que fueron utilizadas.

## Pool de datos a-priori

### Generación de datos

En la generación de datos de esta técnica generamos diferentes archivos .JSON con la ayuda de Mockaroo, para ello creamos un schema que contiene los tipos de datos que se utilizaran en las pruebas.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_1.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_1.png?raw=true)

En la imagen se observa que se generaron datos de tipo palabra, oración, dígito, email y URL.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_2.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_2.png?raw=true)

Una vez generado el archivo se carga a las pruebas por medio de javascript y se utiliza en los escenarios tomando una entrada aleatoria del arreglo de datos y utilizando el tipo que se requiere.

```jsx
const aPrioriData = require("./apriori.json"); // test.js:6
```

```jsx
// Escenario F44 - Should try to change website with integer as sentence
const randomData = aPrioriData[Math.floor(Math.random() * aPrioriData.length)];
let website = randomData['sentence'];
```

### Escenarios

## Pool de datos (pseudo) aleatorio dinámico

### Generación de datos

En la generación de datos de esta técnica usamos un acercamiento muy parecido a Pool de datos a-priori utilizando Mockaroo como herramienta principal, de igual forma, generamos un schema que define los tipos de datos que se utilizarán en las pruebas.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_3.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_3.png?raw=true)

Para este caso se definen los siguientes tipos de datos: palabra, email, oración, URL y slug. Una vez realizado el schema se define un Mock API que va a ser utilizado para acceder los datos de forma dinámica en medio de los escenarios y que retornara una respuesta JSON.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_slug.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_slug.png?raw=true)

Esta respuesta se consume por medio de un cliente de Javascript de Mockaroo gracias al paquete NPM mockaroo versión 0.1.7 para utilizar este paquete se define el cliente con el siguiente comando.

```jsx
let mockaroo = new MockarooClient();
```

y se declara el pool de datos que corresponde al API.

```jsx
amount = 10; // Cantidad de datos a generar
slugClient = new Mockaroo.Client({ apiKey: ENV['API_KEY'] });
async getDataPoolSlugs() {
	return this.slugClient.generate({
		count: this.amount,
		schema: 'slug_schema'
	}).then(function(records) {
		return records;
	});
 }
```

Así mismo se ofrece un helper que a partir de los datos generados toma una entrada aleatoria del arreglo.

```jsx
async getDataPoolRandom(records) {
	let random = this.getRandom(0, records.length);
	return records[random];
}
```

Para poder utilizar los datos en los escenarios se modifican los hooks beforeAll y beforeEach para que llamen el pool.

```jsx
before(async() => {
  dataPoolSlugs = await mockaroo.getDataPoolSlugs();
});

beforeEach(async() => {
  browser = await playwright['chromium'].launch({ headless: false, viewport: { width: viewportWidth, height: viewportHeight }});
  context = await browser.newContext();
  page = await context.newPage();
  dataPoolSlug = await mockaroo.getDataPoolRandom(dataPoolSlugs);
});
```

Finalmente para utilizar el dato en medio de la prueba basta con acceder el pool generado en los hooks y acceder al tipo de dato que se requiere.

```jsx
// Escenario F39 - Should change slug in profile with email
let slug = dataPoolSlug.email;
```

### Escenarios

## Escenario aleatorio

### Generación de datos

En la generación de datos de esta técnica utilizamos el paquete de NPM Faker.js versión 5.5.3 como herramienta principal para acceder a datos aleatorios definidos en medio de la prueba, esta herramienta nos permite generar un dato a partir de las categorías que tienen predefinidas tales como números, url, email, entre otras especificadas en su [README](https://github.com/marak/Faker.js/). Para generar el dato basta con importar la variable faker y llamar la categoría de datos que se necesita.

```jsx
const faker = require('faker');
// Escenario F24 - Should try to change with all characters insecure password then change user password and login whith wrong password
let newPassword = faker.internet.password();
```

### Escenarios