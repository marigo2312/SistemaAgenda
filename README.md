# Sistema Agenda

Aplicación web para **gestionar contactos** con inicio de sesión y dos roles de usuario. Cada persona administra sus propios contactos, y el administrador puede ver y gestionar los de todos. Proyecto académico desarrollado con PHP, MySQL, HTML, CSS y JavaScript, pensado para correr localmente con **XAMPP**.

## 📸 Capturas de pantalla

| Inicio de sesión | Bienvenida (Administrador) |
|:---:|:---:|
| ![Inicio de sesión](PantallasDeEjecucion/Captura%20de%20pantalla%202025-05-16%20211259.png) | ![Bienvenida](PantallasDeEjecucion/Captura%20de%20pantalla%202025-05-16%20211320.png) |

| Mis contactos | ABC Contactos (todos los usuarios) |
|:---:|:---:|
| ![Mis contactos](PantallasDeEjecucion/Captura%20de%20pantalla%202025-05-16%20211334.png) | ![ABC Contactos](PantallasDeEjecucion/Captura%20de%20pantalla%202025-05-16%20211348.png) |

## Funcionalidades

- **Inicio y cierre de sesión** con manejo de sesiones de PHP.
- **Dos roles** con menús distintos:
  - **Administrador**: ve sus contactos en *Mis Contactos* y todos los contactos del sistema en *ABC Contactos*.
  - **Visualizador**: solo ve y gestiona sus propios contactos.
- **ABC de contactos** (Altas, Bajas y Cambios): agregar, modificar y eliminar.
- **Ventanas emergentes en JavaScript** para confirmar el borrado y avisar cuando una acción se realizó con éxito.
- **Página de error** con mensajes claros (sesión no iniciada, datos incorrectos, falla de base de datos).
- **Plantillas reutilizables** (`cabecera.html`, `menu.php`, `aside.html`, `pie.html`) para mantener el mismo diseño en todas las pantallas.

## Tecnologías

| Capa | Tecnología |
|------|-----------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP con PDO y programación orientada a objetos |
| Base de datos | MySQL / MariaDB |
| Entorno | XAMPP |

## Instalación y ejecución

1. Instala [XAMPP](https://www.apachefriends.org/) y, en su panel de control, enciende **Apache** y **MySQL**.
2. Descarga este repositorio (**Code → Download ZIP**), descomprímelo y copia la carpeta dentro de `C:\xampp\htdocs\` con el nombre **`SistemaAgenda`** (GitHub la nombra `SistemaAgenda-main`, así que renómbrala).
3. Abre `http://localhost/phpmyadmin` y crea una base de datos llamada **`agendac`**.
4. Entra a esa base, ve a la pestaña **Importar**, selecciona el archivo `agendac.sql` y haz clic en **Importar**. Verifica que aparezcan las tablas `usuarios` y `contactos`.
5. Abre en tu navegador `http://localhost/SistemaAgenda/`.

> La conexión a la base de datos usa los valores por defecto de XAMPP (`localhost`, usuario `root`, sin contraseña). Si los cambiaste, edita `modelo/AccesoDatos.php`.

## Usuarios de prueba

| Usuario | Contraseña | Rol |
|---------|-----------|-----|
| `maria` | `2312` | Administrador |
| `Diana` | `123` | Visualizador |
| `invitado` | `invitado123` | Visualizador |

# Estructura del proyecto

```
SistemaAgenda/
├── modelo/
│   ├── AccesoDatos.php      # Conexión y ejecución de consultas (PDO)
│   ├── Usuario.php          # Clase Usuario: validación de login
│   └── Contacto.php         # Clase Contacto: buscar, guardar y eliminar
├── css/estilo.css           # Estilos
├── js/                      # Ventanas emergentes (confirmar, éxito, error)
├── img/logo1.png
├── PantallasDeEjecucion/    # Capturas de pantalla
├── index.php                # Formulario de inicio de sesión
├── login.php                # Valida las credenciales y crea la sesión
├── inicio.php               # Pantalla de bienvenida con el rol del usuario
├── tabcontactos.php         # Mis contactos
├── tabusuario.php           # ABC Contactos (todos, para el administrador)
├── abcContacto.php          # Formulario de alta, modificación y baja
├── logout.php / error.php
├── cabecera.html / menu.php / aside.html / pie.html   # Plantillas
└── agendac.sql              # Estructura y datos de ejemplo
```

## Modelo de datos

```
usuarios (id, usuario, contrasena, rol)        rol: 1 = Administrador, 2 = Visualizador
contactos (id, nombre, direccion, telefono, email, idUsuarioP)
              └── idUsuarioP = id del usuario dueño del contacto
```

# Mejoras pendientes

Este proyecto es de nivel académico. Para llevarlo a un entorno real, el siguiente paso sería:

- Usar **consultas preparadas** en lugar de concatenar texto en las consultas SQL (previene inyección SQL).
- Guardar las contraseñas **cifradas** con `password_hash()` y verificarlas con `password_verify()`.
- Escapar con `htmlspecialchars()` los datos que se muestran en las tablas (previene XSS).
- Validar en el servidor que cada usuario solo pueda modificar o borrar **sus propios** contactos.
- Mover los datos de conexión a un archivo de configuración fuera del repositorio.

## Autora

**María de Jesús Rivera Gómez**
Ingeniería en Sistemas Computacionales · Instituto Tecnológico de Orizaba
GitHub: [@marigo2312](https://github.com/marigo2312)
