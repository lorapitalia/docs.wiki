## Descripción de la integración continua con acciones
Es un ejemplo de un flujo de trabajo básico de integración continua creado mediante acciones:
```yaml
name: dotnet Build

on: [push]

jobs:
    build:
        runs-on: ubuntu-latest
        strategy:
            matrix:
                node-version: [10.x]
        steps:

        - uses: actions/checkout@main
        - uses: actions/setup-dotnet@v1
            with:
                dotnet-version: '3.1.x'

        - run: dotnet build awesomeproject
```
* On: especifica lo que ocurrirá cuando se inserte código.
* Jobs: hay un único trabajo denominado build.
* Strategy: se usa para especificar la versión Node.js.
* Steps: realizan una extracción del código del repositorio y configuran dotnet.
* Run: compila el código.

## Uso de variables en flujos de trabajo
Las variables se establecen en los archivos de flujo de trabajo YAML. Se pasan a las acciones que se encuentran en el paso
```yaml
jobs:
    verify-connection:
        steps:
            - name: Verify Connection to SQL Server
            - run: node testconnection.js
        env:
            PROJECT_SERVER: PH202323V
            PROJECT_DATABASE: HAMaster
```
Para obtener más información sobre las variables de entorno, incluida una lista de variables de entorno integradas, consulte [Variables de entorno](https://docs.github.com/actions/learn-github-actions/environment-variables).

## Uso compartido de los artefactos entre trabajos
### Upload-artifact
Esta acción puede cargar uno o varios archivos del flujo de trabajo para que se compartan entre trabajos.
Puede cargar un archivo específico o una carpeta completa
```yaml
- uses: actions/upload-artifact
  with:
    name: harness-build-logs
    path: bin/output/logs/
---
- uses: actions/upload-artifact
  with:
    name: harness-build-logs
    path: bin/output/logs/harness[ab]?/*
```
Puede especificar varias rutas de acceso:
```yaml
- uses: actions/upload-artifact
  with:
    name: harness-build-logs
    path: |
        bin/output/logs/harness.log
        bin/output/logs/harnessbuild.txt
```
### Download-artifact
Hay una acción correspondiente para descargar (o recuperar) artefactos.
```yaml
- uses: actions/download-artifact
  with:
    name: harness-build-log
```

### Retención de artefactos
Se puede establecer un período de retención predeterminado para el repositorio, la organización o la empresa.
Puede establecer un período de retención personalizado al cargar, pero no puede superar los valores predeterminados para el repositorio, la organización o la empresa.
```yaml
- uses: actions/upload-artifact
  with:
    name: harness-build-log
    path: bin/output/logs/harness.log
    retention-days: 12
```

### Eliminación de artefactos
Puede eliminar artefactos directamente en la interfaz de usuario de GitHub.
Para obtener más información, puede consultar: [Eliminación de artefactos de flujo de trabajo](https://docs.github.com/actions/managing-workflow-runs/removing-workflow-artifacts).

sacado de https://learn.microsoft.com/es-es/training/modules/learn-continuous-integration-github-actions/

## Análisis de los distintivos de flujo de trabajo
Los distintivos se pueden usar para mostrar el estado de un flujo de trabajo en un repositorio.
Muestran si un flujo de trabajo se está completando correctamente o está generando un error. Aunque pueden aparecer en varias ubicaciones, normalmente se agregan al archivo README.md del repositorio.
Los distintivos se agregan mediante direcciones URL. Las direcciones URL tienen el formato siguiente:
`https://github.com/<OWNER>/<REPOSITORY>/actions/workflows/<WORKFLOW_FILE>/badge.svg`
Donde:
* AAAAA es el nombre de la cuenta.
* RRRRR es el nombre del repositorio.
* WWWWW es el nombre del flujo de trabajo.

Normalmente indican el estado de la rama predeterminada, pero pueden hacer referencia a rama específicas. Para ello, agregue un parámetro de consulta de dirección URL:
?branch=BBBBB
donde:
BBBBB es el nombre de la rama.
Para obtener más información, consulte: [Adición de un distintivo de estado de flujo de trabajo](https://docs.github.com/actions/monitoring-and-troubleshooting-workflows/adding-a-workflow-status-badge).