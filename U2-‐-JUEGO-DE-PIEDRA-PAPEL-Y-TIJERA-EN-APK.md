# Piedra, Papel y Tijera 🪨📝✂️ — V1

> **Aplicación desarrollada con Python y Flet** | Un clásico juego de decisiones, ahora en tu escritorio y en tu bolsillo como APK de Android.

---

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Arquitectura del Código](#arquitectura-del-código)
- [Lógica del Juego](#lógica-del-juego)
- [Interfaz con Flet](#interfaz-con-flet)
- [Código Completo](#código-completo)
- [Guía de Compilación a APK](#guía-de-compilación-a-apk)

---

##  Descripción

**Piedra, Papel y Tijera V1** es una implementación del famoso juego de decisiones donde el jugador se enfrenta a una máquina que elige de forma completamente aleatoria. La aplicación está construida con **Python** como lenguaje base y **Flet** como framework de interfaz de usuario, lo que permite ejecutarla tanto en el navegador web como compilarla como aplicación nativa de Android.

### ¿Por qué Flet?

Flet permite a los desarrolladores Python construir aplicaciones con interfaces gráficas modernas y responsivas usando el motor de renderizado de **Flutter**, sin necesidad de escribir una sola línea de Dart. Esto significa que el mismo código Python puede ejecutarse como aplicación web, de escritorio o móvil.

---

##  Arquitectura del Código

El proyecto sigue una estructura simple y limpia, ideal para aprender desarrollo de aplicaciones con Flet:

```
piedra-papel-tijera/
│
├── main.py              # Archivo principal de la aplicación
└── requirements.txt     # Dependencias del proyecto
```

### Estructura interna de `main.py`

```python
import flet as ft
import random

def main(page: ft.Page):
    # 1. Configuración de la ventana/página
    # 2. Definición de datos y constantes
    # 3. Lógica del juego (función on_eleccion)
    # 4. Construcción de componentes UI
    # 5. Ensamblado y renderizado del layout

ft.run(main, view=ft.AppView.WEB_BROWSER)
```

---

##  Lógica del Juego

### Datos y constantes

```python
OPCIONES = ["PIEDRA", "PAPEL", "TIJERA"]

jugadorGana   = "EL JUGADOR GANA!\nPIERDE LA MAQUINA!"
jugadorPierde = "EL JUGADOR PIERDE!\nGANA LA MAQUINA!"
empate        = "ES UN EMPATE!"
```

Las tres cadenas de resultado se definen una sola vez como constantes. Esto es una buena práctica: si algún día quieres cambiar el mensaje, solo lo modificas en un lugar.

### Función principal: `on_eleccion(e)`

Esta es la función más importante del proyecto. Se ejecuta cada vez que el jugador pulsa uno de los tres botones.

```python
def on_eleccion(e):
    maquina  = random.choice(OPCIONES)   # La máquina elige al azar
    eleccion = e.control.data            # El jugador elige via el atributo 'data' del botón

    # Actualiza los textos informativos en pantalla
    txt_jugador.value = f"Tu elección: {eleccion}"
    txt_maquina.value = f"La máquina elige: {maquina}"

    # Evaluación de todas las combinaciones posibles (9 en total)
    if eleccion == "PIEDRA" and maquina == "TIJERA":
        txt_match.value = jugadorGana
    # ... (resto de combinaciones)

    page.update()  # ¡Crucial! Redibuja la pantalla con los nuevos valores
```

#### Tabla de resultados completa

| Jugador 🧑 | Máquina 🤖 | Resultado |
|:---:|:---:|:---:|
| PIEDRA 🪨 | TIJERA ✂️ | ✅ Jugador Gana |
| PIEDRA 🪨 | PAPEL 📝 | ❌ Jugador Pierde |
| PIEDRA 🪨 | PIEDRA 🪨 | 🤝 Empate |
| PAPEL 📝 | PIEDRA 🪨 | ✅ Jugador Gana |
| PAPEL 📝 | TIJERA ✂️ | ❌ Jugador Pierde |
| PAPEL 📝 | PAPEL 📝 | 🤝 Empate |
| TIJERA ✂️ | PAPEL 📝 | ✅ Jugador Gana |
| TIJERA ✂️ | PIEDRA 🪨 | ❌ Jugador Pierde |
| TIJERA ✂️ | TIJERA ✂️ | 🤝 Empate |

> ⚠️ **Punto clave:** `page.update()` es la llamada que le indica a Flet que algo cambió en el estado y que debe re-renderizar la interfaz. Sin esta línea, el usuario nunca vería los resultados actualizados.

---

##  Interfaz con Flet

### Sistema de componentes

Flet organiza la UI en una jerarquía de **controles** (widgets). Los controles de layout más importantes en este proyecto son:

| Control | Rol en la aplicación |
|---|---|
| `ft.Page` | La ventana raíz; contiene todo lo demás |
| `ft.Container` | Caja con fondo de color, bordes redondeados y padding |
| `ft.Column` | Apila sus hijos de forma vertical |
| `ft.Row` | Distribuye sus hijos de forma horizontal |
| `ft.Button` | Botón interactivo con estilo personalizado |
| `ft.Text` | Etiqueta de texto estilizable |
| `ft.Divider` | Línea separadora visual |

### Configuración inicial de la página

```python
page.title   = "Piedra, Papel y Tijera - V1"
page.bgcolor = ft.Colors.BLUE_900
page.window.width  = 750
page.window.height = 450
page.padding = 25
```

### Creación de botones con `data`

Un patrón elegante de Flet es el atributo `data` de los controles, que permite adjuntar información arbitraria a un widget sin necesidad de variables globales adicionales:

```python
btn_rock = ft.Button(
    content = "PIEDRA🪨",
    data    = "PIEDRA",          # ← Este valor viaja al handler via e.control.data
    style   = ft.ButtonStyle(
        bgcolor    = ft.Colors.BLUE_GREY,
        text_style = ft.TextStyle(weight=ft.FontWeight.BOLD, size=30)
    ),
    on_click = on_eleccion       # ← Los tres botones comparten el mismo handler
)
```

Los tres botones comparten **exactamente la misma función** `on_eleccion`. La magia está en que cada uno tiene un `data` distinto, por lo que la función puede saber quién fue pulsado sin necesidad de tres funciones separadas.

### Ensamblado del layout

```python
# Fila de botones
row_btns = ft.Row(
    controls  = [btn_rock, btn_paper, btn_scissors],
    alignment = ft.MainAxisAlignment.CENTER,
    spacing   = 30
)

# Layout principal con todo dentro de un contenedor estilizado
main_container = ft.Container(
    content       = main_column,
    padding       = 20,
    bgcolor       = ft.Colors.LIGHT_BLUE_900,
    border_radius = 20,
    expand        = True
)

page.add(main_container)
```

---

##  Código Completo
```
import flet as ft
import random


def main(page: ft.Page):
    page.title = "Piedra, Papel y Tijera - V1"
    page.bgcolor = ft.Colors.BLUE_900
    page.window.width = 750
    page.window.height = 450
    page.padding = 25

    OPCIONES = ["PIEDRA", "PAPEL", "TIJERA"]
    jugadorGana = "EL JUGADOR GANA!\nPIERDE LA MAQUINA!"
    jugadorPierde = "EL JUGADOR PIERDE!\nGANA LA MAQUINA!"
    empate = "ES UN EMPATE!"
    def on_eleccion(e):
        maquina = random.choice(OPCIONES)
        eleccion = e.control.data
        
        txt_jugador.value = f"Tu elección: {eleccion}"
        txt_maquina.value = f"La máquina elige: {maquina}"

        if eleccion=="PIEDRA" and maquina=="TIJERA":
            txt_match.value=jugadorGana
        if eleccion=="PIEDRA" and maquina=="PAPEL":
            txt_match.value=jugadorPierde
        if eleccion=="PIEDRA" and maquina=="PIEDRA":
            txt_match.value=empate

        if eleccion=="PAPEL" and maquina=="TIJERA":
            txt_match.value=jugadorPierde
        if eleccion=="PAPEL" and maquina=="PAPEL":
            txt_match.value=empate
        if eleccion=="PAPEL" and maquina=="PIEDRA":
            txt_match.value=jugadorGana

        if eleccion=="TIJERA" and maquina=="TIJERA":
            txt_match.value=empate
        if eleccion=="TIJERA" and maquina=="PAPEL":
            txt_match.value=jugadorGana
        if eleccion=="TIJERA" and maquina=="PIEDRA":
            txt_match.value=jugadorPierde

        page.update()

    btn_paper = ft.Button(
        content="PAPEL📝",
        data="PAPEL",
        style=ft.ButtonStyle(
            bgcolor=ft.Colors.BLUE_GREY,
            text_style=ft.TextStyle(weight=ft.FontWeight.BOLD, size=30)
        ),
        on_click=on_eleccion
    )

    btn_scissors = ft.Button(
        content="TIJERA✂️",
        data="TIJERA",
        style=ft.ButtonStyle(
            bgcolor=ft.Colors.BLUE_GREY,
            text_style=ft.TextStyle(weight=ft.FontWeight.BOLD, size=30)
        ),
        on_click=on_eleccion
    )

    btn_rock = ft.Button(
        content="PIEDRA🪨",
        data="PIEDRA",
        style=ft.ButtonStyle(
            bgcolor=ft.Colors.BLUE_GREY,
            text_style=ft.TextStyle(weight=ft.FontWeight.BOLD, size=30)
        ),
        on_click=on_eleccion
    )

    txt_jugador = ft.Text(
        value="",
        color=ft.Colors.WHITE,
        size=30,
        weight=ft.FontWeight.BOLD,
    )

    txt_maquina = ft.Text(
        value="",
        color=ft.Colors.AMBER_300,
        size=30,
        weight=ft.FontWeight.BOLD,
    )

    txt_match = ft.Text(
        value="",
        color=ft.Colors.YELLOW_900,
        size=30,
        weight=ft.FontWeight.BOLD,
    )



    row_btns = ft.Row(
        controls=[
            btn_rock,
            btn_paper,
            btn_scissors,
        ],
        alignment=ft.MainAxisAlignment.CENTER,
        spacing=30,
    )

    row_answers = ft.Row(
        controls=[
            txt_jugador,
            txt_maquina,
        ],
        alignment=ft.MainAxisAlignment.CENTER,
        spacing=30,
    )

    row_match = ft.Row(
        controls=[
            txt_match,
        ],
        alignment=ft.MainAxisAlignment.CENTER,
        spacing=30,
    )

    main_column = ft.Column(
        controls=[
            row_btns,
            ft.Divider(),
            row_answers,
            row_match,
        ]
    )

    main_container = ft.Container(
        content=main_column,
        padding=20,
        bgcolor=ft.Colors.LIGHT_BLUE_900,
        border_radius=20,
        expand=True,
    )
    
    page.add(main_container)

ft.run(main, view=ft.AppView.WEB_BROWSER)
#ft.app(target=main)

```

## Descarga aqui:
[piedraPapelTijeraV1.py](https://github.com/user-attachments/files/25643952/piedraPapelTijeraV1.py)



# (Opcional pero recomendado) Crea un entorno virtual
`python -m venv venv`
`source venv/bin/activate`      # En Linux/macOS
`venv\Scripts\activate`         # En Windows


# Instala las dependencias
`pip install flet`

---

##  Guía de Compilación a APK

Esta sección documenta el proceso completo para transformar el código Python en una aplicación instalable de Android (`.apk`). Es un proceso de configuración único que requiere instalar varias herramientas base.

---

### Paso 1 — Instalación del Toolchain (Herramientas Base)

Para que Python pueda convertirse en una app de Android, el sistema necesita cuatro pilares fundamentales:

| Herramienta | Descripción | ¿Por qué es necesaria? |
|---|---|---|
| **JDK** (Java Development Kit) | Entorno de ejecución y compilación de Java | Android utiliza Java como lenguaje base para sus herramientas de compilación |
| **Android SDK** | Conjunto de herramientas oficiales de Google | Permite al software interactuar con el hardware del teléfono (cámara, pantalla, etc.) |
| **Flutter SDK** | Framework de UI de Google | Es el motor gráfico que usa Flet para dibujar la interfaz en la pantalla del celular |
| **Git** | Sistema de control de versiones | Permite a Flutter descargar y gestionar sus dependencias internas automáticamente |

> 💡 **Consejo:** La forma más sencilla de instalar Android SDK es a través de **Android Studio**. Al instalarlo, obtienes el SDK y el JDK de forma automática.

---

### Paso 2 — Configuración del Sistema (Variables de Entorno)

No basta con tener los programas instalados; el sistema operativo debe saber **dónde encontrarlos**.

| Variable | Valor de ejemplo | Propósito |
|---|---|---|
| `ANDROID_HOME` | `C:\Users\TuUsuario\AppData\Local\Android\Sdk` | Apunta directamente a la carpeta raíz del Android SDK |
| `PATH` | `...;%FLUTTER_HOME%\bin;%ANDROID_HOME%\tools` | Agrega los ejecutables para usarlos desde cualquier terminal |

**En Windows (PowerShell como Administrador):**
```powershell
[System.Environment]::SetEnvironmentVariable(
    "ANDROID_HOME",
    "C:\Users\TuUsuario\AppData\Local\Android\Sdk",
    "Machine"
)
```

**En Linux/macOS — agrega al final de `~/.bashrc` o `~/.zshrc`:**
```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
export PATH=$PATH:$HOME/flutter/bin
```

> ⚠️ **Advertencia:** Después de modificar las variables de entorno, **cierra y vuelve a abrir** tu terminal para que los cambios surtan efecto.

---

### Paso 3 — Preparación del Proyecto

El código de Flet debe seguir un estándar específico para que el empaquetador lo reconozca:

#### Requisito 1: El archivo principal debe llamarse `main.py`

```
✅ Correcto:  main.py
❌ Incorrecto: app.py, piedra_papel.py, juego.py
```

> ⚠️ **Advertencia crítica:** Si el archivo tiene cualquier otro nombre, el proceso de compilación fallará sin dar un error descriptivo.

#### Requisito 2: Crear `requirements.txt`

```bash
# Genera el archivo automáticamente con las librerías de tu entorno virtual
pip freeze > requirements.txt

# O créalo manualmente con el contenido mínimo
echo "flet" > requirements.txt
```

---

### Paso 4 — Validación con Flutter Doctor

Antes de compilar, ejecuta este diagnóstico para confirmar que todo el toolchain está correctamente instalado:

```bash
flutter doctor
```

Una salida exitosa se verá así:

```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.x.x)
[✓] Android toolchain - develop for Android devices
[✓] Android Studio (version 2023.x)
[✓] Connected device (1 available)
• No issues found!
```

#### Aceptación de Licencias de Android

Si `flutter doctor` muestra advertencias sobre licencias, ejecuta:

```bash
flutter doctor --android-licenses
```

Responde `y` (yes) a cada pregunta de aceptación de términos. Este paso es **obligatorio e irrenunciable**.

> ⚠️ **Advertencia:** Sin aceptar las licencias, el proceso de build fallará con un error de permisos aunque todo lo demás esté perfectamente configurado.

---

### Paso 5 — Construcción del APK (The Build) 

Una vez superados todos los pasos anteriores, ejecuta desde la raíz de tu proyecto:

```bash
flet build apk
```

#### ¿Qué hace exactamente `flet build apk`?

Este comando orquesta un proceso complejo que integra tres capas tecnológicas en un único archivo instalable:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Archivo .apk resultante                     │
├─────────────────────────────────────────────────────────────────┤
│  🐍  Tu código Python       →   main.py + librerías             │
│  🐍  Intérprete Python       →   CPython embebido               │
│  🎨  Motor gráfico           →   Flutter/Flet renderizado nativo │
└─────────────────────────────────────────────────────────────────┘
```

El proceso puede tardar **entre 5 y 20 minutos** la primera vez, ya que Flutter necesita descargar y compilar dependencias adicionales.

#### Resultado

```bash
# El APK se genera en la siguiente ruta dentro de tu proyecto:
build/apk/app-release.apk
```

Transfiere este archivo a tu dispositivo Android e instálalo. Es posible que debas habilitar la opción **"Instalar desde fuentes desconocidas"** en la configuración de seguridad de tu teléfono.

---

## Link de Drive del APK del juego:
https://drive.google.com/file/d/1HFdSdWg95QckC0jglCr-W5OCLYt8Hnx4/view?usp=sharing


