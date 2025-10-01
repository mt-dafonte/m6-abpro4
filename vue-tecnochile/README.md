# Vue 3 + Vite
# Módulo 6 - ABPRO4
# TECNO CHILE (Vue 3)

## Descripción del Proyecto
Prototipo funcional de tienda en línea para "Tecno Chile" con **Vue 3**:
- Los productos se gestionan mediante arrays reactivos de Vue 3 (ref y computed)
- El carrito persiste en localStorage, permitiendo mantener los productos agregados aunque se recargue la página
- Todos los componentes están desacoplados para fácil mantenimiento y escalabilidad
- Se utiliza Bootstrap 5 para el diseño y la implementación de offcanvas, botones y tablas responsivas
- Se implementa interacción en los elementos utilizando manejo de eventos Vue

El sitio incluye:
- Landing page responsivo
- Carrito de compras dinámico mediante **offcanvas**
- Persistencia de datos con **localStorage**
- Componentización completa usando Vue 3

---

## Integrantes del Equipo
- María Teresa de la Fuente
- Daniela Garrido Olivares
- Gonzalo Román Reyes

---

## Repositorio
🔗 [https://github.com/mt-dafonte/m6-abpro4]

---

## Tecnologías Utilizadas
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Frameworks/Librerías**: 
  - **Vue 3** (component-based architecture)
  - **Bootstrap 5** (diseño responsivo y componentes UI)
  - **Font Awesome** (íconos)
- **Almacenamiento**: LocalStorage (persistencia de usuario y carrito)

---

## Estructura del Proyecto

```bash
vue-tecnochile/
├── node_modules/
├── public/
│   └── img                  # Imágenes
├── src/
│   ├── assets/              
│   ├── components/          # Componentes reutilizables (Navbar, Footer, etc.)
│   │   ├── AboutUs.vue
│   │   ├── ApiProductos.vue
│   │   ├── Buscador.vue
│   │   ├── Carrusel.vue
│   │   ├── Cart.vue
│   │   ├── Contacto.vue
│   │   ├── FeaturedProductsCard.vue
│   │   ├── Footer.vue
│   │   ├── Formulario.vue
│   │   ├── NavBar.vue
│   │   ├── WelcomeTitle.vue
│   │   └── Whatsapp.vue
│   ├── data/     
│   │   └── products.json   
│   ├── services/
│   │   ├── api.js
│   │   └── auth.js
│   ├── store/  
│   │   └── auth.js    
│   ├── App.vue              # Componente raíz
│   ├── main.js              # Punto de entrada principal de Vue  
│   └── style.css            # Estilos globales
├── .gitignore
├── index.html
├── package-lock.json
├── package.json
├── vite.config.js
└── README.md


```

## Funcionalidades Implementadas

## Navegación y Estructura

- Navbar responsive con enlaces a todas las secciones y al carrito (offcanvas)
- Footer con íconos de redes sociales y enlaces importantes
- Diseño completamente responsivo (mobile-first)

## Landing Page

- Sección hero con carrusel de imágenes
- Sección "Productos Destacados" con cards interactivas
- Sección "Sobre Nosotros" con información de la empresa
- Área de contacto con formulario y mapa integrado

## Login

- Navbar dinámico muestra **Login** cuando no hay usuario autenticado y **Usuario** cuando las credenciales son correctas. Esto se valida mediante pruebas con 'localVue', utilizando un mock del servicio de autenticación ('auth.js') que simula un backend devolviendo una promesa: 'resolve' para el usuario autenticado y 'reject' para credenciales inválidas.
- Formulario de login muestra mensaje de error cuando las credenciales son falsas. Para ello implementa un **mock** del servicio de autenticación simulando un backend que devuelve una promesa que puede resolverse (usuario válido) o rechazarse (credenciales inválidas).  


## Área de Productos
- Cards de productos generadas dinámicamente con Vue 3
- Filtrado de productos mediante input de búsqueda
- Carrito de compras funcional en offcanvas
- Añadir o eliminar productos, con control de cantidad

## Carrito de Compras (Offcanvas)
- Mostrar productos agregados con ID, nombre, precio, cantidad y total por producto
- Botones para aumentar o disminuir cantidad
- Botón para eliminar productos individuales
- Botón "Vaciar Carrito" emite un evento desde el componente `Cart.vue` que llama a la función `vaciarCarrito()` en `App.vue`, la cual borra todos los productos del carrito y actualiza `localStorage`
- Cálculo automático del total
- Persistencia usando localStorage
- Contador de productos visible sobre el ícono del carrito en el navbar

## Interacción con el Usuario
- Solicitud de nombre y apellido al ingresar al sitio
- Mensaje personalizado de bienvenida

## Requerimientos Cumplidos
1.	Verificar que Navbar.vue muestre el menú item "Login" cuando el
usuario NO está autenticado (Utilice localVue)	✅
2.	Verificar que Navbar.vue muestre el menú ítem "Usuario" cuando el
usuario SI está autenticado (Utilice localVue).  ✅
3.	Verificar que el formulario de login en Login.vue muestra un error
cuando las credenciales de acceso son falsas (Use Mocks ó Stubs en
el servicio Auth y/o método login).	✅
4.	Crear boton para vaciar productos del carrito.	✅

## Instalación y Ejecución Local

### Instalar dependencias
cd vue-tecnoChile
npm install

### Ejecutar el servidor de desarrollo
npm run dev


### Abrir en navegador
Por defecto estará disponible en http://localhost:5173/ (o puerto indicado por Vite)
