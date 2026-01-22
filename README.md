# Cinepoint - Sistema Web de Venta de Entradas de Cine

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## Descripción

Sistema web completo de gestión y venta de entradas de cine desarrollado con PHP, HTML, CSS y JavaScript. Incluye catálogo de películas con filtros avanzados, carrito de compras con control de stock en tiempo real, generación de comprobantes PDF y panel administrativo para la gestión completa del sistema.

## Tecnologías Utilizadas

- **Backend**: PHP 8.2+
- **Base de Datos**: MySQL/MariaDB
- **Frontend**: HTML5, CSS3, JavaScript
- **Servidor Web**: Apache (XAMPP)
- **Generación de PDF**: Librería PHP
- **Iconos**: Boxicons 2.1.4

## Características Principales

### Para Usuarios
- Catálogo de películas con información detallada
- Filtros por género, precio y disponibilidad
- Carrito de compras con gestión de stock en tiempo real
- Generación de comprobantes PDF descargables
- Gestión de perfil personal
- Visualización de trailers de YouTube
- Listado de cines con ubicaciones y horarios
- Carrusel dinámico con películas destacadas

### Para Administradores
- Dashboard con estadísticas del sistema
- CRUD completo de películas y cines
- Control de stock e inventario
- Subida de imágenes y contenido multimedia
- Integración con APIs externas (YouTube, TMDB)

## Estructura de la Base de Datos

### MySQL: `cine_web`
- **peliculas**: Catálogo de películas en cartelera con información detallada
- **cines**: Información de salas de cine y ubicaciones
- **usuarios**: Datos de clientes registrados
- **admins**: Credenciales de administradores del sistema

## Roles de Usuario

- **Usuario**: Navegar catálogo de películas, agregar al carrito, realizar compras, generar comprobantes PDF
- **Administrador**: Acceso completo al panel administrativo, gestión CRUD de películas y cines, control de stock

## Instalación

### Requisitos Previos

- XAMPP 8.0+ (o similar con Apache y MySQL)
- PHP 8.2+
- MySQL/MariaDB 10.4+
- Navegador web moderno

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/javichorbb/cinepoint-ticket-sales.git
   ```

2. **Mover el proyecto a la carpeta de XAMPP**
   ```bash
   # Copiar la carpeta del proyecto a:
   # Windows: C:\xampp\htdocs\
   # Linux/Mac: /opt/lampp/htdocs/
   ```

3. **Crear la base de datos**
   - Abrir phpMyAdmin (http://localhost/phpmyadmin)
   - Crear una nueva base de datos llamada `cine_web`
   - Importar el archivo `cine_web.sql` incluido en el proyecto

4. **Configurar la conexión a la base de datos**
   
   Editar el archivo `config/conexion.php` con tus credenciales:
   ```php
   <?php
   $host = 'localhost';
   $dbname = 'cine_web';
   $username = 'root';  // Tu usuario de MySQL
   $password = '';      // Tu contraseña de MySQL
   ```

5. **Iniciar los servicios**
   - Abrir XAMPP Control Panel
   - Iniciar Apache
   - Iniciar MySQL

6. **Acceder al sistema**
   - **Sitio público**: http://localhost/cinepoint-ticket-sales/
   - **Panel admin**: http://localhost/cinepoint-ticket-sales/admin/

## Despliegue en Hosting

Si deseas usar este proyecto en un hosting web en lugar de localhost:

1. **Subir archivos**: Sube todos los archivos del proyecto a tu hosting (generalmente a `public_html`)
2. **Crear base de datos**: Crea una base de datos MySQL en tu panel de hosting (cPanel, Plesk, etc.)
3. **Importar datos**: Importa el archivo `cine_web.sql` a través de phpMyAdmin de tu hosting
4. **Configurar conexión**: Edita `config/conexion.php` con las credenciales de tu hosting:
   ```php
   $host = 'tudominio.com';
   $dbname = 'cine_web';
   $username = 'tu_usuario_de_MySQL';
   $password = 'tu_contraseña_de_MySQL';
   ```
5. **Acceder**: Visita tu dominio (ejemplo: `https://tudominio.com`)

> **Nota**: Asegúrate de que tu hosting tenga PHP 8.2+ y MySQL/MariaDB 10.4+ instalados.

## Credenciales de Prueba

**Usuario**
- Email: `user@email.com`
- Contraseña: `12345`

**Administrador**
- Email: `admin@email.com`
- Contraseña: `12345`

## Estructura del Proyecto

```
cine_web/
├── admin/                 # Panel administrativo
│   ├── peliculas/         # Gestión de películas
│   ├── cines/             # Gestión de cines
│   ├── css/               # Estilos del admin
│   ├── js/                # Scripts del admin
│   ├── dashboard.php      # Dashboard principal
│   ├── login.php          # Login administrativo
│   └── profile.php        # Perfil del administrador
├── config/                # Configuración
│   └── conexion.php       # Conexión a la base de datos
├── css/                   # Estilos del sitio público
├── js/                    # Scripts del sitio público
├── img/                   # Imágenes del proyecto
├── index.php              # Página principal
├── peliculas.php          # Catálogo de películas
├── detalles.php           # Detalles de película
├── carrito.php            # Carrito de compras
├── checkout.php           # Proceso de pago
├── cines.php              # Listado de cines
├── login.php              # Login de usuarios
├── profile.php            # Perfil de usuario
├── generar_pdf.php        # Generación de comprobantes
├── agregar_carrito.php    # API para agregar al carrito
├── navbar.php             # Barra de navegación
├── footer.php             # Pie de página
└── cine_web.sql           # Script de la base de datos
```

## Navegación del Sitio

- **/** - Página principal con películas destacadas
- **/peliculas.php** - Catálogo completo con filtros
- **/detalles.php?id=X** - Detalles de película específica
- **/cines.php** - Ubicaciones de cines
- **/carrito.php** - Carrito de compras
- **/checkout.php** - Proceso de pago
- **/login.php** - Inicio de sesión de usuarios
- **/admin/** - Panel administrativo
