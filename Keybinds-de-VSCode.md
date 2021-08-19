# Keybinds VSCode - SO

Uno puede elegir los atajos que mas le gusten y le sean mas practicos. Esta es una guia para crearlos sin romper ningunos de los que ya existen en **VSCode**

# Explicacion

El numero de Keybind que necesitamos va a ser enorme si queremos que cada tarea tenga su Keybind. Entonces vamos a elegir la siguiente metodologia:


La idea detrás de las Keybinds para correr el TP es que sean lo mas intuitivas posibles sin modificar las keybinds utiles dentro de **VSCode**. 

### No es recomendable:



```ctrl + "tecla"``` Puede sobrescribir un atajo en **VSCode**

```alt + "tecla"``` Puede sobrescribir un atajo en **VSCode**

``ctrl + shift + "tecla"`` Puede sobrescribir un atajo en **VSCode**

``ctrl + alt + "tecla"`` Puede sobrescribir un atajo en **VSCode** y algunos atajos son atajos que se usan en la maquina virtual como para abrir la terminal

# Keybinds

Vamos a elegir la siguiente combinacion de teclas:

``alt + shift + "tecla" + "tecla"`` Esta es la mejor opcion que tenemos para armar nuestros atajos. ¿Porque hay dos "teclas"? Con un ejemplo se aclara.

Supongamos que tenemos las siguiente tareas en cada modulo:
 
 - Build Modulo
 - Run Modulo
 
Siguiendo la idea de arriba nos quedaria algo asi:

| Atajo | Funcion |
| -----  | --------- |
| alt + shift + b + m | Build Modulo |
| alt + shift + r + m | Run Modulo |

La idea general es algo asi: `` alt + shift  + "funcion" + "modulo"``

Si tenemos los modulos  **Server**,  **Cliente** y agregamos un atajo en cada modulo para correr con **Valgrind**:


| Atajo | Funcion |
| -----  | --------- |
| alt + shift + b + s | Build Server |
| alt + shift + r + s | Run Server |
| alt + shift + v + s | Valgrind Server |
| alt + shift + b + c | Build Cliente |
| alt + shift + b + c | Run Cliente |
| alt + shift + v + c | Valgrind Cliente |

Hay que tener en cuenta que dos modulos pueden tener la misma primer letra como **server** y **sergio**. Hay muchas soluciones para esto. Por ejemplo: invertir las teclas, ampliar la cantidad de letras que se usan para identificar los modulos con conflicto, cambiar el nombre del modulo, usar otra letra identificadora del modulo, etc.

### Ejemplo archivo de atajos

```c
// Place your key bindings in this file to override the defaults

/* Atajos para TP - Operativos*/
[
    {
        "key": "alt+shift+b alt+shift+a",
        "command": "workbench.action.tasks.runTask",
        "args": "Build All"
    },
    {
        "key": "alt+shift+c alt+shift+a",
        "command": "workbench.action.tasks.runTask",
        "args": "Clean All"
    },
    {
        "key": "alt+shift+r alt+shift+p",
        "command": "workbench.action.tasks.runTask",
        "args": "Project Run"
    },
    {
        "key": "alt+shift+v alt+shift+p",
        "command": "workbench.action.tasks.runTask",
        "args": "Project Valgrind"
    },   
    {
        "key": "alt+shift+b alt+shift+p",
        "command": "workbench.action.tasks.runTask",
        "args": "Project Build"
    }, 
    {
        "key": "alt+shift+t alt+shift+p",
        "command": "workbench.action.tasks.runTask",
        "args": "Project Test"
    },
    {
        "key": "alt+shift+b alt+shift+u",
        "command": "workbench.action.tasks.runTask",
        "args": "Utils Build"
    },    

]
```



