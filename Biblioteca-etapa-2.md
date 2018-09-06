## Proyecto de Biblioteca

### Segunda etapa (Modelo User + Login)

- Se creará la clase `User` la cual tendrá una propiedad por cada campo de la tabla `users`.
- Se definirá el método estático `User::Login()` el cual tiene como funcionalidad validar las credenciales de un usuario que quiera iniciar sesión en la aplicación.

#### 1. Clase `User`

En la carpeta `library/classes` crea un archivo con el nombre `user.php` en el cual se definirá la clase `User`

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
└── index.php
```

#### 2. Definición de la clase `User` y el método para iniciar sesión `Login()`

Edita el archivo `library/classes/user.php` y agrega el siguiente código:

```php
<?php
require_once 'conexion.php';

class User {
    // Se define una propiedad por cada campo de la tabla users
    // de preferencia con el mismo nombre de los campos de la tabla
    public $id = '';
    public $name = '';
    public $passwd = '';
    public $firstname = '';
    public $lastname = '';
    public $email = '';
    public $remember_token = '';
    
    // Definir el metodo Login
    static function Login($username, $userpasswd) {
        try {
            // crear conexion con la base de datos
            $conn = new Conexion();
            
            // definir la consulta para login
            $sql = sprintf("select id,firstname,lastname,email from users where name='%s' and passwd=sha('%s')", $username, $userpasswd);
            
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
                // y/o la contraseña son erróneas y debe regresar null
                return null;
            }
        } catch (Exception $ex) {
            echo "Exception: $ex";
        }
    }
}
```

#### 3. Probando el método `User::Login($username, $userpasswd)`

Edita el archivo `library/index.php`, elimina su contenido y agrega el siguiente código:

```php
<?php
// Incluir los archivos conexion.php y user.php
require 'classes/conexion.php';
require 'classes/user.php';

// llamar al método estático Login de la clase User
// pasando valores de usuario y contraseña
$user = User::Login('admin','123');

// evaluar el resultado
if (isset($user)) {
    echo "Acceso correcto: Bienvenido $user->firstname $user->lastname.";
} else {
    echo 'Usuario y/o contraseña incorrecto.';
}
```

Abre en el navegador web de tu preferencia la siguiente dirección [http://localhost/library](http://localhost/library)

El resultado esperado si todo sale bien es el mostrado en la imagen a continuación:

![resultado login](./imgs/biblioteca-segunda-etapa-login.png)

**Ejercicio:** cambia los valores de usuario y contraseña en el archivo `index.php` que pasan en la función `User::Login('admin','123')` por unos que no existan en los registros de la tabla `users` y vuelve a probar.

El resultado esperado deberá ser:

![resultado login fail](./imgs/biblioteca-segunda-etapa-login-fail.png)

#### Referencias

[PHP: Clases y objetos](http://php.net/manual/es/language.oop5.php)

[PHP: Extensión de MySQL mejorada](http://php.net/manual/es/book.mysqli.php)

[PHP: isset](http://php.net/manual/es/function.isset.php)

