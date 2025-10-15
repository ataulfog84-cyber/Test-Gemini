La siguiente es una lista exhaustiva de comandos de **Git** (Línea de Comandos) y una descripción de las **acciones clave de GitHub** (Plataforma Colaborativa), tal como se detallan en la guía:

Git es la herramienta que proporciona los comandos para el control de versiones local. GitHub es la plataforma que aloja los repositorios de Git y añade funcionalidades colaborativas y sociales.

## **Comandos de Git (Línea de Comandos \- CLI)**

Los comandos de Git son vitales para la gestión del flujo de trabajo, que incluye la configuración inicial, la manipulación de archivos entre el directorio de trabajo, el área de preparación (*staging area*) y el repositorio local (`.git`), y la sincronización con repositorios remotos.

### **A. Configuración y Creación del Repositorio**

| Comando | Descripción | Citas |
| ----- | ----- | ----- |
| **`git config --global user.name "Tu Nombre"`** | Configura tu nombre de usuario de Git. Se hace una sola vez por máquina y se guarda en la configuración global. |  |
| **`git config --global user.email "tu@email.com"`** | Configura tu correo electrónico de Git para asociarlo a tus *commits*. |  |
| **`git init`** | **Inicializa un nuevo repositorio Git** en el directorio actual. Esto crea un directorio oculto `.git` en tu proyecto. |  |
| **`git clone <URL>`** | **Copia un repositorio existente** (remoto) en tu máquina local. |  |

### **B. Flujo de Trabajo Local (Staging y Commits)**

| Comando | Descripción | Citas |
| ----- | ----- | ----- |
| **`git status`** | **Muestra el estado de los archivos:** qué cambios están listos para el siguiente *commit*, qué cambios están pendientes, qué archivos están modificados, preparados, o no rastreados. |  |
| **`git add <archivo>`** | **Añade los cambios de un archivo** específico al área de preparación (*staging*). |  |
| **`git add .`** | **Añade todos los cambios** de todos los archivos al área de preparación. |  |
| **`git commit -m "mensaje"`** | **Guarda los cambios** de la zona de preparación en el repositorio local (`.git`) como una nueva instantánea (*commit*). |  |
| **`git log`** | Muestra el **historial de *commits***, incluyendo hashes, autores y mensajes. |  |
| **`git diff`** | Muestra las **diferencias** entre los archivos en el directorio de trabajo y la zona de preparación. |  |
| **`git reset --hard HEAD`** | **Desecha todos los cambios no confirmados** en el directorio de trabajo y la zona de preparación. |  |

### **C. Ramas y Fusión (Branching and Merging)**

| Comando | Descripción | Citas |
| ----- | ----- | ----- |
| **`git branch`** | Lista las ramas locales o crea una nueva rama si se añade un nombre. |  |
| **`git checkout <rama>`** | Cambia a una rama existente. |  |
| **`git checkout -b <rama>`** | **Crea una nueva rama y la cambia a ella** de inmediato. |  |
| **`git merge <rama>`** | **Fusiona los cambios** de la rama especificada en la rama actual. |  |

### **D. Sincronización con Repositorios Remotos (GitHub)**

Estos comandos son cruciales para conectar el repositorio local de Git con el repositorio remoto de GitHub:

| Comando | Descripción | Citas |
| ----- | ----- | ----- |
| **`git remote add origin URL_DEL_REPOSITORIO_EN_GITHUB`** | Añade un repositorio remoto (alojado en GitHub) a tu proyecto local, típicamente usando el alias `origin`. |  |
| **`git remote -v`** | Muestra las URLs de los repositorios remotos configurados. |  |
| **`git push`** | **Envía los *commits* locales** de la rama actual al repositorio remoto. |  |
| **`git push -u origin main`** | Sube los *commits* a la rama principal del repositorio remoto y establece `origin` como el remoto de seguimiento (ejemplo de la subida inicial). |  |
| **`git fetch`** | **Descarga** los objetos y referencias de un repositorio remoto (como GitHub), pero **no los fusiona** con la rama local. |  |
| **`git pull`** | **Descarga los cambios** del repositorio remoto y los **fusiona** automáticamente con la rama local. Es equivalente a `git fetch` \+ `git merge`. |  |

---

## **Funcionalidades de GitHub (Plataforma Colaborativa)**

GitHub, como servicio web que aloja repositorios de Git, se enfoca en la colaboración y gestión de proyectos, utilizando funcionalidades de la plataforma en lugar de comandos de la línea de comandos (aunque estas acciones a menudo resultan en comandos Git remotos ejecutados detrás de escena).

Las principales características colaborativas y de gestión de la plataforma GitHub incluyen:

1. **Bifurcación (*Forking*)**: Permite a un desarrollador obtener su **propia copia** de un repositorio público en su cuenta de GitHub.  
2. **Solicitudes de Incorporación de Cambios (*Pull Requests* \- PRs)**: Un mecanismo para que un desarrollador proponga que sus cambios sean **integrados en el repositorio original**. Esto facilita las revisiones de código.  
3. **Issues**: Permiten a los usuarios **reportar *bugs***, sugerir características o debatir ideas, facilitando la organización mediante la asignación de etiquetas y responsables.  
4. **Discussions**: Un foro para **conversaciones más amplias** sobre temas técnicos o de proyecto.  
5. **GitHub Pages**: Una característica que permite a cualquier repositorio público o privado **alojar un sitio web estático** directamente desde una rama específica.  
6. **Creación de Repositorios Remotos**: La capacidad de ir a la cuenta de GitHub y **crear un nuevo repositorio** que puede ser inicializado con un `README.md`, un archivo `.gitignore` y una licencia.  
7. **Revisiones de Código**: La plataforma soporta la revisión de código dentro del flujo de las *pull requests*.

