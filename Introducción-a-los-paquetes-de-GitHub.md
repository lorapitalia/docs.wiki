## Publicar paquetes

### Publicación de un paquete
Con cualquier cliente de paquete compatible, para publicarlo, debe hacer lo siguiente:
1. Cree o use un token de acceso existente con los ámbitos adecuados para la tarea que desea realizar: [Creación de un token de acceso personal](https://docs.github.com/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token). Al crear un token de acceso personal (PAT), puede asignar el token a diferentes ámbitos en función de sus necesidades. Consulte "[Acerca de los permisos para Paquetes de GitHub](https://docs.github.com/packages/learn-github-packages/about-permissions-for-github-packages#about-scopes-and-permissions-for-package-registries)".
2. Autentíquese en Paquetes de GitHub mediante el token de acceso y las instrucciones para el cliente del paquete.
3. Publique el paquete con las instrucciones para el cliente del paquete.

Elija el paquete y compruebe cómo autenticarse y publicar: [Trabajo con un registro de Paquetes de GitHub](https://docs.github.com/packages/working-with-a-github-packages-registry). Verá los ejemplos siguientes para NuGet y npm.

## registro npm

Puede autenticarse con npm editando el archivo ~/.npmrc por usuario para incluir su PAT o iniciando sesión en npm en la línea de comandos mediante el nombre de usuario y el token de acceso personal.
Edite el archivo ~/.npmrc del proyecto para incluir la siguiente línea:

`//npm.pkg.github.com/:_authToken=TOKEN`

Cree un nuevo archivo ~/.npmrc si no existe uno.

Si prefiere autenticarse iniciando sesión en npm, use el comando de inicio de sesión de npm.

`$ npm login --scope=@OWNER --registry=https://npm.pkg.github.com`

> Nombre de usuario: USERNAME Contraseña: TOKEN Correo electrónico: PUBLIC-EMAIL-ADDRESS

> NOTA Reemplace USERNAME por su nombre de usuario de GitHub, TOKEN por su PAT y PUBLIC-EMAIL-ADDRESS por su dirección de correo electrónico.

Para publicar el paquete de npm, consulte [Trabajo con el registro npm: GitHub Docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry#publishing-a-package-using-a-local-npmrc-file).
Después de publicar un paquete, puede verlo paquete en GitHub. Consulte "[Visualización de paquetes](https://docs.github.com/packages/learn-github-packages/viewing-packages)".
Para obtener una página de paquete de ejemplo, consulte [Codertocat/hello-world-npm (github.com).](https://github.com/Codertocat/hello-world-npm/packages/10696?version=1.0.1)
Para más información, consulte:
* [Trabajo con el registro de contenedor](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
* [Trabajo con un registro de Paquetes de GitHub](https://docs.github.com/packages/working-with-a-github-packages-registry)
* [Acerca de los avisos de seguridad de GitHub](https://docs.github.com/github/managing-security-vulnerabilities/about-github-security-advisories)
* [Trabajo con el registro de NuGet](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry)
* [Trabajo con el registro npm](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-npm-registry)