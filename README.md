# 🎬 CinePoint - Sistema de Reserva de Entradas de Cine

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Descripción

**CinePoint** es un sistema web completo de gestión y reserva de entradas de cine desarrollado con PHP, HTML, CSS y JavaScript. El proyecto permite a los usuarios explorar películas en cartelera, comprar boletos, gestionar su carrito de compras y generar comprobantes en PDF. Además, cuenta con un panel administrativo robusto para la gestión de películas, cines y usuarios.

## ✨ Características Principales

### Para Usuarios 👤
- 🎥 **Catálogo de Películas**: Visualización de películas en cartelera con detalles completos
- 🔍 **Filtros Avanzados**: Búsqueda por género, precio y disponibilidad
- 🛒 **Carrito de Compras**: Sistema de compra con gestión de cantidades y stock en tiempo real
- 📄 **Generación de PDF**: Comprobantes de compra descargables
- 👨‍💼 **Perfil de Usuario**: Gestión de datos personales
- 🎞️ **Trailers Integrados**: Visualización de trailers de YouTube
- 🏢 **Ubicación de Cines**: Listado de cines disponibles con información detallada
- 🎨 **Carrusel Dinámico**: Banner rotativo con películas destacadas

### Para Administradores 🔐
- 📊 **Dashboard Administrativo**: Panel de control con estadísticas
- ➕ **Gestión de Películas**: Crear, editar y eliminar películas
- 🏪 **Gestión de Cines**: Administración de salas y ubicaciones
- 📈 **Control de Stock**: Monitoreo de disponibilidad de entradas
- 👥 **Gestión de Usuarios**: Administración de cuentas de usuarios
- 🔒 **Sistema de Autenticación**: Login seguro para administradores

## 🛠️ Tecnologías Utilizadas

- **Backend**: PHP 8.2+
- **Base de Datos**: MySQL/MariaDB
- **Frontend**: HTML5, CSS3, JavaScript vanilla
- **Servidor Web**: Apache (XAMPP)
- **Generación de PDF**: Librería PHP para PDFs
- **Iconos**: Boxicons 2.1.4

## 📁 Estructura del Proyecto

```
cine_web/
├── admin/                  # Panel administrativo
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
└── cine_web.sql          # Script de la base de datos
```

## 🚀 Instalación

### Requisitos Previos

- XAMPP 8.0+ (o similar con Apache y MySQL)
- PHP 8.2+
- MySQL/MariaDB 10.4+
- Navegador web moderno

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/cinepoint.git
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
   - **Sitio público**: http://localhost/cine_web/
   - **Panel admin**: http://localhost/cine_web/admin/

## 👨‍💻 Credenciales de Prueba

### Usuario Regular
- **Email**: user@email.com
- **Contraseña**: 12345

### Administrador
- **Email**: admin@email.com
- **Contraseña**: 12345

> ⚠️ **IMPORTANTE**: Cambiar estas credenciales en producción por seguridad.

## 🗄️ Estructura de la Base de Datos

El sistema utiliza 4 tablas principales:

### `peliculas`
Almacena información de las películas en cartelera
- id, titulo, descripcion, imagen, genero, duracion
- precio, stock, trailer, carrusel, creado

### `cines`
Información de las salas de cine
- id, nombre, direccion, imagen, ciudad
- telefono, horario_atencion, creado

### `usuarios`
Datos de los usuarios del sistema
- id, nombre, apellidos, email, password

### `admins`
Credenciales de administradores
- id, name, email, password, creado

## 📸 Capturas de Pantalla

### Página Principal
Carrusel dinámico con películas destacadas y últimos estrenos

### Catálogo de Películas
Sistema de filtros por género y precio con información detallada

### Panel Administrativo
Dashboard con gestión completa de películas, cines y usuarios

## 🎯 Funcionalidades Destacadas

### Sistema de Carrito
- Agregar/eliminar películas
- Control de stock en tiempo real
- Validación de disponibilidad
- Cálculo automático de totales

### Generación de PDF
- Comprobantes de compra profesionales
- Información detallada de la transacción
- Descarga automática

### Panel Administrativo
- CRUD completo de películas
- Gestión de cines y ubicaciones
- Subida de imágenes
- Integración con trailers de YouTube

### Experiencia de Usuario
- Diseño responsivo
- Modales de confirmación
- Navegación intuitiva
- Carrusel automático de imágenes

## 🔒 Seguridad

- Validación de sesiones
- Protección contra inyección SQL con PDO
- Escapado de HTML con `htmlspecialchars()`
- Control de acceso al panel administrativo
- Validación de formularios

## 🌐 Navegación del Sitio

- **/** - Página principal con películas destacadas
- **/peliculas.php** - Catálogo completo con filtros
- **/detalles.php?id=X** - Detalles de película específica
- **/cines.php** - Ubicaciones de cines
- **/carrito.php** - Carrito de compras
- **/checkout.php** - Proceso de pago
- **/login.php** - Inicio de sesión de usuarios
- **/admin/** - Panel administrativo

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork del proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit de tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## 📝 Notas de Desarrollo

- El sistema utiliza sesiones PHP para gestionar el carrito y autenticación
- Las imágenes de películas se almacenan como URLs externas
- El carrusel se actualiza automáticamente con las películas que tienen imagen de portada
- El stock se actualiza en tiempo real con cada compra

## 🐛 Problemas Conocidos

Si encuentras algún problema, por favor abre un issue en GitHub con:
- Descripción detallada del problema
- Pasos para reproducir
- Capturas de pantalla (si aplica)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**Javier**

## 🙏 Agradecimientos

- Boxicons por los iconos
- The Movie Database (TMDB) por las imágenes de películas
- Comunidad de PHP por el soporte

---

⭐ Si este proyecto te ha sido útil, considera darle una estrella en GitHub

📧 Para consultas o sugerencias, abre un issue en el repositorio
