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

| ID  | Escenarios de prueba                                                                                              | Generación de datos        |
|-----|-------------------------------------------------------------------------------------------------------------------|----------------------------|
| F01 | Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se genera cuerpo y título del post |
| F02 | Iniciar sesión → Crear el post con cuerpo HTML inválidos y título → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se generan tags de HTML y título |
| F07 | Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Ir al sitio web → Verificar que esté el post. | Se genera cuerpo y título del post |
| F08 | Iniciar sesión → Crear el post con cuerpo HTML inválidos y título → Volver al listado de posts → Ir al sitio web → Verificar que esté el post. | Se generan tags de HTML y título | 
| F13 | Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Editar el post → Escribir una fecha de publicación mayor a la actual → Verificar que salga error 'Must be in the past'. | Se genera cuerpo, título y fecha futura |
| F14 | Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Editar el post → Escribir una hora de publicación mayor a la actual → Verificar que salga error 'Must be in the past'.| Se genera cuerpo, título y hora futura |
| F41 | Iniciar sesión → Ir a editar perfil → Editar website → Guardar → Ir a posts → Ir a perfil → verificar que website | Se genera website          |
| F42 | Iniciar sesión → Ir a editar perfil → Editar website con correo → Verificar error                                 | Se genera correo           |
| F43 | Iniciar sesión → Ir a editar perfil → Editar website con un entero → Verificar error                              | Se generao entero          |
| F44 | Iniciar sesión → Ir a editar perfil → Editar website con una oración → Verificar error                            | Se genera oración          |
| F45 | Iniciar sesión → Ir a editar perfil → Editar website que excede los caracteres → Verificar error                  | Se genera website invalido |
| F49 | Iniciar sesión → Crear page con cuerpo y título → Volver al listado de pages → Filtrar por published pages → Verificar que esté la page. | Se genera cuerpo y título de la página |
| F50 | Iniciar sesión → Crear page con cuerpo HTML inválidos y título → Volver al listado de pages → Filtrar por published pages → Verificar que esté la page. | Se genera tags HTML y título de la página |
| F55 | Iniciar sesión → Guardar como draft el page con cuerpo y título → Volver al listado de pages → Filtrar por drafted pages → Verificar que esté el page → Volver a editar el page → Publicar el page → Volver al listado de pages → Filtrar por published pages → Verificar que esté el page. | Se genera cuerpo y título de la página|
| F56 | Iniciar sesión → Guardar como draft el page con cuerpo y título → Volver al listado de pages → Filtrar por drafted pages → Verificar que esté el page → Volver a editar el page →  Agregar  URLs inválidas Spotify → Publicar el page → Volver al listado de pages → Filtrar por published pages → Verificar que esté el page. | Se genera cuerpo, título y urls inválidas para Spotify |
|F08.a|Iniciar sesión → Crear el post con cuerpo OK y título OK→ Volver al listado de posts → Ir al sitio web → Verificar que esté el post → Volver al listado de posts → Eliminar el post → Ir al sitio web → Verificar que no esté.|Se genera cuerpo y título del post|
|F09.a|Iniciar sesión → Guardar como draft la page con cuerpo OK y título OK→ Volver al listado de pages → Filtrar por drafted pages → Verificar que esté la page.|Se genera cuerpo y título del post|
|F10.a|Iniciar sesión → Crear el page con cuerpo OK y título OK→ Volver al listado de pages → Editar el page → Escribir una fecha de publicación mayor a la actual → Verificar que salga error 'Must be in the past'.|Se genera cuerpo y título del post|

## Pool de datos (pseudo) aleatorio dinámico

### Generación de datos

En la generación de datos de esta técnica usamos un acercamiento muy parecido a Pool de datos a-priori utilizando Mockaroo como herramienta principal, de igual forma, generamos un schema que define los tipos de datos que se utilizarán en las pruebas.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_3.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_3.png?raw=true)

Para este caso se definen los siguientes tipos de datos: palabra, email, oración, URL y slug. Una vez realizado el schema se define un Mock API que va a ser utilizado para acceder los datos de forma dinámica en medio de los escenarios y que retornara una respuesta JSON.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_slug.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_slug.png?raw=true)

Se realizo la publicación de Apis, para la generación de la data aleatoria basada en el modelo de Ghost, para las entidades, Post, Pages y Tags.

![https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_api.png?raw=true](https://github.com/wrravelo2021/pruebasE2EMISO/blob/master/img/generacion_datos_api.png?raw=true)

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

| ID  | Escenarios de prueba                                                                                  | Generación de datos      |
|-----|-------------------------------------------------------------------------------------------------------|--------------------------|
| F03 | Iniciar sesión → Crear el post con cuerpo URLs inválidas YouTube y título → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se genera título y urls |
| F04 | Iniciar sesión → Crear el post con cuerpo imágenes unsplash y título → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se genera título y palabras de búsqueda |
| F09 | Iniciar sesión → Crear el post con cuerpo URLs inválidas Twitter y título → Volver al listado de posts → Ir al sitio web → Verificar que esté el post. | Se genera título y urls |
| F10 | Iniciar sesión → Crear el post con cuerpo imágenes unsplash y título → Volver al listado de posts → Ir al sitio web → Verificar que esté el post. | Se genera título y palabras de búsqueda |
| F15 | Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Editar el post → Escribir tag inexistente → Escribir una fecha de publicación mayor a la actual → Verificar que salga error 'Must be in the past'. | Se genera cuerpo, título, tag, fecha futura |
| F35 | Iniciar sesión → Ir a editar perfil → Editar slug vacio → Verificar error                             | Se genera slug           |
| F36 | Iniciar sesión → Ir a editar perfil → Editar slug con un URL → Verificar error                        | Se genera slug y URL     |
| F38 | Iniciar sesión → Ir a editar perfil → Editar slug con oración que contiene espacios → Verificar error | Se genera slug y oración |
| F39 | Iniciar sesión → Ir a editar perfil → Editar slug con correo electronico → Verificar error            | Se genera correo         |
| F40 | Iniciar sesión → Ir a editar perfil → Editar slug que excede los caracteres → Verificar error         | Se genera slug invalido  |
| F46 | Iniciar sesión → Crear el post con cuerpo HTMLs inválidos y título → Volver al listado de posts → Editar el post → Escribir una fecha de publicación mayor a la actual → Verificar que salga error 'Must be in the past'. | Se genera título, tags de HTML y fecha futura |
| F51 | Iniciar sesión → Crear page con cuerpo URLs inválidas CodePen y título → Volver al listado de pages → Filtrar por published pages → Verificar que esté la page. | Se genera título y URLs |
| F52 | Iniciar sesión → Crear page con cuerpo imágenes unsplash y título → Volver al listado de pages → Filtrar por published pages → Verificar que esté la page. | Se genera título, palabras de búsqueda |
| F57 | Iniciar sesión → Guardar como draft el page con cuerpo y título con más de 255 caracteres → Verificar que no se pueda volver atrás → Ingresar menos caracteres → Volver al listado de pages → Filtrar por drafted pages → Verificar que esté el page → Volver a editar el page → Publicar el page → Volver al listado de pages → Filtrar por published pages → Verificar que esté el page. | Se genera título largo, título corto y cuerpo |
| F58 | Iniciar sesión → Guardar como draft el page con cuerpo URLs inválidas SoundCloud y título → Volver al listado de pages → Filtrar por drafted pages → Verificar que esté el page → Volver a editar el page → Publicar el page → Volver al listado de pages → Filtrar por published pages → Verificar que esté el page. | Se generan URLs y título |
|	F61	|	Iniciar sesión → Crear un post → Agendar el post → Volver al listado de posts → Filtrar por posts agendados → Verificar que esté el post.	|	Titulo del Post y cuerpo del Post	|
|	F62	|	Iniciar sesión → Crear un post con titulo fuera del rango → Validar que no permita agendar → Modificar el titulo dentro del rango → Agendar el post → Volver al listado de posts → Filtrar po posts angedados → Verificar que este el post.	|	Cuerpo del post	|
|	F63	|	Iniciar sesión → Crear un post → Agendar el post → Volver al listado de posts → Filtrar por posts agendados → Verificar que esté el post → Seleccionar el post → desagendar el post → Volver al listado de posts → Filtar por posts en borrador → Verificar que este el post.	|	Titulo del Post y cuerpo del Post	|
|	F64	|	Iniciar sesión → Crear un post con Metadata→ Agendar el post → Volver al listado de posts → Filtrar por posts agendados → Verificar que esté el post.	|	Titulo del Post, cuerpo del Post, titulo de la metadata y descripción de la metadata.	|
|	F65	|	Iniciar sesión → Crear un post con Metadata fuera del rango→ Agendar el post → Validar que se muestre el error → Modificar metadata dentro del rango → Agendar el post → Volver al listado de posts → Filtrar por posts agendados → Verificar que esté el post.	|	Titulo del Post, cuerpo del Post y descripción de la metadata.	|
|	F66	|	Iniciar sesión → Crear un post → Agendar el post → Volver al listado de posts →Filtrar por posts agendados → Verificar que esté el post → Seleccionar el post →Reagendar el post → Volver al listado de posts →Filtrar por posts agendados → Verificar que esté el post.	|	Titulo del Post y cuerpo del Post	|
|	F67	|	Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Ir al sitio web → Verificar que esté el post → Volver al listado de posts → Editar el post → Ir al sitio web → Verificar que esté la edición.	|	Titulo del Post y cuerpo del Post	|
|	F68	|	Iniciar sesión → Crear una page → Agendar la page → Volver al listado de pages → Filtrar por pages agendads → Validar que este la page → Seleccionar la page del listado → Eliminar la page → Ir al listad de pages → Verificar que a no esté en el listado.edición.	|	Titulo de la Page y cuerpo de la Page	|
|	F70	|	Iniciar sesión → Crear una page → Agendar la page → Volver al listado de pages → Filtrar por pages agendados → Verificar que esté el page.	|	Titulo de la Page y cuerpo de la Page	|
|	F71	|	Iniciar sesión → Crear una page con titulo fuera del rango → Validar que no permita agendar → Modificar el titulo dentro del rango → Agendar el page → Volver al listado de pages → Filtrar por pages angedados → Verificar que este el page.	|	Cuerpo de la Page	|
|	F72	|	Iniciar sesión → Crear una page → Agendar la page → Volver al listado de pages → Filtrar por pages agendados → Verificar que esté la page → Seleccionar la page → desagendar la page → Volver al listado de pages → Filtar por pages en borrador → Verificar que este la pages.	|	Titulo de la Page y cuerpo de la Page	|
|	F73	|	Iniciar sesión → Crear una page con Metadata→ Agendar la → Volver al listado de pages → Filtrar por pages agendados → Verificar que esté la page.	|	Titulo de la Page, cuerpo de la Page, titulo de la metadata y descripción de la metadata.	|
|	F74	|	Iniciar sesión → Crear una page con Metadata fuera del rango→ Agendar la page → Validar que se muestre el error → Modificar metadata dentro del rango → Agendar la page → Volver al listado de pages → Filtrar por pages agendadas → Verificar que esté la page.	|	Titulo de la Page, cuerpo de la Page y descripción de la metadata.	|
|	F75	|	Iniciar sesión → Crear una page → Agendar la page → Volver al listado de pages →Filtrar por pages agendadas → Verificar que esté la page → Seleccionar la page →Reagendar la page → Volver al listado de pages →Filtrar por pages agendadas → Verificar que esté la page.	|	Titulo de la Page y cuerpo de la Page	|
|	F76	|	Iniciar sesión → Ir a tags → Crear el tag → Ir a posts → Crear el post con el tag → Ir posts → Filtrar por tag → Verificar que este el post.	|	Titulo del Post, cuerpo del Post, nombre del tag y descripción del tag.	|
|	F77	|	Iniciar sesión → Ir a tags → Crear el tag → Ir a pages → Crear una page con el tag → Ir a pages → Filtrar pages por tag creado → Verificar que este la page.	|	Titulo de la Page, cuerpo de la Page, nombre del tag y descripción del tag.	|
|	F78	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar Informacion de metadata → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag, titulo de la metadata y descripción de la metadata.	|
|	F79	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar titulo de metadata fuera del rango → Validar error → Corregir el titulo de metadata → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag y descripción de la metadata.	|
|	F80	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar descripción de metadata fuera del rango → Validar error → Corregir la descripción de metadata → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag y el titulo de la metadata.	|
|	F81	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar nombre del tag fuera del rango → Validar error → Corregir la información para el nombre del tag → Ir a listado de tags→ Verificar que este el tag.	|	Descripción del tag	|
|	F82	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar descripción fuera del rango → Validar error → Corregir la información de la descripción → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag	|
|	F83	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar un color al tag → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag y color del tag	|
|	F84	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar un valor de color invalido →Validar error → Corregir el valor del color → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag y color del tag	|
|	F85	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar una url canonica → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag, titulo de la metadata , descripción de la metadata y url canonica.	|
|	F86	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar una url canonica con formato invalido →Validar error → Corregir el formato de la url canonica → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag, descripción del tag, titulo de la metadata y descripción de la metadata.	|
|	F87	|	Iniciar sesión → Ir a tags → Crear un tag interno → Ir a listado de tags → Seleccionar la opción de tags internos → Verificar que este el tag.	|	Nombre del tag y descripción del tag.	|
|	F88	|	Iniciar sesión → Ir a tags → Crear un tag interno → Ir a listado de tags → Seleccionar la opción de tags internos → Verificar que este el tag → Seleccionar el tag →Modificar el tag para que sea publico → Ir a listado de tags publicos → Verificar que este el tag publico	|	Nombre del tag y descripción del tag.	|
|	F89	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar un slug al tag → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag y descripción del tag.	|
|	F90	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar una imagen → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag y descripción del tag.	|
|F06.c|Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar Excerpt con un texto válido (299 char) → Volver al listado de posts → Verificar que esté el post.|Contenido del Excerpt |
|F06.d|Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar Excerpt con un texto inválido (301 char) → Validar error: "Excerpt cannot be longer than 300 characters."|Contenido del Excerpt|
|F06.e|Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → Metadata → editar 'Canonical URL' con un texto válido (https://etc) → Volver al listado de posts → Verificar que esté el post.|Contenido de campo "Canonical URL"|
|F06.f|Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → Metadata → editar 'Canonical URL' con un texto inválido → Validar error: " Please enter a valid URL "|Contenido de campo "Canonical URL"|
|F06.j|Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → Escribir una fecha de publicación inválida (0000-00-00) → Verificar que salga error 'Invalid date'.|Contenido campo "Fecha publicación"|
|F06.l|Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar la hora de la 'Publish date' con un texto inválido → Escribir una fecha de publicación inválida (0000-00-00)  → Validar error: "Invalid dateMust be in format: "15:00""|Contenido campo "Fecha publicación"|
|F09.d|Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar Excerpt con un texto válido (299 char) → Volver al listado de pages → Verificar que esté el page.|Contenido del Excerpt|
|F09.e|Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar Excerpt con un texto inválido (301 char) → Validar error: "Excerpt cannot be longer than 300 characters."|Contenido del Excerpt|
|F10.c|Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → Escribir una fecha de publicación inválida (0000-00-00) → Verificar que salga error 'Invalid date'.|Contenido campo "Fecha publicación"|
|F10.e|Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar la hora de la 'Publish date' con un texto inválido → Escribir una fecha de publicación inválida (0000-00-00)  → Validar error: "Invalid dateMust be in format: "15:00""|Contenido campo "Fecha publicación"|

## Escenario aleatorio

### Generación de datos

En la generación de datos de esta técnica utilizamos el paquete de NPM Faker.js versión 5.5.3 como herramienta principal para acceder a datos aleatorios definidos en medio de la prueba, esta herramienta nos permite generar un dato a partir de las categorías que tienen predefinidas tales como números, url, email, entre otras especificadas en su [README](https://github.com/marak/Faker.js/). Para generar el dato basta con importar la variable faker y llamar la categoría de datos que se necesita.

```jsx
const faker = require('faker');
// Escenario F24 - Should try to change with all characters insecure password then change user password and login whith wrong password
let newPassword = faker.internet.password();
```

### Escenarios

| ID  | Escenarios de prueba                                                                                                                                                                                                                                                                                                               | Generación de datos                        |
|-----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| F05 | Iniciar sesión → Crear el post con cuerpo y título con más de 255 caracteres → Verificar que no se puede volver atrás → Ingresar datos válidos → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se genera título corto, título largo y cuerpo |
| F06 | Iniciar sesión → Crear el post con cuerpo, título y excerpt con más de 300 caracteres → Verificar que no se puede volver atrás → Ingresar datos válidos → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se genera título y excerpt largos, título y excerpt cortos, y cuerpo |
| F11 | Iniciar sesión → Crear el post con cuerpo y título con más de 255 caracteres → Verificar que no se puede volver atrás → Ingresar datos válidos →  → Volver al listado de posts → Ir al sitio web → Verificar que esté el post. | Se genera cuerpo, título corto y título largo |
| F12 | Iniciar sesión → Crear el post con cuerpo, título y excerpt con más de 300 caracteres → Verificar que no se puede volver atrás → Ingresar datos válidos → Volver al listado de posts → Ir al sitio web → Verificar que esté el post. | Se genera título y excerpt largos, título y excerpt cortos, y cuerpo |
| F16 | Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Cerrar sesión → Ir al listado de post → Verificar que esté el post.                                                                                                                                                                              | Se genera titulo y cuerpo                  |
| F17 | Iniciar sesión → Crear el post con cuerpo y título invalido que excede numero de caracteres → Volver al listado de posts → Cerrar sesión → Ir al listado de post → Verificar que esté el post.                                                                                                                                     | Se genera titulo y cuerpo                  |
| F18 | Iniciar sesión → Guardar como draft el post con cuerpo y título → Volver al listado de posts → Filtrar por draft posts → Verificar que esté el post → Volver a editar el post → Publicar el post → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post.                                          | Se genera titulo y cuerpo                  |
| F19 | Iniciar sesión → Guardar como draft el post con cuerpo y título invalido que excede numero de caracteres → Volver al listado de posts → Filtrar por draft posts → Verificar que esté el post → Volver a editar el post → Publicar el post → Volver al listado de posts → Filtrar por published posts → Verificar que esté el post. | Se genera titulo y cuerpo                  |
| F20 | Iniciar sesión → Ir a editar perfil → Cambiar contraseña → Guardar → Cerrar sesión → Ingresar correo → Iniciar sesión con la contraseña vieja → Verificar que diga que la contraseña está mal.                                                                                                                                     | Se genera contraseña                       |
| F21 | Iniciar sesión → Ir a editar perfil → Cambiar contraseña vacia → Verificar error → Cambiar contraseña correcta → Guardar → Cerrar sesión → Ingresar correo → Iniciar sesión con la contraseña vieja → Verificar que diga que la contraseña está mal.                                                                               | Se genera contraseña                       |
| F22 | Iniciar sesión → Ir a editar perfil → Cambiar contraseña corta → Borrar contraseña → Cambiar contraseña correcta → Guardar → Cerrar sesión → Ingresar correo → Iniciar sesión con la contraseña vieja → Verificar que diga que la contraseña está mal.                                                                             | Se genera contraseña y contraseña invalida |
| F23 | Iniciar sesión → Ir a editar perfil → Cambiar contraseña solo numeros → Borrar contraseña → Cambiar contraseña correcta → Guardar → Cerrar sesión → Ingresar correo → Iniciar sesión con la contraseña vieja → Verificar que diga que la contraseña está mal.                                                                      | Se genera contraseña y contraseña invalida |
| F24 | Iniciar sesión → Ir a editar perfil → Cambiar contraseña solo palabras en minuscula → Borrar contraseña → Cambiar contraseña correcta → Guardar → Cerrar sesión → Ingresar correo → Iniciar sesión con la contraseña vieja → Verificar que diga que la contraseña está mal.                                                        | Se genera contraseña y contraseña invalida |
| F25 | Iniciar sesión → Ir a editar perfil → Cambiar contraseña excede numero de caracteres → Borrar contraseña → Cambiar contraseña correcta → Guardar → Cerrar sesión → Ingresar correo → Iniciar sesión con la contraseña vieja → Verificar que diga que la contraseña está mal.                                                       | Se genera contraseña y contraseña invalida |
| F26 | Iniciar sesión → Crea page con cuerpo y titulo → Volver al listado de pages → Ir al sitio web → Verificar que esté el page → Volver al listado de pages → Editar el page → Ir al sitio web → Verificar que esté la edición.                                                                                                        | Se genera titulo y cuerpo                  |
| F27 | Iniciar sesión → Crea page con cuerpo y titulo excede numero de caracteres → Volver al listado de pages → Ir al sitio web → Verificar que esté el page → Volver al listado de pages → Editar el page → Ir al sitio web → Verificar que esté la edición.                                                                            | Se genera titulo y cuerpo                  |
| F28 | Iniciar sesión → Ir a tags → Crear el tag → Ir a posts → Crear el post con el tag → Ir a tags → Borrar el tag → Ir al listado de posts → Editar post creado antes → Verificar que no esté el tag que borramos.                                                                                                                     | Se genera tag                              |
| F29 | Iniciar sesión → Ir a tags → Crear el tag → Ir a posts → Crear el post con el tag vacio → Verficiar error                                                                                                                                                                                                                          | Se genera tag                              |
| F30 | Iniciar sesión → Ir a tags → Crear el tag → Ir a posts → Crear el post con el tag que excede caracteres → Verficiar error                                                                                                                                                                                                          | Se genera tag y tag invalido               |
| F31 | Iniciar sesión → Ir a editar perfil → Cambiar correo → Cerrar sesión → Ingresar con nuevo correo                                                                                                                                                                                                                                   | Se genera correo                           |
| F32 | Iniciar sesión → Ir a editar perfil → Cambiar correo vacio → Verificar error                                                                                                                                                                                                                                                       | Se genera correo                           |
| F33 | Iniciar sesión → Ir a editar perfil → Cambiar correo por un URL → Verificar error                                                                                                                                                                                                                                                  | Se genera correo y URL                     |
| F34 | Iniciar sesión → Ir a editar perfil → Cambiar correo por uno que exceda → Verificar error                                                                                                                                                                                                                                          | Se genera correo y correo invalido         |
| F47 | Iniciar sesión → Crear el post con cuerpo URLs inválidas Vimeo y título → Volver al listado de posts → Editar el post → Escribir una fecha de publicación mayor a la actual → Verificar que salga error 'Must be in the past'. | Se generan URLs, título y fecha futura |
| F48 | Iniciar sesión → Crear el post con cuerpo y título → Escribir excerpt con más de 300 caracteres → Intentar publicar → Verificar error → Arreglar excerpt → Publicar → Volver al listado de posts → Editar el post → Escribir una fecha de publicación mayor a la actual → Verificar que salga error 'Must be in the past'. | Se generan cuerpo, título, excerpt corto, excerpt largo y fecha futura |
| F53 | Iniciar sesión → Crear page con cuerpo y título con más de 255 caracteres → Verificar que no se puede volver atrás → Ingresar datos válidos  → Volver al listado de pages → Filtrar por published pages → Verificar que esté la page. | Se genera cuerpo, título largo, título corto |
| F54 | Iniciar sesión → Crear page con cuerpo, título y excerpt con más de 300 caracteres → Verificar que no se puede volver atrás → Ingresar datos válidos → Volver al listado de pages → Filtrar por published pages → Verificar que esté la page. | Se genera cuerpo, título largo, título corto, excerpt largo y excerpt corto |
| F59 | Iniciar sesión → Guardar como draft el page con cuerpo y título → Volver al listado de pages → Filtrar por drafted pages → Verificar que esté el page → Volver a editar el page → Escribir título más de 255 caracteres → Validar error → Ingresar valores válidos → Publicar el page → Volver al listado de pages → Filtrar por published pages → Verificar que esté el page. | Se genera cuerpo, título corto, título largo |
| F60 | Iniciar sesión → Guardar como draft el page con cuerpo, título y excerpt con más de 300 caracteres → Volver al listado de pages → Filtrar por drafted pages → Verificar que esté el page → Volver a editar el page → Publicar el page → Volver al listado de pages → Filtrar por published pages → Verificar que esté el page. | Se genera cuerpo, título, excerpt corto y excerpt largo |
|	F62	|	Iniciar sesión → Crear un post con titulo fuera del rango → Validar que no permita agendar → Modificar el titulo dentro del rango → Agendar el post → Volver al listado de posts → Filtrar po posts angedados → Verificar que este el post.	|	Titulo del post invalido y titulo del post valido	|
|	F65	|	Iniciar sesión → Crear un post con Metadata fuera del rango→ Agendar el post → Validar que se muestre el error → Modificar metadata dentro del rango → Agendar el post → Volver al listado de posts → Filtrar por posts agendados → Verificar que esté el post.	|	Titulo de la metadata invalido y titulo de la metadata valido	|
|	F66	|	Iniciar sesión → Crear un post → Agendar el post → Volver al listado de posts →Filtrar por posts agendados → Verificar que esté el post → Seleccionar el post →Reagendar el post → Volver al listado de posts →Filtrar por posts agendados → Verificar que esté el post.	|	Fecha de agendamiento del post	|
|	F67	|	Iniciar sesión → Crear el post con cuerpo y título → Volver al listado de posts → Ir al sitio web → Verificar que esté el post → Volver al listado de posts → Editar el post → Ir al sitio web → Verificar que esté la edición.	|	Titulo del Post y cuerpo del post	|
|	F69	|	Iniciar sesión → Ir a editar perfil → Cambiar contraseña → Guardar → Cerrar sesión → Iniciar sesión con la nueva contraseña.	|	Nuevo password	|
|	F71	|	Iniciar sesión → Crear una page con titulo fuera del rango → Validar que no permita agendar → Modificar el titulo dentro del rango → Agendar el page → Volver al listado de pages → Filtrar por pages angedados → Verificar que este el page.	|	Titulos de la Page invalido y titulo de la Page valido	|
|	F74	|	Iniciar sesión → Crear una page con Metadata fuera del rango→ Agendar la page → Validar que se muestre el error → Modificar metadata dentro del rango → Agendar la page → Volver al listado de pages → Filtrar por pages agendadas → Verificar que esté la page.	|	Titulo de la metadata invalido y titulo de la metadata valido	|
|	F75	|	Iniciar sesión → Crear una page → Agendar la page → Volver al listado de pages →Filtrar por pages agendadas → Verificar que esté la page → Seleccionar la page →Reagendar la page → Volver al listado de pages →Filtrar por pages agendadas → Verificar que esté la page.	|	Fecha de agendamiento de la Page.	|
|	F79	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar titulo de metadata fuera del rango → Validar error → Corregir el titulo de metadata → Ir a listado de tags→ Verificar que este el tag.	|	Titulo de la metadata invalido y titulo de la metadata valido	|
|	F80	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar descripción de metadata fuera del rango → Validar error → Corregir la descripción de metadata → Ir a listado de tags→ Verificar que este el tag.	|	Descripción de la metadata invalido y descripción de la metadata valido	|
|	F81	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar nombre del tag fuera del rango → Validar error → Corregir la información para el nombre del tag → Ir a listado de tags→ Verificar que este el tag.	|	Nombre del tag invalido y nombre del tag valido.	|
|	F82	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar descripción fuera del rango → Validar error → Corregir la información de la descripción → Ir a listado de tags→ Verificar que este el tag.	|	Descripción del tag invalido y descripción del tag valido.	|
|	F84	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar un valor de color invalido →Validar error → Corregir el valor del color → Ir a listado de tags→ Verificar que este el tag.	|	Color del tag invalido	|
|	F86	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar una url canonica con formato invalido →Validar error → Corregir el formato de la url canonica → Ir a listado de tags→ Verificar que este el tag.	|	Url canonica inavalida y url canonica valida	|
|	F89	|	Iniciar sesión → Ir a tags → Crear el tag → Agregar un slug al tag → Ir a listado de tags→ Verificar que este el tag.	|	Slug para el tag	|
| F06.n | Iniciar sesión → Guardar como draft el post con cuerpo OK y título OK → Volver al listado de posts → Filtrar por drafted posts → Verificar que esté el post.                                                                                                                                                     | Título y cuerpo del post|
| F06.a | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar Post URL con un texto válido → Volver al listado de posts → Filtrar por recientemente editado → Verificar que esté el post.                                                                           | Campo "Post URL"|
| F06.b | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar Post URL con un texto muy largo (60mil char)→ Validar error: "Request was formatted incorrectly."                                                                                                     | Campo "Post URL"|
| F06.g | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → Code Injection → editar 'Post Header' con un texto inválido (> 65535 char) → Validar error: "  Header code cannot be longer than 65535 characters.  "                                                        | Code Injection - Post Header|
| F06.h | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → Code Injection → editar 'Post footer' con un texto inválido (> 65535 char) → Validar error: "Footer code cannot be longer than 65535 characters. "                                                           | Code Injection - Post Footer|
| F06.i | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → Escribir una fecha de publicación inválida (cadena string) → Verificar que salga error 'Invalid date format, must be YYYY-MM-DD'.                                                                            | Campo Date 'Publish date'|
| F06.k | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar la hora de la 'Publish date' con un texto inválido → Validar error: "Must be in format: "15:00""                                                                                                      | Campo Time de 'Publish date'|
| F06.m | Iniciar sesión → Ir a Post → Filtrar por drafted posts → Editar el primero en la lista → Settings → editar la hora de la 'Publish date' con un texto inválido → Escribir una fecha de publicación inválida (cadena string)  → Validar error: "Invalid date format, must be YYYY-MM-DDMust be in format: "15:00"" | Campo Date y TIme de 'Publish date'|
| F07.a | Iniciar sesión → Crear el post 1 con cuerpo OK y titulo OK→ Volver al listado de posts → Crear el post 2 con cuerpo OK y título OK→ Volver al listado de posts → Ordenar por fecha de creación → Verificar que el post 2 aparezca primero.                                                                       | Título y cuerpo de los post|
| F09.b | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar Page URL con un texto válido → Volver al listado de pages → Verificar que esté la page.                                                                                                               | Campo "Page URL"|
| F09.c | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar Page URL con un texto muy largo (60mil char)→ Validar error: "Request was formatted incorrectly."                                                                                                     | Campo "Page URL" |
| F09.f | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → Metadata → editar 'Canonical URL' con un texto inválido → Validar error: " Please enter a valid URL "                                                                                                        | Campo en Metadata 'Canonical URL'|
| F09.g | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → Code Injection → editar 'Page Header' con un texto inválido (> 65535 char) → Validar error: "  Header code cannot be longer than 65535 characters.  "                                                        | Campo en Code Injection 'Page Header'|
| F09.h | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → Code Injection → editar 'Page footer' con un texto inválido (> 65535 char) → Validar error: "Footer code cannot be longer than 65535 characters. "                                                           | Campo en Code Injection 'Page Footer'|
| F10.b | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → Escribir una fecha de publicación inválida (cadena string) → Verificar que salga error 'Invalid date format, must be YYYY-MM-DD'.                                                                            | Campo Date 'Publish date' |
| F10.d | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar la hora de la 'Publish date' con un texto inválido → Validar error: "Must be in format: "15:00""                                                                                                      | Campo Time de 'Publish date'|
| F10.f | Iniciar sesión → Ir a Page → Filtrar por drafted pages → Editar el primero en la lista → Settings → editar la hora de la 'Publish date' con un texto inválido → Escribir una fecha de publicación inválida (cadena string)  → Validar error: "Invalid date format, must be YYYY-MM-DDMust be in format: "15:00"" | Campo Date y TIme de 'Publish date'|