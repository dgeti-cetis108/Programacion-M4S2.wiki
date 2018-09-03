## Práctica inicial de PHP

Utilizando el editor de código <u>[Visual Studio Code](https://code.visualstudio.com/)</u> o el que sea de tu agrado, crearemos una página *php* dentro de la carpeta de publicación de Apache HTTP web server.

La carpeta de publicación de apache es `c:\xampp\htdocs` dentro de ésta deberás crear una carpeta llamada `hello-php`.

Con visual studio code abre la carpeta `hello-php` recién creada. Crea un archivo llamado `index.php` y coloca el siguiente código dentro.

```php
<?php
    $saludo = 'Hola desde PHP';
	echo "<h1>$saludo</h1>";
?>
```

En el código anterior definimos una variable de nombre `$saludo` y le asignamos un valor de cadena de caracteres.

> En PHP las variables se representan con un signo de dólar seguido por el nombre de la variable. El nombre de la variable es sensible a minúsculas y mayúsculas. Un nombre de variable válido tiene que empezar con una letra o un carácter de subrayado (underscore), seguido de cualquier número de letras, números y caracteres de subrayado. [^1]

Posteriormente utilizando la función `echo` se da salida por pantalla del valor de la variable `$saludo`

> `echo` - Muestra una o más cadenas [^2]



### Probando el resultado

En el navegador de tu agrado visita [http://localhost/hello-php](http://localhost/hello-php)

![xampp-win-13](./imgs/xampp-win-13.png)



[^1]: Php.net. (2018). *PHP: Conceptos básicos - Manual*. [online] Available at: http://php.net/manual/es/language.variables.basics.php [Accessed 30 Aug. 2018].
[^2]: Php.net. (2018). *PHP: echo - Manual*. [online] Available at: http://php.net/manual/es/function.echo.php [Accessed 30 Aug. 2018].

