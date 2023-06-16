### Descripción de la anatomía de una canalización
```yaml
name: 1.0$(Rev:.r)

# simplified trigger (implied branch)
trigger:

- main

# equivalents trigger
# trigger:
#  branches:
#    include:
#    - main

variables:
  name: John

pool:
  vmImage: ubuntu-latest

jobs:

- job: helloworld
  steps:
    - checkout: self
    - script: echo "Hello, $(name)"
```
La mayoría de las canalizaciones tendrán estos componentes:
* **Nombre**: aunque a menudo se omite (si se omite, se genera automáticamente un nombre basado en fechas).
* **Desencadenador**: se proporcionará más información sobre los desencadenadores más adelante, pero sin un desencadenador explícito. Hay un "desencadenador implícito en cada confirmación en cualquier ruta de acceso de cualquier rama de este repositorio".
* **Variables**: variables "insertadas" (se proporcionará más información sobre otros tipos de variables más adelante).
* **Trabajo**: cada canalización debe tener al menos un trabajo.
* **Grupo**: configure en qué grupo (cola) debe ejecutarse el trabajo.
* **Checkout**: "checkout: self" indica al trabajo qué repositorio (o repositorios si hay varias extracciones) hay que extraer para este trabajo.
* **Pasos**: las tareas reales que deben ejecutarse. En este caso, una tarea de "script" (el script es un alias) que puede ejecutar scripts en línea.

### Desencadenadores
```yaml
trigger:
  branches:
    include:
    - main
    exclude:
    - rev
  paths:
    include:

    - webapp/**
```

Puede encontrar toda la documentación sobre los desencadenadores [aquí](https://learn.microsoft.com/es-es/azure/devops/pipelines/build/triggers).

### Trabajos (jobs)

* **displayName**: un nombre descriptivo.
* **dependsOn**: una manera de especificar las dependencias y el orden de varios trabajos.
* **condition**: una expresión binaria; si se evalúa como true, se ejecuta el trabajo; si es false, se omite el trabajo.
* **strategy**: se usa para controlar cómo se paralelizan los trabajos.
* **continueOnError**: para especificar si el resto de la canalización debe continuar o no si se produce un error en este trabajo.
* **pool**: el nombre del grupo (cola) en el que se va a ejecutar este trabajo.
* **workspace**: administración del área de trabajo de origen.
* **contenedor**: para especificar una imagen de contenedor en la que se ejecutará el trabajo más adelante.
* **variables**: variables enfocadas para este trabajo.
* **steps**: el conjunto de pasos que se ejecutarán.
* **timeoutInMinutes** y cancelTimeoutInMinutes: para controlar los tiempos de espera.
* **services**: servicios sidecar que puede poner en marcha.

### Dependencias
```yaml
jobs:

- job: A
  steps:
  # steps omitted for brevity


- job: B
  steps:
  # steps omitted for brevity
```
Dado que no se especificó dependsOn, los trabajos se ejecutarán secuencialmente: primero A y después B.
Para que ambos trabajos se ejecuten en paralelo, agregamos dependsOn: [] al trabajo B:

```yaml
jobs:

- job: A
  steps:
  # steps omitted for brevity


- job: B
  dependsOn: [] # this removes the implicit dependency on previous stage and causes this to run in parallel.
  steps:
  # steps omitted for brevity
```