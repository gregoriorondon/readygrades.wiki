# Configuración de Administrador por Defecto (Local)
Se agrego en `factories` un usuario y un núcleo por defecto para poder crear el súper administrador (root), para poder ejecutarlo en local podemos ejecutar el siguiente comando:

```sh
php artisan tinker
```

Luego dentro de este ejecutamos los siguientes comandos:

```sh
App\Models\Cargos::factory()->create()
```


```sh
App\Models\Estudios::factory()->create()
```


```sh
App\Models\Nucleos::factory()->create()
```

```sh
App\Models\User::factory()->create();
```

>[!Warning]
>Debe de ejecutarse en ése orden, de lo contrario habrá errores en la creación del súper administrador.

De esta manera nos creará automáticamente un núcleo y un usuario de administrador con contraseña y usuario para poder entrar, pero este creará un nombre de usuario aleatorio que mas adelante se podrá cambiar en la configuración de la cuenta.

Los datos para iniciar sesión por defecto son:

|Entrada|Datos|
|---|---|
|Usuario:|admin@admin|
|Contraseña:|incorrecta.24|

>[!Warning]
>Recuerda que cuando se ejecute en producción debes cambiar estos valores por otros para evitar fallas de seguridad.


