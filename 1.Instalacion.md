# Instalación del Proyecto de Forma Local

Para la instalación de este proyecto, necesitaras tener instalado [php](https://www.php.net/), [mysql](https://www.mysql.com/), [node.js](https://nodejs.org/es) y [composer](https://getcomposer.org/). Ademas de tener [git](https://git-scm.com/downloads) o [GitHub Desktop](https://github.com/apps/desktop) y algún editor de código o IDE para el desarrollo de ReadyGrades como [Visual Studio Code](https://code.visualstudio.com/), [Sublime Text](https://www.sublimetext.com/), etc.

Ya teniendo esto podrás seguir con los siguientes pasos:

## Clonar el Repositorio

Para poder tener este proyecto de forma local para poder desarrollar y/o explorar el proyecto debes de abrir git o GitHub Desktop y copiar el siguiente link:

```txt
https://github.com/gregoriorondon/readygrades.git
```

>[!TIP]
>También puedes seleccionar el del repositorio dirigiéndote al botón _`Code`_ donde te dará diferentes métodos para clonar el repositorio:
>
>![imagen](https://github.com/user-attachments/assets/f75546c9-8309-47ed-8cdc-0496f291f0ab)

En el caso de usar **`git`** usamos el comando `git clone` junto con la URL del proyecto como en el siguiente ejemplo:

```sh
git clone https://github.com/gregoriorondon/readygrades.git
```

Luego que termine de clonar veremos un nuevo directorio en donde clonamos el proyecto, lo abrimos y veremos el proyecto creado.

## Instalar Dependencias

Ya dentro del proyecto ejecutamos nuestra terminal que indique que esté dentro del directorio y ejecutamos los siguiente comandos:

```sh
composer install
```

```sh
npm install
```

De esa manera instalaremos las dependencias del proyecto.

Si no hubo problemas en lo anterior abre el editor de código y selecciona el archivo `.env` donde colocaremos el usuario y contraseña de nuestro servidor MySQL. En mi caso lo tengo así, pero colócalo con tu configuración:

```sh
DB_CONNECTION=mysql
DB_HOST=127.0.0.1 # Coloca el host/dirección de tu servidor
DB_PORT=3307 # Coloca el puerto de tu base de datos
DB_DATABASE=readygrades # Coloca el nombre de tu preferencia de la base de datos del proyecto
DB_USERNAME=root # Coloca el nombre de usuario de tu configuración
# DB_PASSWORD= # Coloca la contraseña de tu usuario de la base de datos, en mi caso no tiene porque es el MySQL de XAMPP
```

Cuando termines de colocar tu configuración, guarda los cambios.

## Ejecutar el Proyecto

Ya MySQL corriendo y las dependencias ejecutadas podemos ejecutar el proyecto con los siguientes comandos en la terminal dentro del directorio del proyecto:

```sh
npm run dev
```

Y en otra terminal:

```sh
php artisan serve
```

Si no hubo ningún problema nos tendría que aparecer el servidor donde se está ejecutando, en su mayoría es en: `127.0.0.1:8000`.