### Descripción de los flujos de trabajo
Ejemplo de flujo de trabajo:
```yaml
# .github/workflows/build.yml
name: Node Build.

on: [push]

jobs:
    mainbuild:
 
        runs-on: ${{ matrix.os }}
     
    strategy:
        matrix:
            node-version: [12.x]
            os: [windows-latest]
         
    steps:

    - uses: actions/checkout@v1
    - name: Run node.js on latest Windows.
      uses: actions/setup-node@v1
      with:
        node-version: ${{ matrix.node-version }}

    - name: Install NPM and build.
      run: |
        npm ci
        npm run build
```

Puede encontrar un conjunto de flujos de trabajo de inicio aquí: [Flujos de trabajo de inicio](https://github.com/actions/starter-workflows).

Puede ver la sintaxis permitida para los flujos de trabajo aquí: [Sintaxis de flujo de trabajo para Acciones de GitHub](https://docs.github.com/actions/learn-github-actions/workflow-syntax-for-github-actions).

### Descripción de los elementos de sintaxis de flujo de trabajo estándar
Los flujos de trabajo incluyen varios elementos de sintaxis estándar.
Name: es el nombre del flujo de trabajo. Es opcional, pero muy recomendable. Aparece en varios lugares dentro de la interfaz de usuario de GitHub.
* **On**: es el evento o la lista de eventos que desencadenarán el flujo de trabajo.
* **Jobs**: es la lista de trabajos que se van a ejecutar. Los flujos de trabajo pueden contener uno o varios trabajos.
* **Runs-on**: indica a las acciones qué ejecutor deben usar.
* **Steps**: es la lista de pasos del trabajo. Los pasos de un trabajo se ejecutan en el mismo ejecutor.
* **Uses**: indica a Acciones qué acción predefinida se debe recuperar. Por ejemplo, es posible que tenga una acción que instale node.js.
* **Run**: indica al trabajo que ejecute un comando en el ejecutor. Por ejemplo, puede ejecutar un comando NPM.
Puede ver la sintaxis permitida para los flujos de trabajo aquí: [Sintaxis de flujo de trabajo para Acciones de GitHub](https://docs.github.com/actions/learn-github-actions/workflow-syntax-for-github-actions).

## Exploración de los eventos
### Eventos programados
Con este tipo de desencadenador, es necesario proporcionar una programación Cron.
```yaml
on:
    schedule:

        - cron: '0 8-17 * * 1-5'
```
Las programaciones Cron se basan en cinco valores:
* Minuto (0 - 59)
* Hora (0 - 23)
* Día del mes (1 - 31)
* Mes (1 - 12)
* Día de la semana (0 - 6)
Los alias de los meses son JAN-DEC y los de los días de la semana son SUN-SAT.
Un carácter comodín significa cualquier valor. (* es un valor especial en YAML, por lo que la cadena cron tendrá que entrecomillarse)
Por lo tanto, en el ejemplo anterior, la programación sería de lunes a viernes de 8:00 a 17:00.

### Eventos de código
Los eventos de código desencadenarán la mayoría de las acciones. Se produce cuando se produce un evento de interés en el repositorio.
```yaml
on:
    pull_request
---
on:
    [push, pull_request]
---
on:
    pull_request:
        branches:

            - develop
```

### Eventos de webhook
Los flujos de trabajo se pueden ejecutar al llamar a un webhook de GitHub.
```yaml
on:
    gollum
```

### Eventos externos
Los eventos pueden estar en repository_despatch. Esto permite que los eventos se produzcan desde sistemas externos.
Para obtener más información sobre los eventos, consulte [Eventos que desencadenan flujos de trabajo](https://docs.github.com/actions/learn-github-actions/events-that-trigger-workflows).

## Exploración de trabajos
### Trabajos con dependencias
De forma predeterminada, si un flujo de trabajo contiene varios trabajos, estos se ejecutan en paralelo.
```yaml
jobs:
  startup:
    runs-on: ubuntu-latest
    steps:

      - run: ./setup_server_configuration.sh
  build:
    steps:

      - run: ./build_new_server.sh
```
A veces es posible que necesite que un trabajo espere a que se complete otro trabajo.
Puede conseguirlo definiendo las dependencias entre los trabajos.
```yaml
jobs:
  startup:
    runs-on: ubuntu-latest
    steps:

      - run: ./setup_server_configuration.sh
  build:
    needs: startup
    steps:

      - run: ./build_new_server.sh
```
>  Nota

> Si se produce un error en el trabajo de inicio del ejemplo anterior, el trabajo de compilación no se ejecutará.

### Hello GitHub Actions
GitHub ofrece varias herramientas de aprendizaje para las acciones.
[Acciones de GitHub: hello-world](https://github.com/skills/hello-github-actions)
Verá un ejemplo básico de cómo hacer lo siguiente:
* Organizar e identificar archivos de flujo de trabajo.
* Agregar scripts ejecutables.
* Crear bloques de flujos de trabajo y acciones.
* Desencadenar flujos de trabajo.
* Detectar registros de flujo de trabajo.
