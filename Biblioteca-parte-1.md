## Proyecto de control de usuarios de biblioteca

### Primera etapa del proyecto

#### 1. Base de datos MySQL

Ejecuta el siguiente código desde Workbench con una conexión al MySQL instalado previamente.

```mysql
-- Crear la base de datos
CREATE DATABASE `library`;

-- Crear la tabla de usuarios
CREATE TABLE `library`.`users` (
   `id` INT AUTO_INCREMENT PRIMARY KEY,
   `name` VARCHAR(20) NOT NULL UNIQUE,
   `passwd` VARCHAR(200) NOT NULL,
   `firstname` VARCHAR(50) NOT NULL,
   `lastname` VARCHAR(50) NOT NULL,
   `email` VARCHAR(200) NOT NULL UNIQUE,
   `remember_token` VARCHAR(200) DEFAULT NULL
) ENGINE=InnoDB, CHARSET=utf8, COLLATE=utf8_general_ci;

-- Insertar el primer registro de la tabla usuarios
INSERT INTO `library`.`users` (`name`,`passwd`,`firstname`,`lastname`,`email`)
VALUES ('admin',sha('123'),'Administrador','General','admin@general.com');
```

#### 2. Estructura de directorios y archivos

En la carpeta de publicación de apache crea los siguientes directorios y archivos.

> **Carpeta de publicación de apache**
> Windows: `C:\xampp\htdocs`
> macOS: `/Applications/XAMPP/htdocs`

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
  index.php
```

3. #### Clase `Conexion`

Edita el archivo `library/classes/conexion.php` y agrega el siguiente código:

```php
<?php
// La clase mysqli: Representa una conexión entre PHP y una base de datos MySQL
class Conexion extends \mysqli {
    public $host = '127.0.0.1';
    public $username = 'root';
    public $password = '';
    public $dbname = 'library';
    public $port = 3306;
    
    public function __construct() {
        // El constructor de la clase padre realiza la conexión a MySQL
        parent::__construct($this->host, $this->username, $this->password,
							$this->dbname, $this->port);
    }
}
```

4. #### Probando la clase `Conexion`

Edita el archivo `library/index.php` y agrega el siguiente código:

```php
<?php
// Incluir el archivo conexion.php
require 'classes/conexion.php';

try {
    // Crear una Conexion
    $conn = new Conexion();
    
    // Definir la consulta (query) SQL
    $sql = 'select * from users where id = 1';
    
    // Ejecutar la consulta
    $rst = $conn->query($sql);
    
    // Evaluar el resultado, num_rows = número de registros encontrados
    if ($rst->num_rows == 1) {
        echo '<h3 style="color:blue">Conexión satisfactoria: Usuario encontrado</h3>';
    } else {
        echo '<h3 style="color:red">Conexión satisfactoria: Usuario no encontrado</h3>';
    }
} catch(Exception $ex) {
    // Si algo falla y se lanza una excepción aqui es capturada y mostrada
    echo "Excepción: $ex";
}
```

