
# Sistema de Control de Rescates y Adopciones Animales

## Actividad #5: Desarrollo de una Librería de Componentes UI

## Descripción del proyecto

Este proyecto consiste en el desarrollo de una biblioteca de componentes
visuales reutilizables (UI Kit), utilizando HTML5 y CSS3 puro, para el
Sistema de Control de Rescates y Adopciones Animales.

Su finalidad es establecer una línea gráfica consistente, accesible
y adaptable a diferentes tamaños de pantalla.

## Tecnologías utilizadas

- HTML5
- CSS3 puro
- Visual Studio Code
- Git
- GitHub

## Estructura del proyecto

    sistema-rescate-adopcion-ui/
    ├── index.html
    ├── README.md
    └── css/
        └── style.css

## Paleta de colores

| Color | Código hexadecimal | Uso |
|-------|--------------------|-----|
| Primario | #247A55 | Acciones principales |
| Secundario | #306B9A | Acciones secundarias |
| Éxito | #176B3A | Estados positivos |
| Error | #BC2637 | Acciones de peligro |
| Advertencia | #E6A23C | Advertencias |

Los colores se encuentran definidos mediante variables CSS en :root,
permitiendo mantener una identidad visual uniforme.

## Componentes desarrollados

### 1. Botones

Se desarrollaron tres tipos de botones reutilizables:

- btn-primario: acciones principales.
- btn-secundario: acciones secundarias.
- btn-peligro: acciones de eliminación.

Ejemplo de uso:

    <button class="btn btn-primario">
        Registrar rescate
    </button>

Los botones incluyen las pseudoclases :hover, :focus y :active.

### 2. Formularios

Se implementaron campos de texto y listas desplegables con bordes,
espaciado interno y efectos visuales al recibir el foco.

Ejemplo de uso:

    <div class="campo">
        <label for="nombre">Nombre del animal</label>
        <input type="text" id="nombre">
    </div>

### 3. Tarjetas

Las tarjetas permiten mostrar información de los animales rescatados,
como nombre, tipo, edad, estado y nivel de urgencia.

Ejemplo de uso:

    <article class="tarjeta">
        <div class="contenido-tarjeta">
            <h3>Max</h3>
            <p>Tipo: Perro</p>
        </div>
    </article>

### 4. Alertas y estados

Las etiquetas permiten identificar visualmente la prioridad de los casos.

- badge-alta: urgencia alta.
- badge-media: urgencia media.
- badge-baja: urgencia baja.
- badge-exito: animal rescatado.
- badge-adopcion: animal en adopción.

Ejemplo de uso:

    <span class="badge badge-alta">
        Urgencia alta
    </span>

## Características del Design System

- Variables CSS mediante :root.
- Modelo de cajas con box-sizing: border-box.
- Selectores avanzados y selectores de atributos.
- Pseudoclases de interacción.
- Clases reutilizables.
- Bordes redondeados y sombras.
- Diseño responsive mediante media queries.
- Indicadores visuales de foco.
- Reducción de animaciones según las preferencias del usuario.

## Cómo ejecutar el proyecto

1. Clonar el repositorio:

    git clone https://github.com/echavarria8483-dev/sistema-rescate-adopcion-ui.git

2. Abrir la carpeta del proyecto.
3. Abrir el archivo index.html en un navegador web.

No es necesario instalar dependencias ni frameworks.

## Control de versiones

Se utiliza la metodología Gitflow mediante las siguientes ramas:

- main: rama principal.
- develop: rama de desarrollo.
- feature/ui-kit: rama destinada al desarrollo de los componentes UI.

Los avances se registran mediante commits descriptivos.

## Alcance

El proyecto es una demostración visual de componentes reutilizables.
No incluye conexión a una base de datos ni almacenamiento de registros.

## Autor

Estalin Rafael Chavarria Quilumba

Universidad Técnica de Manabí

Carrera de Tecnología de la Información.


## Implementación de Diseño Adaptable y Layout

### Descripción

Se integró la biblioteca de componentes del Design System
en tres páginas estructurales del Sistema de Control de
Rescates y Adopciones Animales.

### Páginas implementadas

- dashboard.html: Panel de control con estadísticas y rescates recientes.
- reportar.html: Formulario para reportar animales que necesitan ayuda.
- rescates.html: Listado de rescates con búsqueda y filtros de urgencia.

### Tecnologías utilizadas

- HTML5.
- CSS3.
- Flexbox.
- CSS Grid.
- Media Queries.
- JavaScript.
- Git y GitHub.

### Diseño adaptable

| Dispositivo | Resolución | Distribución de tarjetas |
|-------------|------------|--------------------------|
| Computadora | Mayor a 1024 px | 3 columnas |
| Tablet | Entre 601 y 1024 px | 2 columnas |
| Celular | Hasta 600 px | 1 columna |

### Componentes reutilizados

- Botones primarios, secundarios y de peligro.
- Campos de entrada y listas desplegables.
- Tarjetas informativas.
- Etiquetas de niveles de urgencia.
- Colores corporativos.

### Rama de desarrollo

feature/responsive-layout

### Ejecución del proyecto

Abrir el archivo dashboard.html en un navegador web.
También se puede utilizar la extensión Live Server
de Visual Studio Code.

### Alcance

El sistema utiliza datos de demostración.
No requiere una conexión a una base de datos.
