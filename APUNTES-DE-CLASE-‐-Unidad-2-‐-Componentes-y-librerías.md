# Unidad 2: Componentes y Librerías en Python con Flet
---

## Tabla de Contenidos

1. [Definición Conceptual: Componentes, Paquetes y Librerías](#1-definición-conceptual-componentes-paquetes-y-librerías)
2. [Librerías del Lenguaje Python en Flet](#2-librerías-del-lenguaje-python-en-flet)
3. [Creación de Componentes Definidos por el Usuario](#3-creación-de-componentes-definidos-por-el-usuario)
4. [Creación y Uso de Paquetes del Usuario](#4-creación-y-uso-de-paquetes-del-usuario)
5. [Bibliografía](#5-bibliografía)
6. [Códigos Usados](#6-códigos-usados)

---

## 1. Definición Conceptual: Componentes, Paquetes y Librerías

### 1.1 ¿Qué es un Componente (Control) en Python/Flet?

En programación orientada a objetos, un **componente** es una unidad de software autocontenida, reutilizable y con una responsabilidad bien definida. Encapsula tanto su estado (datos) como su comportamiento (métodos), exponiendo únicamente una interfaz pública clara hacia el exterior.

En el ecosistema de **Flet**, los componentes reciben el nombre de **Controls** y son la unidad mínima de construcción de interfaces. Todo lo que el usuario ve en pantalla —un botón, un texto, una imagen, un contenedor— es una instancia de alguna clase que hereda de `ft.Control`.

```
ft.Control  ←  clase base de todo elemento visual en Flet
    │
    ├── ft.Container      → caja con padding, borde, color de fondo
    ├── ft.Text           → texto en pantalla
    ├── ft.Button         → botón interactivo
    ├── ft.Column / Row   → layouts de disposición
    ├── ft.GridView       → cuadrícula responsive
    └── ... (más de 60 controles integrados)
```

> **Principio clave:** Un Control en Flet no es solo un widget visual; es un objeto Python completo, con atributos, métodos y la capacidad de reaccionar a eventos mediante callbacks.

### 1.2 ¿Qué es una Librería en Python?

Una **librería** (o biblioteca) es una colección de módulos y paquetes que extienden las capacidades del lenguaje sin necesidad de reimplementar funcionalidades comunes. Se clasifican en tres categorías:

| Categoría | Descripción | Ejemplos |
|---|---|---|
| **Librería Estándar** | Incluida con Python, sin instalación adicional | `math`, `datetime`, `json`, `random`, `dataclasses` |
| **Librería de Terceros** | Instalada vía `pip` desde PyPI | `flet`, `matplotlib`, `flet-charts`, `requests` |
| **Librería del Usuario** | Módulos propios organizados en paquetes | `componentes/`, `modelos/`, `utils/` |

### 1.3 ¿Qué es un Paquete en Python?

Un **paquete** es un directorio que contiene uno o más módulos `.py` y, obligatoriamente, un archivo `__init__.py` (en Python 3.3+ es opcional gracias a los *namespace packages*, pero es buena práctica incluirlo). Los paquetes permiten organizar el código de forma jerárquica y modular.

```
mi_proyecto/
│
├── main.py                  # Punto de entrada
├── assets/                  # Recursos estáticos (imágenes, fuentes)
│
├── componentes/             # ← PAQUETE de componentes visuales
│   ├── __init__.py
│   ├── tarjeta_perfil.py
│   └── product_card.py
│
└── modelos/                 # ← PAQUETE de modelos de datos
    ├── __init__.py
    └── usuario.py
```

### 1.4 Arquitectura de Flet y su relación con estos conceptos

Flet implementa el patrón de diseño **Composite**: los controles pueden contener otros controles, formando un árbol jerárquico de componentes. Esta arquitectura espeja exactamente el modelo de componentes de Flutter (su tecnología base), pero programado íntegramente en Python.

```
ft.Page  (raíz del árbol)
└── ft.Container  (mainContainer)
    └── ft.Column
        ├── ft.Container  (storeTitleContainer)
        │   └── ft.Column
        │       ├── ft.Text  ("ARCTIC1207 - TECHSTORE.MX")
        │       └── ft.Text  (carritoText)
        ├── ft.Divider
        └── ft.GridView  (productsGridView)
            ├── ProductCard  ← Componente definido por el usuario
            ├── ProductCard
            └── ...
```
*Árbol de componentes extraído de `main.py`.*

---

## 2. Librerías del Lenguaje Python en Flet

Flet no opera en aislamiento: se apoya constantemente en la **librería estándar de Python** para enriquecer la lógica de negocio y la generación dinámica de interfaces.

### 2.1 `random` — Simulación de Datos

La librería `random` permite generar valores pseudoaleatorios, muy útil en etapas de prototipado para simular fuentes de datos reales (sensores, APIs, bases de datos).

**Uso en `dashboardEjemplo.py` y `dashboardEjemploPractica.py`:**

```python
import random  # Librería estándar — no requiere instalación

def generar_grafica_dispersion():
    # Simulando 20 lecturas de un sensor
    x = [i for i in range(20)]
    y = [random.randint(10, 50) for _ in range(20)]  # ← valores aleatorios entre 10 y 50

    fig, ax = plt.subplots(figsize=(4, 3))
    ax.scatter(x, y, color="purple", alpha=0.6, edgecolors="white")
    ax.set_title("Muestreo de Sensores", fontsize=10, weight="bold")
    plt.tight_layout()
    return fig
```

**¿Qué aporta al proyecto?** Permite que el dashboard funcione y luzca real aun sin una fuente de datos conectada. `random.randint(a, b)` genera un entero aleatorio entre `a` y `b` (ambos inclusive), simulando lecturas de sensores industriales.

---

### 2.2 `dataclasses` — Modelos de Datos Declarativos

El módulo `dataclasses` (introducido en Python 3.7) genera automáticamente métodos especiales (`__init__`, `__repr__`, `__eq__`) a partir de simples anotaciones de tipo. Elimina el código repetitivo de los modelos de datos.

**Uso en `componentesDataClasses.py`:**

```python
from dataclasses import dataclass
import flet as ft

@dataclass           # ← decorador que transforma la clase en un dataclass
class Usuario:
    nombre: str      # Campo obligatorio
    rol: str         # Campo obligatorio
    color_borde: str = ft.Colors.BLUE  # Campo opcional con valor por defecto
```

**Comparativa: clase tradicional vs. dataclass**

| Característica | Clase tradicional (`componentesClases.py`) | Dataclass (`componentesDataClasses.py`) |
|---|---|---|
| Definición del `__init__` | Manual, explícita | Automática vía decorador |
| Líneas de código del modelo | ~6 líneas | ~4 líneas |
| Legibilidad del modelo | Media | Alta |
| `__repr__` automático | ❌ No | ✅ Sí |
| `__eq__` automático | ❌ No | ✅ Sí |
| Comportamiento en Flet | Idéntico | Idéntico |

```python
# Con clase tradicional:
class Usuario:
    def __init__(self, nombre, rol, color_borde=ft.Colors.BLUE):
        self.nombre = nombre
        self.rol = rol
        self.color_borde = color_borde

# Con dataclass — EQUIVALENTE pero más conciso:
@dataclass
class Usuario:
    nombre: str
    rol: str
    color_borde: str = ft.Colors.BLUE
```

> **Nota:** Ambas implementaciones producen exactamente el mismo resultado visual en Flet. La elección entre una y otra es una decisión de **estilo y mantenibilidad**, no de funcionalidad.

---

### 2.3 Otras Librerías Estándar Relevantes para Proyectos Flet

Aunque no se usan directamente en los ejemplos adjuntos, las siguientes librerías son habituales en proyectos Flet de mayor escala:

| Librería | Caso de uso típico en Flet |
|---|---|
| `json` | Persistir preferencias de usuario, leer configuraciones, consumir APIs REST |
| `datetime` | Mostrar fechas en dashboards, calcular vencimientos, timestamps en logs |
| `math` | Cálculos en gráficas, posicionamiento de elementos, conversiones |
| `os` / `pathlib` | Gestión de rutas de `assets_dir`, lectura de archivos locales |
| `threading` | Tareas en segundo plano sin bloquear la UI (con `page.update()`) |
| `csv` | Importar datos tabulares para poblar `ft.DataTable` o gráficas |

---

### 2.4 Librerías de Terceros Usadas en los Proyectos

```python
import flet as ft           # Framework principal de UI
import flet_charts as fch   # Integración de gráficas (flet-charts en PyPI)
import matplotlib.pyplot as plt  # Motor de renderizado de gráficas
```

La integración `flet_charts.MatplotlibChart` es el **puente** entre el ecosistema científico de Python (`matplotlib`) y la interfaz gráfica de Flet:

```python
fig_1 = generar_grafica_barras()  # matplotlib genera la figura

# MatplotlibChart la convierte en un Control de Flet
contenedor_1 = ft.Container(
    content=fch.MatplotlibChart(figure=fig_1),
    border=ft.Border.all(4, ft.Colors.BLUE_900),
    border_radius=10,
    padding=5
)
plt.close(fig_1)  # Liberar memoria — buena práctica obligatoria
```

---

## 3. Creación de Componentes Definidos por el Usuario

### 3.1 Componentes Visuales

Un **componente visual personalizado** en Flet es una clase Python que hereda de algún control base de Flet (típicamente `ft.Container`, `ft.Column`, `ft.UserControl` en versiones anteriores, o `ft.Control`). Al heredar, el componente *es* un control y puede usarse directamente en cualquier parte del árbol de la UI.

#### Estrategia de herencia: `ft.Container`

La forma más común y práctica en Flet moderno es heredar de `ft.Container`, que actúa como una caja configurada con todo tipo de estilos (borde, color de fondo, radio, sombra, padding).

**Ejemplo: `TarjetaPerfil` en `componentesClases.py`**

```python
class TarjetaPerfil(ft.Container):  # ← hereda de Container, ES un Control
    def __init__(self, usuario: Usuario):
        super().__init__()           # ← inicializa ft.Container
        self.usuario = usuario

        # 1. DEFINIR EL CONTENIDO INTERNO
        self.content = ft.Column(
            controls=[
                ft.Text(usuario.nombre, weight=ft.FontWeight.BOLD, size=20),
                ft.Text(usuario.rol, italic=True),
                ft.Button("Ver Perfil", on_click=self.saludar)  # ← método propio
            ],
            tight=True
        )
        # 2. CONFIGURAR ESTILOS del Container padre
        self.border = ft.Border.all(4, usuario.color_borde)
        self.padding = 10
        self.border_radius = 10
        self.width = 200

    def saludar(self, e):  # ← manejador de eventos encapsulado
        print(f"Interactuando con el componente de {self.content.controls[0].value}")
```

**Anatomía del componente visual:**

```
TarjetaPerfil (ft.Container)
│
├── __init__(usuario)     → constructor: recibe datos, configura estilos
│   ├── self.content      → define qué se muestra dentro
│   ├── self.border       → estilo del borde (dinámico según usuario.color_borde)
│   ├── self.padding      → espacio interior
│   ├── self.border_radius→ esquinas redondeadas
│   └── self.width        → ancho fijo
│
└── saludar(e)            → comportamiento al hacer clic (encapsulado)
```

**¿Por qué este patrón es poderoso?**

```python
# Sin componente personalizado (código repetido):
ft.Container(content=ft.Column([ft.Text("Ana"), ft.Text("Dev")]), border=..., padding=10, ...)
ft.Container(content=ft.Column([ft.Text("Carlos"), ft.Text("Arq")]), border=..., padding=10, ...)
ft.Container(content=ft.Column([ft.Text("Ariel"), ft.Text("Dev")]), border=..., padding=10, ...)

# CON componente personalizado (código limpio y reutilizable):
TarjetaPerfil(data1)
TarjetaPerfil(data2)
TarjetaPerfil(data3)
```

---

**Ejemplo más avanzado: `ProductCard` en `main.py`**

`ProductCard` demuestra un componente visual de mayor complejidad, con múltiples niveles de anidamiento y múltiples manejadores de eventos:

```python
class ProductCard(ft.Container):
    def __init__(self, name, description, price, image_path):
        super().__init__()

        # Estilos visuales del card
        self.bgcolor = ft.Colors.WHITE_70
        self.width = 250
        self.border = ft.Border.all(5, ft.Colors.GREY_50)
        self.border_radius = 15
        self.shadow = ft.BoxShadow(blur_radius=10, color=ft.Colors.GREY_100)
        self.padding = 5

        # Contenido: imagen + textos + botones
        self.content = ft.Column(
            controls=[
                ft.Image(src=image_path, border_radius=15, width=225,
                         fit=ft.BoxFit.FIT_WIDTH),
                ft.Text(name, style=ft.TextStyle(
                    size=35, weight=ft.FontWeight.BOLD
                ), color=ft.Colors.BLACK_87),
                ft.Text(description, style=ft.TextStyle(
                    size=20, weight=ft.FontWeight.W_600
                ), color=ft.Colors.BLACK_54),
                ft.Text(f"${price}", style=ft.TextStyle(
                    size=38, weight=ft.FontWeight.BOLD,
                    color=ft.Colors.GREEN_900
                )),
                ft.Row(controls=[
                    ft.Button("Agregar", icon=ft.Icons.ADD_SHOPPING_CART,
                              bgcolor=ft.Colors.ORANGE, on_click=agregarCarritoBtn),
                    ft.Button("Favorito", icon=ft.Icons.FAVORITE,
                              bgcolor=ft.Colors.RED)
                ], alignment=ft.MainAxisAlignment.CENTER)
            ],
            alignment=ft.MainAxisAlignment.CENTER,
            horizontal_alignment=ft.CrossAxisAlignment.CENTER,
        )
```

> **Observación:** `ProductCard` recibe parámetros primitivos (`str`, `int`) mientras que `TarjetaPerfil` recibe un objeto `Usuario`. Ambos enfoques son válidos; el segundo es más escalable cuando los datos del modelo crecen.

---

### 3.2 Componentes No Visuales (Modelos de Datos)

Un **componente no visual** es una clase Python pura, sin herencia de ningún control Flet, cuya única responsabilidad es **representar y organizar datos**. Siguen el principio de **Separación de Responsabilidades**: la lógica/datos viven separados de la presentación.

#### Enfoque 1: Clase Tradicional

```python
# componentesClases.py
class Usuario:
    def __init__(self, nombre, rol, color_borde=ft.Colors.BLUE):
        self.nombre = nombre
        self.rol = rol
        self.color_borde = color_borde
```

- Control total sobre el constructor.
- Permite agregar validaciones, métodos de negocio, propiedades calculadas.

#### Enfoque 2: Dataclass (recomendado para modelos simples)

```python
# componentesDataClasses.py
from dataclasses import dataclass

@dataclass
class Usuario:
    nombre: str
    rol: str
    color_borde: str = ft.Colors.BLUE
```

- Código más conciso y expresivo.
- Genera automáticamente `__init__`, `__repr__` y `__eq__`.
- Documentación implícita mediante anotaciones de tipo.
- Soporte para `field()`, `post_init()`, y `frozen=True` para objetos inmutables.

#### Enfoque 3: Diccionarios (para listas de datos estáticos)

```python
# main.py
products = [
    {"id": 1, "name": "Tarjeta Grafica RX6600",
     "description": "8GB DDR6", "price": 6767,
     "image_path": "rx6600.png"},
    {"id": 2, "name": "Ryzen 7 9800X3D",
     "description": "AM5, 4.70GHz, 8 Nucleos", "price": 8949,
     "image_path": "9800x3d.png"},
    # ...
]
```

> **Cuándo usarlo:** Para datos estáticos de configuración o catálogos pequeños, los diccionarios son pragmáticos. Para sistemas más grandes o datos que cambiarán frecuentemente, se prefiere un modelo de clases.

---

### 3.3 La Clase `App`: Componente No Visual de Orquestación

Un patrón clave presente en todos los ejemplos es la **clase `App`**: un componente no visual que actúa como *controlador* o *orquestador* de toda la aplicación.

```python
# Patrón presente en componentesClases.py, componentesDataClasses.py y main.py
class App:
    def __init__(self, page: ft.Page):
        self.page = page          # ← página como atributo de instancia
        
        # 1. Configuración global de la página
        self.page.title = "ARCTIC1207 - TECHSTORE.MX"
        self.page.bgcolor = ft.Colors.GREY_400
        self.page.window.maximized = True
        
        # 2. Creación de modelos de datos
        # (en main.py: lista 'products' global)
        
        # 3. Creación de componentes visuales como atributos
        self.productsGridView = ft.GridView(runs_count=4, spacing=25, expand=1)
        
        # 4. Población de datos en componentes
        for p in products:
            self.productsGridView.controls.append(
                ProductCard(name=p["name"], description=p["description"],
                            price=p["price"], image_path=p["image_path"])
            )
        
        # 5. Delegación de la construcción de UI
        self.build()

    def build(self):
        # Responsabilidad única: armar el árbol de UI y añadirlo a la página
        self.page.add(self.mainContainer)
        self.page.update()

# Punto de entrada mínimo
def main(page: ft.Page):
    App(page)

ft.run(main, assets_dir="assets")
```

**Beneficios del patrón `App`:**

| Sin clase `App` | Con clase `App` |
|---|---|
| Todo en `main()`: difícil de mantener | Responsabilidades separadas en métodos |
| Variables globales para compartir estado | Atributos de instancia (`self.x`) |
| No reutilizable | Extensible mediante herencia o composición |
| Difícil de testear | Posible instanciar con mocks de `page` |
| Código lineal y frágil | Estructura orientada a objetos |

---

## 4. Creación y Uso de Paquetes del Usuario

### 4.1 Estructura Recomendada para Proyectos Flet

A medida que un proyecto crece, es indispensable modularizarlo. La siguiente estructura de carpetas aplica los principios de **alta cohesión** y **bajo acoplamiento**:

```
techstore/                          # Raíz del proyecto
│
├── main.py                         # Punto de entrada: solo invoca App(page)
├── requirements.txt                # Dependencias: flet, flet-charts, matplotlib
│
├── assets/                         # Recursos estáticos (imágenes, fuentes, íconos)
│   ├── rx6600.png
│   ├── 9800x3d.png
│   └── ...
│
├── modelos/                        # PAQUETE: clases de datos / entidades
│   ├── __init__.py                 # Expone: from modelos import Usuario, Producto
│   ├── usuario.py                  # Clase/dataclass Usuario
│   └── producto.py                 # Clase/dataclass Producto
│
├── componentes/                    # PAQUETE: Controls reutilizables
│   ├── __init__.py                 # Expone: from componentes import ProductCard
│   ├── product_card.py             # class ProductCard(ft.Container)
│   ├── tarjeta_perfil.py           # class TarjetaPerfil(ft.Container)
│   └── store_header.py             # class StoreHeader(ft.Container)
│
├── vistas/                         # PAQUETE: composición de pantallas completas
│   ├── __init__.py
│   ├── vista_catalogo.py           # class VistaCatalogo
│   └── vista_dashboard.py          # class VistaDashboard
│
└── utils/                          # PAQUETE: funciones auxiliares sin UI
    ├── __init__.py
    └── graficas.py                 # generar_grafica_barras(), generar_grafica_lineas()
```

### 4.2 El Archivo `__init__.py` y las Exportaciones

El archivo `__init__.py` cumple dos roles:

1. **Marcar el directorio como paquete** Python (obligatorio en Python < 3.3).
2. **Definir la API pública** del paquete: qué símbolos se exportan al hacer `from paquete import ...`.

```python
# modelos/__init__.py
from .usuario import Usuario
from .producto import Producto

__all__ = ["Usuario", "Producto"]  # Exportaciones explícitas (buena práctica)
```

```python
# componentes/__init__.py
from .product_card import ProductCard
from .tarjeta_perfil import TarjetaPerfil

__all__ = ["ProductCard", "TarjetaPerfil"]
```

### 4.3 Importación entre Módulos

Con la estructura anterior, `main.py` queda extremadamente limpio:

```python
# main.py — VERSIÓN MODULARIZADA
import flet as ft

from modelos import Producto                  # Importación desde paquete
from componentes import ProductCard           # Importación desde paquete
from vistas import VistaCatalogo              # Importación desde paquete

products = [
    Producto(id=1, name="RX6600", description="8GB DDR6",
             price=6767, image_path="rx6600.png"),
    # ...
]

class App:
    def __init__(self, page: ft.Page):
        self.page = page
        self.page.title = "ARCTIC1207 - TECHSTORE.MX"
        self.vista = VistaCatalogo(page, products)   # delegar a la vista
        self.vista.build()

def main(page: ft.Page):
    App(page)

ft.run(main, assets_dir="assets")
```

### 4.4 Cómo Refactorizar `dashboardEjemplo.py` a un Paquete

El archivo `dashboardEjemplo.py` es un caso de estudio ideal de código que se beneficia de la modularización. Sus funciones de generación de gráficas son independientes de la UI y pertenecen al paquete `utils/`:

```python
# utils/graficas.py
import matplotlib.pyplot as plt
import random

def generar_grafica_barras():
    """Retorna una figura matplotlib de ventas por producto."""
    productos = ["A", "B", "C", "D"]
    ventas = [25, 40, 45, 10]
    fig, ax = plt.subplots(figsize=(4, 3))
    ax.bar(productos, ventas, color="skyblue")
    ax.set_title("Ventas por Producto", fontsize=10, weight="bold")
    plt.tight_layout()
    return fig

def generar_grafica_dispersion(n=20):
    """Retorna una figura matplotlib de lecturas de sensor simuladas."""
    x = list(range(n))
    y = [random.randint(10, 50) for _ in range(n)]
    fig, ax = plt.subplots(figsize=(4, 3))
    ax.scatter(x, y, color="purple", alpha=0.6, edgecolors="white")
    ax.set_title("Muestreo de Sensores", fontsize=10, weight="bold")
    plt.tight_layout()
    return fig
```

```python
# vistas/vista_dashboard.py
import matplotlib.pyplot as plt
import flet as ft
import flet_charts as fch
from utils.graficas import generar_grafica_barras, generar_grafica_dispersion

class VistaDashboard:
    def __init__(self, page: ft.Page):
        self.page = page

    def build(self):
        tablero = ft.GridView(expand=True, runs_count=2, spacing=20)

        for generador in [generar_grafica_barras, generar_grafica_dispersion]:
            fig = generador()
            tablero.controls.append(
                ft.Container(
                    content=fch.MatplotlibChart(figure=fig),
                    border=ft.Border.all(1, "black12"),
                    border_radius=10, padding=5
                )
            )
            plt.close(fig)  # Liberar memoria siempre

        self.page.add(
            ft.Text("Dashboard de Visualización", size=24, weight="bold"),
            ft.Divider(),
            tablero
        )
```

### 4.5 Resumen: Evolución de un Proyecto Flet

```
ETAPA 1 — Script único          ETAPA 2 — Clases en un archivo    ETAPA 3 — Paquetes
─────────────────────           ──────────────────────────────     ──────────────────
main.py (todo mezclado)    →    main.py                       →    main.py
                                  └── class App               →    modelos/
                                  └── class ProductCard       →    componentes/
                                  └── def generarGrafica()    →    utils/
                                                              →    vistas/
```

> Los archivos adjuntos representan la **Etapa 2**. El siguiente paso natural en cualquier proyecto profesional con Flet es migrar a la **Etapa 3**, separando modelos, componentes y utilidades en sus propios paquetes.

---

## 5. Bibliografía


1. **Flet Development Team.** (2024). *Flet Documentation — Controls Reference*. Flet.dev. Recuperado el 28 de marzo de 2026, de https://flet.dev/docs/controls

2. **Python Software Foundation.** (2024). *The Python Standard Library*. Python.org. Recuperado el 28 de marzo de 2026, de https://docs.python.org/es/3/library/

3. **Python Software Foundation.** (2024). *dataclasses — Data Classes*. Python.org. Recuperado el 28 de marzo de 2026, de https://docs.python.org/es/3/library/dataclasses.html 

4. **Lutz, M.** (2013). *Learning Python* (5.ª ed.). O'Reilly Media. *(Edición en español: Aprendiendo Python — cubre POO, módulos y paquetes en profundidad)*

5. **Real Python Team.** (2023). *Python Classes: The Power of Object-Oriented Programming*. Real Python. Recuperado el 28 de marzo de 2026, de https://realpython.com/python-classes/ *(Tutoriales con ejemplos prácticos de OOP)*

6. **Matplotlib Development Team.** (2024). *Matplotlib — Visualization with Python*. Matplotlib.org. Recuperado el 28 de marzo de 2026, de https://matplotlib.org/stable/gallery/index.html *(Galería de gráficas con código fuente)*

7. **PyPI — Python Package Index.** (2024). *flet-charts · PyPI*. PyPI.org. Recuperado el 28 de marzo de 2026, de https://pypi.org/project/flet-charts/ *(Documentación del paquete de integración Flet-Matplotlib)*

---
## 6. Códigos Usados
[componentesClases.py](https://github.com/user-attachments/files/26327248/componentesClases.py)
[componentesDataClasses.py](https://github.com/user-attachments/files/26327249/componentesDataClasses.py)
[dashboardEjemplo.py](https://github.com/user-attachments/files/26327250/dashboardEjemplo.py)
[dashboardEjemploPractica.py](https://github.com/user-attachments/files/26327251/dashboardEjemploPractica.py)
[main.py](https://github.com/user-attachments/files/26327252/main.py)

