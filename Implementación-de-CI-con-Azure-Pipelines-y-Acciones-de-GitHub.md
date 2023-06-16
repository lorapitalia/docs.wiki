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
Si queremos realizar la distribución ramificada de entrada y salida, también podemos hacer lo siguiente:
```yaml
jobs:

- job: A
  steps:

  - script: echo' job A.'


- job: B
  dependsOn: A
  steps:

  - script: echo' job B.'


- job: C
  dependsOn: A
  steps:

  - script: echo' job C.'


- job: D
  dependsOn:

  - B
  - C
  steps:

  - script: echo' job D.'


- job: E
  dependsOn:

  - B
  - D
  steps:

  - script: echo' job E.'
```
![](https://learn.microsoft.com/es-es/training/wwl-azure/integrate-azure-pipelines/media/jobs-dependency-chart-7231b7f2.png)
### Recursos
¿Qué ocurre si el trabajo requiere código fuente en otro repositorio? Tendrá que usar recursos. Los recursos le permiten hacer referencia a:
otros repositorios
* pipelines
* compilaciones (compilaciones clásicas)
* contenedores (para trabajos de contenedor)
* packages
Para hacer referencia al código de otro repositorio, especifique ese repositorio en la sección de recursos y, a continuación, haga referencia a él a través de su alias en el paso de extracción:

```yaml
resources:
  repositories:

  - repository: appcode
    type: git
    name: otherRepo

steps:

- checkout: appcode
```

### Variables
Sería difícil lograr cualquier sofisticación en las canalizaciones sin variables. Aunque esta clasificación es parcialmente mía, existen varios tipos de variables y las canalizaciones no distinguen entre estos tipos. Pero me ha resultado útil clasificar las variables de canalización para ayudar a los equipos a reconocer matices al abordarlas.
Cada variable es una clave: par de valor. La clave es el nombre de la variable y tiene un valor.
Para desreferenciar una variable, ajuste la clave en $(). Veamos este ejemplo:

```yaml
variables:
  name: John
steps:

- script: echo "Hello, $(name)!"
```

### [pipeline y estrategias](https://learn.microsoft.com/es-es/training/modules/integrate-azure-pipelines/3-understand-pipeline-structure)
### [Plantillas](https://learn.microsoft.com/es-es/training/modules/integrate-azure-pipelines/4-detail-templates)

sacado todo de [Integración con Azure Pipelines](https://learn.microsoft.com/es-es/training/modules/integrate-azure-pipelines/?ns-enrollment-type=learningpath&ns-enrollment-id=learn.wwl.az-400-implement-ci-azure-pipelines-github-actions)
