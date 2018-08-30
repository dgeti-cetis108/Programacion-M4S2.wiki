## Proyecto de control de usuarios de biblioteca

### Segunda etapa del proyecto

#### 1. Clase `User`

En la carpeta `library/classes` crea un archivo con el nombre `user.php` en el cual se definirá la clase `User`

```
library/
  css/
    styles.css
  js/
    app.js
  images/
    *.jpg, *.png
  classes/
    conexion.php
    user.php
  index.php
```

#### 2. Definición de la clase `User` y el método para iniciar sesión `Login()`

Edita el archivo `library/classes/user.php` y agrega el siguiente código:

```php
<?php
class User {
    // Se define una propiedad por cada campo de la tabla users
    // de preferencia con el mismo nombre de los campos de la tabla
    $id = '';
    $name = '';
    $passwd = '';
    $firstname = '';
    $lastname = '';
    $email = '';
    $remember_token = '';
    
    // Definir el metodo Login
    static function Login($username, $userpasswd) {
        try {
            // crear conexion con la base de datos
            $conn = new Conexion();
            
            // definir la consulta para login
            $sql = sprintf("select id,firstname,lastname,email from users where name='?' and passwd=sha('?')", $username, $userpasswd);
            
            // ejecutar la consulta
            $rst = $conn->query($sql);
            
            // evaluar si regresa registros
            if ($rst->num_rows == 1) {
                // en caso de regresar registros lo mas que puede regresar es 1
                // por lo tanto se crea directamente un objeto de tipo User para
                // almacenar los datos encontrados
                $user = new User();
                
                // se extrae el registro encontrado y se deja en $row
                $row = $rst->fetch_assoc();
                
                // se asignan los valores encontrados a $user
                $user->id = $row['id'];
                $user->name = $username;
                $user->passwd = $userpasswd;
                $user->firstname = $row['firstname'];
                $user->lastname = $row['lastname'];
                $user->email = $row['email'];
                
                // retornar el objeto $user con sus valores
                return $user;
            } else {
                // si llega a este punto significa que no encontro registro alguno
                // con los datos proporcionados, en otras palabras, el usuario
                // o la contraseña son erroneos y debe regresar null
                return null;
            }
        } catch (Exception $ex) {
            echo "Exception: $ex";
        }
    }
}
```

#### 4. Probando el método `User::Login($username, $userpasswd)`

Edita el archivo `library/index.php` y agrega el siguiente código:

```php
<?php
// Incluir los archivos conexion.php y user.php
require 'classes/conexion.php';
require 'classes/user.php';

// llamar al método estatico Login de la clase User
// pasando valores de usuario y contraseña
$user = User::Login('admin','123');

// evaluar el resultado
if (isset($user)) {
    echo "Acceso correcto: Bienvenido $user->firstname $user->lastname.";
} else {
    echo 'Usuario y/o contraseña incorrecto.';
}
```

