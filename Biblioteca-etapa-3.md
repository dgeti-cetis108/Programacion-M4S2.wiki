## Proyecto de Biblioteca

### Tercera etapa (Sesiones)

- Se definirá el código del inicio del sitio en el archivo `index.php`, dentro del cual se encuentra el enlace para iniciar ó cerrar sesión segun sea el caso del estatus de login.
- Para el aspecto del formulario se definirá el código css dentro del archivo `styles.css`
- Se creará el archivo `login.php` para inicio de sesión.
  - Se agregará el código PHP para validar la sesión.
  - Se agregará el código HTML para la estructura del formulario que aplique con la hoja de estilos preparada con anterioridad.
- Se creará el archivo `logout.php` para cerrar sesión, este archivo solo contiene código PHP que cierra sesión y redirije al `index.php`.

#### 1. Inicio del sitio

Edita el archivo `index.php` elimina su contenido y coloca el código siguiente:

```php
<?php
// iniciar o continuar una sesión
session_start();

// Para validar si hay una sesión activa de forma sencilla
// se revisa si existe una variable de sesión llamada username
if (isset($_SESSION['username'])) {
    // en caso de haber una sesión activa muestra el enlace a logout.php
    echo '<a href="logout.php">Cerrar sesión de '.$_SESSION['username'].'</a>';
} else {
    // en caso de no haber una sesión activa muestra el enlace a login.php
    echo '<a href="login.php">Iniciar sesión</a>';
}
```

> Las sesiones serán controladas por una variable de sesión llamada `$_SESSION['username']`, cuando esta variable exista significa que habrá una sesión activa y por lo tanto no deberá llamar de nuevo a la pagina de inicio de sesión, sino de lo contrario dará la opción para cerrar la sesión.

#### 2. Estilos para el formulario de inicio de sesión

Edita el archivo `css/styles.css` y coloca el siguiente código:

```css
body {
    font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif;
}

p {
    padding: 0;
    border: 0;
    margin: 0
}

#frmLogin {
    width: 300px;
    margin: auto;
    border: 1px solid;
    border-radius: 5px;
    padding: 20px;
}

.form-title {
    text-align: center;
}

.form-control {
    padding: 10px;
}

.form-control label {
    display: block;
    font-weight: bold;
}

.form-control input {
    width: 100%;
    box-sizing: border-box;
    font-size: 1em;
    padding: 5px;
}

.form-error {
    width: 258px;
    margin: auto;
    background-color: rgba(255, 0, 0, 0.25);
    border: 1px solid red;
    border-radius: 5px;
    padding: 10px;
    font-style: italic;
    font-size: 0.8em;
}
```

#### 3. Formulario de inicio de sesión

En la carpeta raíz crea un archivo con el nombre `login.php` editalo y agrega al inicio del archivo el siguiente código PHP:

```php
<?php
require_once 'classes/user.php';

// iniciar o continuar una sesión
session_start();

// validar si hay una sesión activa y
// en su caso redireccionar a index.php
if (isset($_SESSION['username'])) {
    header('Location:index.php');
} else {
    // sino entonces preguntar si se han recibido
    // valores desde un formulario por el metodo post,
    // la variable de formulario frmID existe si el
    // formulario frmLogin ha sido enviado por medio
    // del botón tipo submit
    if (isset($_POST['frmID'])) {
        // validar que el username y password hayan sido enviados con valores
        if ($_POST['txtUsername'] != '' && $_POST['txtPassword'] != '') {
            // obtener los datos del formulario
            $username = $_POST['txtUsername'];
            $password = $_POST['txtPassword'];

            // validar los datos de inicio de sesión
            $user = User::Login($username, $password);

            // si $user es diferente de null quiere decir que el inicio de
            // sesión es válido, ya revisado desde la base de datos
            if ($user != null) {
                // se registra una variable de sesión con el nombre de usuario
                $_SESSION['username'] = $username;

                // redireccionar a index.php
                header('Location:index.php');
            } else {
                // si $user es null entonces el usuario y contraseña buscados
                // no existen en la base de datos
                $error = 'Nombre de usuario y/o contraseña incorrectos.';
            }
        } else {
            // si falta el username o el password muestra el error
            $error = 'El nombre de usuario y contraseña son obligatorios.';
        }
    }
}
?>
```

 En el mismo archivo `login.php` agrega el siguiente código debajo del código PHP:

```php+HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Biblioteca: Inicio de sesión</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <form action="login.php" id="frmLogin" method="post">
        <input type="hidden" name="frmID" value="frmLogin">
        <h3 class="form-title">Inicio de sesión</h3>
        <div class="form-control">
            <label for="txtUsername">Nombre de usuario</label>
            <input type="text" name="txtUsername" id="txtUsername" value="<?= isset($username) ? $username : '';  ?>">
        </div>
        <div class="form-control">
            <label for="txtPassword">Contraseña</label>
            <input type="password" name="txtPassword" id="txtPassword">
        </div>
        <!-- Si hay algun error por no haber capturado usuario o contraseña aqui se mostrará -->
        <?php if (isset($error)) { ?>
            <div class="form-error">
                <p><?= $error; ?></p>
            </div>
        <?php } ?>
        <div class="form-control">
            <input type="submit" value="Iniciar sesión">
        </div>
    </form>
</body>
</html>
```

#### 4. Cerrando sesión

En la carpeta raíz crea un archivo llamado `logout.php` y agrega el siguiente código:

```php
<?php
// iniciar o continuar una sesión
session_start();

// cerrar sesión
session_destroy();

// redirigir a index.php
header('Location:index.php');
```

#### 5. Estructura de directorios y archivos

La estructura del sitio queda de la siguiente manera:

```
library
├── classes/
│   ├── conexion.php
│   └── user.php
├── css/
│   └── styles.css
├── images/
├── js/
│   └── app.js
├── index.php
├── login.php
└── logout.php
```

#### 6. Probando el inicio de sesión

En el navegador web de tu preferencia ingresa a la siguiente url [http://localhost/library](http://localhost/library) el resultado esperado es el siguiente:

![inicio del sitio](./imgs/biblioteca-etapa-tres-index.png)

Da clic en Iniciar sesión, el resultado esperado es el siguiente:

![formulario de login](./imgs/biblioteca-etapa-tres-login.png)

Ingrese los datos correctos para el inicio de sesión: usuario: `admin` y contraseña: `123` el resultado esperado es el siguiente:

![cerrar sesión](./imgs/biblioteca-etapa-tres-logout.png)

Da clic en cerrar sesión de admin y el resultado de nuevo será que muestre el index con el enlace a iniciar sesión.

**Ejercicio:** prueba el inicio de sesión con datos que sabes de antemano que no son válidos para iniciar de sesión, para revisar que marque los errores de inicio de sesión correctamente.



#### Referencias

[PHP: Manejo de sesiones](http://php.net/manual/es/book.session.php)

[PHP: Superglobals](http://php.net/manual/es/language.variables.superglobals.php)

[HTML: Formularios](https://www.w3schools.com/html/html_forms.asp)

[CSS: Referencia](https://www.w3schools.com/cssref/default.asp)

