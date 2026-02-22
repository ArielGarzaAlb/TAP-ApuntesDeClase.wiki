## Unidad 1: Interfaz Gráfica de Usuario con Flet

### 1. Creación de Interfaz Gráfica para Usuarios

#### Paradigma de Flet: Árbol de Controles

Flet adopta un paradigma de desarrollo de GUI declarativo, donde la interfaz de usuario se construye como un **árbol de controles** (widgets). Cada control es un objeto que representa un elemento visual de la interfaz, como un botón, un campo de texto o un contenedor. Estos controles se anidan unos dentro de otros, formando una estructura jerárquica que define la disposición y composición de la interfaz. Este enfoque facilita la comprensión y el mantenimiento del código, ya que la estructura visual se refleja directamente en la estructura del código.

Por ejemplo, un `Container` podría contener un `Column`, que a su vez podría contener varios `Text` y `Button`.

#### Inicialización de una Aplicación Flet (`ft.app`)

Toda aplicación Flet se inicializa utilizando la función `ft.app()`. Esta función toma como argumento principal una función que define la lógica de la aplicación y que recibe un objeto `page` como parámetro.

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    # La lógica de la aplicación va aquí
    page.add(ft.Text("¡Hola, Flet!"))

if __name__ == "__main__":
    ft.app(target=main)
```

En este ejemplo, `main` es la función principal de la aplicación. `ft.app(target=main)` inicia la aplicación Flet, pasando la función `main` como el punto de entrada.

#### Estructura Básica de una Página (`page`)

El objeto `page` es el lienzo principal de la aplicación Flet. Es una instancia de `ft.Page` y representa la ventana o el área visible de la aplicación. En la `page` se añaden y organizan todos los controles que conforman la interfaz de usuario. La `page` proporciona propiedades para configurar el título, el tamaño, el color de fondo y otros atributos de la ventana.

**Propiedades comunes de `page`:**

*   `title`: Título de la ventana de la aplicación.
*   `vertical_alignment`: Alineación vertical de los controles en la página.
*   `horizontal_alignment`: Alineación horizontal de los controles en la página.
*   `window_width`, `window_height`: Dimensiones iniciales de la ventana.
*   `add()`: Método para añadir uno o más controles a la página.
*   `update()`: Método fundamental para refrescar la interfaz de usuario después de cualquier cambio en los controles.

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Mi Primera Aplicación Flet"
    page.vertical_alignment = ft.MainAxisAlignment.CENTER
    page.add(
        ft.Text("Bienvenido a Flet", size=30),
        ft.ElevatedButton("Haz clic aquí")
    )
    page.update() # Es importante llamar a update() después de añadir o modificar controles

if __name__ == "__main__":
    ft.app(target=main)
```

### 2. Tipos de Eventos

Los eventos son acciones que ocurren en la interfaz de usuario, generalmente como resultado de la interacción del usuario. Flet, al igual que otros frameworks de GUI, proporciona mecanismos para detectar y responder a estos eventos.

Los eventos más comunes en Flet incluyen:

*   **Clicks (Eventos de Clic):** Ocurren cuando un usuario hace clic en un control interactivo como un `Button` o un `IconButton`.
    *   **Manifestación en componentes:** Propiedades como `on_click` en `ft.Button`, `ft.ElevatedButton`, `ft.TextButton`, etc.

*   **Cambios de Valor (Eventos de Cambio):** Se disparan cuando el valor de un control cambia. Esto es común en campos de entrada de texto, casillas de verificación o controles deslizantes.
    *   **Manifestación en componentes:** Propiedades como `on_change` en `ft.TextField`, `ft.Checkbox`, `ft.Slider`, `ft.Dropdown`, etc.

*   **Eventos de Teclado:** Ocurren cuando el usuario presiona o suelta una tecla. Aunque menos comunes directamente en controles individuales, son importantes para la navegación o atajos de teclado a nivel de página.
    *   **Manifestación en componentes:** A nivel de la `page` con `on_keyboard_event`. Algunos controles como `ft.TextField` pueden tener eventos relacionados con la entrada de texto.

*   **Eventos de Enfoque (Focus):** Se disparan cuando un control gana o pierde el enfoque.
    *   **Manifestación en componentes:** Propiedades como `on_focus` y `on_blur` en `ft.TextField` o `ft.Button`.

*   **Eventos de Desplazamiento (Scroll):** Ocurren cuando el usuario se desplaza por un área con contenido desplazable.
    *   **Manifestación en componentes:** Propiedades como `on_scroll` en `ft.ListView` o `ft.Column` con `scroll=ft.ScrollMode.ALWAYS`.

**Ejemplo de cómo se manifiestan los eventos:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Ejemplo de Eventos"

    def button_clicked(e):
        print("Botón presionado!")

    def text_field_changed(e):
        print(f"Campo de texto cambió a: {e.control.value}")

    page.add(
        ft.TextField(label="Introduce tu nombre", on_change=text_field_changed),
        ft.ElevatedButton("Haz clic", on_click=button_clicked)
    )
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

### 3. Manejo de Eventos

El manejo de eventos en Flet se realiza mediante **funciones manejadoras (event handlers)**. Estas son funciones Python normales que se asocian a un evento específico de un control. Cuando el evento ocurre, Flet llama a la función manejadora correspondiente, pasándole un objeto `event` (comúnmente `e`) que contiene información sobre el evento.

#### Uso de Funciones Manejadoras y Cómo se Pasan como Argumentos

Las funciones manejadoras se asignan a las propiedades de evento de los controles. Por ejemplo, para un botón, la propiedad `on_click` espera una función como su valor.

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Manejo de Eventos"

    # Función manejadora para el botón
    def mi_boton_presionado(e):
        page.add(ft.Text("¡El botón fue presionado!"))
        page.update() # Es crucial actualizar la página

    mi_boton = ft.ElevatedButton("Presióname", on_click=mi_boton_presionado)

    page.add(mi_boton)
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

En este caso, `mi_boton_presionado` es la función manejadora. Se pasa como argumento a `on_click` del `ft.ElevatedButton`.

#### Flujo de Actualización de la UI mediante `page.update()`

Una característica fundamental de Flet es su modelo de actualización de la UI. Después de que un evento ocurre y la función manejadora modifica el estado de la aplicación (por ejemplo, cambia el texto de un control, añade un nuevo control, etc.), los cambios no se reflejan automáticamente en la interfaz. Es **imprescindible llamar a `page.update()`** para notificar a Flet que la UI necesita ser redibujada con los nuevos estados.

Este modelo garantiza eficiencia, ya que Flet puede optimizar las actualizaciones de la UI, enviando solo los cambios necesarios al cliente web o de escritorio subyacente.

**Ejemplo de flujo de actualización:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Contador Simple"
    page.vertical_alignment = ft.MainAxisAlignment.CENTER

    numero_texto = ft.Text("0", size=40)

    def incrementar(e):
        numero_texto.value = str(int(numero_texto.value) + 1)
        page.update() # ¡Importante! Actualiza la UI después de cambiar el valor

    def decrementar(e):
        numero_texto.value = str(int(numero_texto.value) - 1)
        page.update() # ¡Importante! Actualiza la UI después de cambiar el valor

    page.add(
        ft.Row(
            [
                ft.IconButton(ft.icons.REMOVE, on_click=decrementar),
                numero_texto,
                ft.IconButton(ft.icons.ADD, on_click=incrementar),
            ],
            alignment=ft.MainAxisAlignment.CENTER,
        )
    )
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

### 4. Manejo de Componentes Gráficos de Control

Flet ofrece una rica colección de controles (widgets) para construir interfaces de usuario. Aquí analizaremos algunos de los principales y cómo se gestionan sus propiedades para la interacción.

#### Buttons (Botones)

Los botones son elementos interactivos que permiten al usuario disparar una acción. Flet ofrece varios tipos de botones: `ft.Button`, `ft.ElevatedButton`, `ft.TextButton`, `ft.IconButton`, entre otros.

**Propiedades comunes:**

*   `text`: El texto que se muestra en el botón.
*   `on_click`: La función manejadora que se ejecuta cuando el botón es presionado.
*   `icon`: Un icono a mostrar en el botón (para `ft.IconButton` y algunos otros).
*   `disabled`: Booleano que indica si el botón está deshabilitado.
*   `style`: Permite personalizar la apariencia (color, fuente, etc.).

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Ejemplo de Botones"

    def mostrar_mensaje(e):
        page.add(ft.Text(f"Has presionado: {e.control.text}"))
        page.update()

    page.add(
        ft.ElevatedButton("Botón Elevado", on_click=mostrar_mensaje),
        ft.TextButton("Botón de Texto", on_click=mostrar_mensaje),
        ft.IconButton(ft.icons.STAR, on_click=mostrar_mensaje, tooltip="Botón de Estrella"),
    )
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

#### TextFields (Campos de Texto)

Permiten al usuario ingresar y editar texto.

**Propiedades comunes:**

*   `label`: Texto de etiqueta flotante para el campo de entrada.
*   `value`: El texto actual en el campo.
*   `hint_text`: Texto de sugerencia que se muestra cuando el campo está vacío.
*   `on_change`: Función manejadora que se dispara cada vez que el texto cambia.
*   `on_submit`: Función manejadora que se dispara cuando el usuario presiona Enter.
*   `password`: Booleano, si es `True`, oculta el texto.
*   `multiline`: Booleano, si es `True`, permite múltiples líneas de texto.

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Ejemplo de TextField"

    nombre_campo = ft.TextField(label="Ingresa tu nombre")
    saludo_texto = ft.Text("")

    def enviar_nombre(e):
        saludo_texto.value = f"Hola, {nombre_campo.value}!"
        page.update()

    page.add(
        nombre_campo,
        ft.ElevatedButton("Saludar", on_click=enviar_nombre),
        saludo_texto
    )
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

#### Containers (Contenedores)

Los `Container` son controles versátiles que sirven para agrupar otros controles y aplicarles estilos como relleno (`padding`), márgenes (`margin`), bordes (`border`), colores de fondo (`bgcolor`) y alineación. Son fundamentales para el diseño de la interfaz.

**Propiedades comunes:**

*   `content`: El control hijo que contiene el contenedor.
*   `padding`, `margin`: Espaciado interno y externo.
*   `alignment`: Alineación del contenido dentro del contenedor.
*   `bgcolor`: Color de fondo.
*   `border_radius`: Radio del borde para esquinas redondeadas.

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Ejemplo de Container"

    page.add(
        ft.Container(
            content=ft.Text("Este es un contenedor con estilo."),
            padding=20,
            margin=10,
            alignment=ft.alignment.center,
            bgcolor=ft.colors.BLUE_GREY_100,
            border_radius=10
        ),
        ft.Container(
            content=ft.ElevatedButton("Otro Contenedor", on_click=lambda e: print("Clic en otro contenedor")),
            padding=15,
            margin=ft.margin.only(top=5, left=5),
            bgcolor=ft.colors.LIGHT_BLUE_50,
            border_radius=ft.border_radius.all(5)
        )
    )
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

#### Row/Column (Fila/Columna)

`Row` y `Column` son controles de diseño esenciales para organizar otros controles en distribuciones horizontales o verticales, respectivamente. Utilizan un sistema de alineación similar a Flexbox.

**Propiedades comunes:**

*   `controls`: Una lista de los controles que se dispondrán en la fila o columna.
*   `alignment`: Alineación de los controles a lo largo del eje principal (`start`, `center`, `end`, `space_between`, `space_around`, `space_evenly`).
*   `cross_axis_alignment`: Alineación de los controles a lo largo del eje transversal.
*   `spacing`: Espacio entre los controles hijos.
*   `expand`: Booleano o entero, indica si el control debe expandirse para llenar el espacio disponible.

**Ejemplo:**

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Ejemplo de Row y Column"

    page.add(
        ft.Column(
            [
                ft.Text("Controles en Columna:", size=20),
                ft.Row(
                    [
                        ft.ElevatedButton("Botón 1"),
                        ft.Text("Elemento Central"),
                        ft.ElevatedButton("Botón 2"),
                    ],
                    alignment=ft.MainAxisAlignment.SPACE_AROUND,
                    spacing=10
                ),
                ft.TextField(label="Campo de texto en columna"),
                ft.Container(
                    content=ft.Text("Contenedor en columna"),
                    padding=10,
                    bgcolor=ft.colors.AMBER_100
                )
            ],
            alignment=ft.MainAxisAlignment.START,
            horizontal_alignment=ft.CrossAxisAlignment.CENTER,
            spacing=20
        )
    )
    page.update()

if __name__ == "__main__":
    ft.app(target=main)
```

Estos controles y sus propiedades son la base para construir interfaces de usuario dinámicas e interactivas en Flet, permitiendo un alto grado de personalización y control sobre el diseño y el comportamiento de la aplicación.

### Fuentes Bibliográficas

<ref id="1"/>Flet. (s.f.). *Flet Documentation*. Recuperado de [https://flet.dev/docs/](https://flet.dev/docs/)

<ref id="2"/>GUI: qué es una interfaz gráfica de usuario. (2021, 28 enero). IONOS Digital Guide. https://www.ionos.mx/digitalguide/paginas-web/desarrollo-web/que-es-una-gui/

https://medium.com/django-unleashed/how-to-build-cross-platform-desktop-apps-in-python-with-flet-cf587cae8914
_No fue posible pasarla a APA con Scribbr_
