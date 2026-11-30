# ✈️ MundoViajes — Agencia de Viajes

Aplicación web desarrollada con **React y Vite** que permite explorar destinos turísticos y consultar información de vuelos y hoteles mediante una interfaz intuitiva, moderna y adaptable a diferentes dispositivos.

El proyecto integra una **API REST simulada mediante Mock Service Worker (MSW)** para consultar destinos turísticos y un **servicio GraphQL simulado**, utilizando **Apollo Client**, para obtener información detallada de vuelos y hoteles.

## 🌐 Aplicación publicada

**MundoViajes está disponible en GitHub Pages:**

https://franciscohenriquezalvarez.github.io/Bimestre_09_DFII_Exp2_S5_FranciscoHenriquez/

**Repositorio GitHub:**

https://github.com/FranciscoHenriquezAlvarez/Bimestre_09_DFII_Exp2_S5_FranciscoHenriquez

## Características principales

- Exploración de destinos turísticos internacionales.
- Visualización de información y actividades de cada destino.
- Navegación entre páginas mediante React Router.
- Consultas HTTP utilizando la API Fetch.
- Simulación de servicios REST mediante Mock Service Worker.
- Consultas GraphQL mediante Apollo Client.
- Visualización de vuelos y hoteles asociados a cada destino.
- Presentación de precios, fechas y disponibilidad.
- Gestión de estados de carga, error y ausencia de resultados.
- Manejo de errores y posibilidad de reintentar consultas.
- Optimización de solicitudes REST mediante caché en memoria.
- Cancelación de solicitudes mediante AbortController.
- Cambio entre modo claro y oscuro, conservando la preferencia del usuario.
- Diseño adaptable a dispositivos móviles, tabletas y computadores.
- Pruebas automatizadas de servicios, consultas GraphQL y componentes React.
- Publicación en GitHub Pages mediante `gh-pages`.

## Tecnologías utilizadas

- **React 19:** desarrollo de componentes e interfaces de usuario.
- **Vite 8:** entorno de desarrollo y compilación.
- **JavaScript:** lógica y funcionalidades de la aplicación.
- **React Router:** navegación y gestión de rutas.
- **CSS3:** estilos y diseño adaptable.
- **Mock Service Worker (MSW):** simulación de servicios REST y GraphQL.
- **Fetch API:** realización de solicitudes HTTP.
- **GraphQL:** consultas estructuradas de vuelos y hoteles.
- **Apollo Client 4:** ejecución de consultas GraphQL y gestión de resultados.
- **Vitest:** ejecución de pruebas automatizadas.
- **React Testing Library:** pruebas de componentes e interacciones.
- **ESLint:** análisis estático y verificación del código.
- **gh-pages:** publicación de la aplicación en GitHub Pages.

## Requisitos previos

Para ejecutar el proyecto es necesario contar con:

- Node.js compatible con Vite 8.
- npm.
- Un navegador web moderno.

## Instalación y ejecución

**1. Clonar el repositorio**

```bash
git clone https://github.com/FranciscoHenriquezAlvarez/Bimestre_09_DFII_Exp2_S5_FranciscoHenriquez.git
```

**2. Acceder al directorio del proyecto**

```bash
cd Bimestre_09_DFII_Exp2_S5_FranciscoHenriquez
```

**3. Instalar las dependencias**

```bash
npm install
```

**4. Iniciar el entorno de desarrollo**

```bash
npm run dev
```

La aplicación estará disponible en la dirección local indicada por Vite.

El proyecto incluye el archivo `public/mockServiceWorker.js`, necesario para el funcionamiento de Mock Service Worker.

### Vista previa de producción

Para generar los archivos de producción:

```bash
npm run build
```

Para ejecutar una vista previa:

```bash
npm run preview
```

Se debe abrir la dirección completa indicada por Vite, incluyendo la ruta base del repositorio.

### Publicación en GitHub Pages

Para publicar la aplicación:

```bash
npm run deploy
```

Este comando ejecuta automáticamente:

1. `predeploy`, que genera los archivos de producción mediante `npm run build`.
2. `deploy`, que publica la carpeta `dist` utilizando `gh-pages`.

La publicación utiliza la rama `gh-pages` y la carpeta raíz `/(root)`.

## Estructura del proyecto

```text
evidencias/
├── 01_Catalogo_Edge_Chrome.png
├── 02_Inicio_Edge_Chrome.png
├── 03_Vuelos_Edge_Chrome.png
├── 04_Hoteles_Edge_Chrome.png
├── 05_Modo_Oscuro_Edge_Chrome.png
├── 06_Responsividad_Tablet_Edge_Chrome.png
├── 07_Responsividad_Movil_Edge_Chrome.png
└── 08_Detalle_Movil_Edge_Chrome.png

public/
├── 404.html
├── favicon.svg
├── icons.svg
└── mockServiceWorker.js

src/
├── components/
│   └── DestinoCard.jsx
├── graphql/
│   ├── client.js
│   └── queries.js
├── mocks/
│   ├── browser.js
│   └── handlers.js
├── pages/
│   ├── Inicio.jsx
│   ├── Destinos.jsx
│   ├── DetalleDestino.jsx
│   └── NotFound.jsx
├── services/
│   └── destinosService.js
├── test/
│   ├── setup.js
│   ├── destinosService.test.js
│   ├── Destinos.test.jsx
│   ├── graphqlQueries.test.js
│   └── DetalleDestino.test.jsx
├── App.jsx
├── index.css
└── main.jsx

index.html
package.json
vite.config.js
README.md
```

### Organización

- **evidencias:** capturas de las pruebas de compatibilidad y diseño responsivo.
- **public:** archivos estáticos, iconos y recursos para GitHub Pages y MSW.
- **components:** componentes reutilizables de la interfaz.
- **graphql:** configuración de Apollo Client y consultas GraphQL.
- **mocks:** configuración y controladores de los servicios simulados.
- **pages:** componentes correspondientes a las distintas páginas.
- **services:** funciones de comunicación con la API REST.
- **test:** configuración y pruebas automatizadas de servicios, consultas y componentes.
- **App.jsx:** configuración general de la aplicación y sus rutas.
- **index.css:** estilos globales.
- **main.jsx:** punto de entrada de React.
- **vite.config.js:** configuración de Vite, Vitest y la ruta base de publicación.

## API REST simulada

La aplicación utiliza Mock Service Worker para interceptar solicitudes HTTP y proporcionar respuestas basadas en datos ficticios.

### Consultar destinos turísticos

```http
GET /api/destinos
```

Obtiene el listado de destinos turísticos disponibles.

Cada destino incluye:

- Identificador.
- Nombre.
- País.
- Descripción.
- Actividades turísticas.

Los destinos disponibles son **París, Roma, Tokio y Cancún**.

La información se obtiene dinámicamente mediante la API REST simulada.

En GitHub Pages, el endpoint utiliza la ruta base del repositorio para mantener la compatibilidad con el alojamiento.

## Servicio GraphQL simulado

La aplicación utiliza Apollo Client para ejecutar consultas GraphQL y obtener información relacionada con los destinos turísticos.

Mock Service Worker intercepta las consultas y proporciona respuestas simuladas.

### Consultar vuelos por destino

**Operación:** `ObtenerVuelos`

```graphql
query ObtenerVuelos($destinoId: ID!) {
  vuelos(destinoId: $destinoId) {
    id
    aerolinea
    origen
    destino
    precio
    duracion
    fechaSalida
    fechaLlegada
    asientosDisponibles
  }
}
```

Obtiene los vuelos asociados al destino seleccionado, incluyendo precios, duración, fechas y disponibilidad de asientos.

### Consultar hoteles por destino

**Operación:** `ObtenerHoteles`

```graphql
query ObtenerHoteles($destinoId: ID!) {
  hoteles(destinoId: $destinoId) {
    id
    nombre
    ciudad
    estrellas
    precioNoche
    fechaEntrada
    fechaSalida
    habitacionesDisponibles
  }
}
```

Obtiene los hoteles asociados al destino seleccionado, incluyendo categoría, precio por noche, fechas y disponibilidad de habitaciones.

Ambas consultas utilizan el identificador del destino para recuperar la información correspondiente.

## Gestión de solicitudes

La comunicación con los servicios REST y GraphQL contempla diferentes situaciones:

- **Carga:** se informa al usuario mientras se procesa una solicitud.
- **Consulta exitosa:** se presentan los datos obtenidos.
- **Error:** se muestra un mensaje y una opción para reintentar.
- **Sin resultados:** se informa cuando no existen datos disponibles.
- **Destino inexistente:** se presenta un mensaje cuando el destino solicitado no existe.

Además, el servicio REST utiliza una caché en memoria para reutilizar información previamente consultada y `AbortController` para gestionar la cancelación de solicitudes.

Apollo Client administra las consultas GraphQL y su caché de resultados.

## Interfaz y navegación

La aplicación dispone de las siguientes secciones:

- **Inicio:** presentación de MundoViajes y acceso a los destinos turísticos.
- **Destinos:** catálogo de destinos turísticos con información, actividades y acceso a vuelos y hoteles.
- **Detalle del destino:** presentación de vuelos y hoteles asociados al destino seleccionado.
- **Página no encontrada:** manejo de rutas inexistentes.
- **Modo claro y oscuro:** opción de cambio de tema desde el encabezado.

## Pruebas automatizadas

El proyecto incorpora pruebas automatizadas mediante Vitest y React Testing Library, organizadas en `src/test/`:

- `destinosService.test.js`: servicio REST de destinos.
- `Destinos.test.jsx`: componente de listado de destinos.
- `graphqlQueries.test.js`: consultas GraphQL.
- `DetalleDestino.test.jsx`: componente de detalle del destino.

Estas pruebas complementan las verificaciones manuales de compatibilidad y diseño responsivo descritas a continuación. No se presentan como sustituto de las pruebas en navegadores.

## Pruebas de compatibilidad entre navegadores

Como complemento a la entrega de la Semana 05, se documentan las pruebas manuales de la aplicación publicada en GitHub Pages, utilizando Microsoft Edge y Google Chrome.

### Metodología

Se compararon las vistas de la aplicación en ambos navegadores, abiertos simultáneamente, utilizando el mismo destino (París) para las consultas de vuelos y hoteles. Se revisaron la presentación de los contenidos, la navegación entre las vistas, los resultados de los servicios simulados y la visualización del modo oscuro.

Para las pruebas de diseño responsivo se utilizaron las herramientas de desarrollador de ambos navegadores, configurando las mismas dimensiones de pantalla. En las capturas, Microsoft Edge se encuentra a la izquierda y Google Chrome a la derecha.

### Resultados de compatibilidad

| Verificación | Microsoft Edge | Google Chrome | Evidencia |
| --- | --- | --- | --- |
| Visualización del catálogo de destinos | Correcta | Correcta | 01 |
| Visualización de la página de inicio | Correcta | Correcta | 02 |
| Presentación de vuelos de París | Correcta | Correcta | 03 |
| Presentación de hoteles de París | Correcta | Correcta | 04 |
| Visualización del modo oscuro | Correcta | Correcta | 05 |
| Activación de Mock Service Worker | Confirmada | Confirmada | 06–08 |
| Solicitud REST `GET /api/destinos` | 200 OK | 200 OK | 06–08 |
| Consulta GraphQL `ObtenerVuelos` | 200 OK | 200 OK | 06–08 |
| Consulta GraphQL `ObtenerHoteles` | 200 OK | 200 OK | 06–08 |

Los registros visibles en las consolas de desarrollo muestran la activación de MSW y respuestas exitosas de las operaciones REST y GraphQL simuladas. Los registros corresponden a las consultas realizadas durante la sesión de navegación; no implican que cada cambio de tamaño de pantalla genere una nueva solicitud.

## Pruebas de diseño responsivo

### Dimensiones evaluadas

| Formato | Dimensiones de la vista | Método |
| --- | --- | --- |
| Escritorio | Ventanas de navegador en paralelo | Visualización directa |
| Tablet | 768 × 1024 px | Emulación mediante DevTools |
| Móvil | 390 × 844 px | Emulación mediante DevTools |

Las pruebas de tablet y móvil se realizaron en orientación vertical mediante emulación de pantalla, no en dispositivos físicos.

### Resultados de responsividad

| Vista evaluada | Microsoft Edge | Google Chrome | Observación |
| --- | --- | --- | --- |
| Escritorio: catálogo y detalle | Correcta | Correcta | Tarjetas distribuidas en dos columnas en las vistas capturadas. |
| Tablet: detalle de París | Correcta | Correcta | Tarjetas de vuelos reorganizadas en una columna. |
| Móvil: inicio | Correcta | Correcta | Encabezado reorganizado, textos ajustados y botón de exploración visible. |
| Móvil: detalle de París | Correcta | Correcta | Encabezado y contenido ajustados al ancho disponible, con tarjetas en una columna. |

En las áreas visibles de las capturas no se observan desbordamientos horizontales ni diferencias relevantes de distribución entre los navegadores. El contenido que excede la altura de la pantalla se presenta mediante desplazamiento vertical.

## Evidencias visuales

Las capturas se encuentran en la carpeta `evidencias/`, ubicada en la raíz del proyecto. Todas muestran la versión publicada en GitHub Pages, con Microsoft Edge a la izquierda y Google Chrome a la derecha.

### 01. Catálogo de destinos en escritorio

Se observa la presentación de destinos, países, descripciones, actividades y botones de acceso al detalle.

![Catálogo de destinos en escritorio: Microsoft Edge y Google Chrome](evidencias/01_Catalogo_Edge_Chrome.png)

### 02. Página de inicio en escritorio

Se observa el encabezado, la navegación, el botón de exploración y el pie de página.

![Página de inicio en escritorio: Microsoft Edge y Google Chrome](evidencias/02_Inicio_Edge_Chrome.png)

### 03. Consulta de vuelos en escritorio

Se presentan los vuelos de París con aerolíneas, origen, destino, duración, fechas, disponibilidad y precios coincidentes.

![Consulta de vuelos en escritorio: Microsoft Edge y Google Chrome](evidencias/03_Vuelos_Edge_Chrome.png)

### 04. Consulta de hoteles en escritorio

Se presentan los hoteles de París con categoría, fechas, disponibilidad y precio por noche.

![Consulta de hoteles en escritorio: Microsoft Edge y Google Chrome](evidencias/04_Hoteles_Edge_Chrome.png)

### 05. Modo oscuro en escritorio

Se observa la aplicación del tema oscuro en la vista de vuelos de París en ambos navegadores.

![Modo oscuro en escritorio: Microsoft Edge y Google Chrome](evidencias/05_Modo_Oscuro_Edge_Chrome.png)

### 06. Responsividad en tablet (768 × 1024 px)

Se observa el detalle de París con las tarjetas de vuelos en una columna y los registros exitosos de MSW en las consolas.

![Responsividad en tablet (768 × 1024 px): Microsoft Edge y Google Chrome](evidencias/06_Responsividad_Tablet_Edge_Chrome.png)

### 07. Responsividad en móvil (390 × 844 px)

Se observa la página de inicio con el encabezado reorganizado, el texto ajustado y el botón de exploración visible.

![Responsividad en móvil (390 × 844 px): Microsoft Edge y Google Chrome](evidencias/07_Responsividad_Movil_Edge_Chrome.png)

### 08. Detalle del destino en móvil (390 × 844 px)

Se observa el detalle de París y la sección de vuelos adaptados al ancho de pantalla, con los registros de las consultas en las consolas.

![Detalle del destino en móvil (390 × 844 px): Microsoft Edge y Google Chrome](evidencias/08_Detalle_Movil_Edge_Chrome.png)

## Conclusiones de las pruebas

Las evidencias documentadas muestran resultados consistentes en Microsoft Edge y Google Chrome para las vistas y operaciones evaluadas. Se observa la presentación de los datos REST y GraphQL simulados, la visualización del modo oscuro y la adaptación de la interfaz a las dimensiones de escritorio, tablet y móvil indicadas.

El alcance de estas verificaciones corresponde a los dos navegadores y a las vistas documentadas; no constituye una certificación de compatibilidad con todos los navegadores o dispositivos.