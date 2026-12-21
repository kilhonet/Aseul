# Aseul

**Programa gratuito para Windows y macOS que muestra de un vistazo, en la barra de tareas o la barra de menús, cuánto has usado de Claude, Codex y otras IA.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · Español · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> Este documento es una traducción. Si hay alguna diferencia, la [versión en coreano](README.ko.md) es la que prevalece.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20%7C%20macOS%2013%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/aseul?lang=es)

![Pantalla de Aseul](images/aseul-en.png)

## Descripción general

Claude y Codex tienen un límite de 5 horas y un límite semanal, y otras IA tienen sus propios límites semanales o mensuales. Seguramente alguna vez te has topado con uno en plena tarea, o has abierto una página de uso solo para ver cuánto te quedaba.

Aseul coloca un **pequeño indicador circular** en la barra de tareas, junto al reloj (en macOS, en la barra de menús). Un círculo por cuenta: el anillo exterior es el uso semanal y el interior, el uso de 5 horas. Cada anillo se llena en el sentido de las agujas del reloj desde las 12 a medida que lo usas, y pasa del verde al rojo conforme te acercas al límite. Con una mirada sabes si vas justo.

Haz clic en el indicador para abrir la ventana de estado con el uso exacto, el tiempo que falta para el siguiente reinicio, cuándo llegarás al límite al ritmo actual y tu uso de los últimos 7 días. Al cerrar la ventana, el indicador sigue en la barra de tareas y se sigue actualizando.

## Funciones principales

- **Indicador circular** — un anillo doble por cuenta (exterior = semanal, interior = 5 horas). Al principio, de izquierda a derecha: Claude, Codex, Gemini; puedes cambiar el orden.
- **Cinco tramos de color** — cada anillo se divide en cinco tramos del 20 %: verde, verde lima, amarillo, naranja y rojo. Los tramos vacíos se ven tenues, así siempre sabes qué color viene después.
- **Compatible con muchas IA** — Claude · Codex · Gemini (Windows) · GitHub Copilot · Grok · Cursor · OpenCode Go · MiniMax Code. Si has iniciado sesión en la aplicación que usas, aparece sola.
- **Inicio de sesión directo** — para Claude y Codex (ChatGPT), inicia sesión en el navegador desde **Cuenta**, en Configuración. El uso aparece aunque no tengas instalados Claude Code ni Codex y, si ya tienes la sesión iniciada en ellos, Aseul simplemente la lee.
- **Varias cuentas** — añade más cuentas de Claude y Codex y míralas todas juntas. Cada cuenta tiene su círculo en el indicador y su sección en la ventana de estado.
- **Actualización automática** — consulta el uso con regularidad para mantenerlo al día, y más a menudo cuando te acercas rápido a un límite.
- **Cifras al pasar el ratón** — pasa el ratón por el indicador para ver una línea por cuenta, como `Claude : 5% / 50%` (5 horas / semanal).
- **Ventana de estado con forma de reloj** — el arco de color es lo que has usado y la aguja blanca, el tiempo transcurrido. Si el color va por delante de la aguja, estás gastando más rápido que el reloj.
- **Previsión del límite** — te dice cuándo llegarás al límite al ritmo actual, como **Con margen** o **A este ritmo, límite en unos 48 min**.
- **Historial de 7 días** — un gráfico siempre visible en la ventana de estado, con una barra por día que muestra el uso semanal y cuánto se usó ese día.
- **Se adapta al tema de la barra de tareas** — en una barra de tareas clara el indicador se apoya sobre un panel LED negro; en una oscura solo se ven los anillos. El cambio de tema se aplica al instante. También puedes elegir el color de fondo o redondear las esquinas (Windows).
- **Un indicador en cada monitor** — el indicador también aparece en la barra de tareas del segundo monitor, y la ventana de estado se abre en el monitor donde haces clic (Windows).
- **Solo los servicios que usas** — solo se dibujan círculos para los servicios con sesión iniciada. Si solo usas Codex, solo verás el círculo de Codex. También puedes ocultar una cuenta que no quieras ver o arrastrar los servicios para cambiar el orden.
- **Nueve temas** — Sistema · Claro · Oscuro · Lavanda · Menta · Sepia · Rosa · Medianoche · Bosque.
- **Ejecutar al iniciar** — se activa o desactiva en Configuración. El instalador lo deja activado.
- **22 idiomas** — sigue el idioma del sistema y puedes cambiarlo al momento en Configuración.

## Descarga / Instalación

| Tipo | Enlace |
|---|---|
| Instalador para Windows | [Descargar](https://down.kilho.net/aseul?lang=es) |
| Portátil para Windows (ZIP) | [Descargar](https://down.kilho.net/aseul?lang=es&nosetup) |
| macOS (dmg) | [Descargar](https://down.kilho.net/aseul?lang=es&mac) |

El instalador inicia Aseul en cuanto termina y activa Ejecutar al iniciar. Para la versión portátil, descomprime el ZIP y ejecuta `Aseul.exe`. En macOS, abre el dmg y arrastra Aseul a la carpeta Aplicaciones. Las pantallas y los menús de este documento corresponden a la versión de Windows.

## Uso

### Primeros pasos

1. Ejecuta Aseul. Al cabo de un momento aparece un **indicador circular** en la barra de tareas, justo a la izquierda del área de notificación (en macOS, en la barra de menús).
2. Si ya has iniciado sesión en una aplicación compatible, como **Claude Code**, **Codex** o **Antigravity** (Gemini), el uso se muestra enseguida. Si no, se abre la ventana de estado: haz clic en el botón de configuración de la barra de título, ve a **Cuenta** → **Añadir**, elige **Iniciar sesión en Claude** o **Iniciar sesión en Codex** y termina en el navegador.
3. Mira el indicador. El anillo exterior es el uso semanal y el interior, el de 5 horas. Cuanto más lleno y más cerca del rojo, menos te queda.
4. Para ver cifras exactas, **pasa el ratón** por el indicador o **haz clic** en él para abrir la ventana de estado.
5. Cierra la ventana de estado con su botón de cerrar o con **Esc**. El indicador se queda y sigue actualizándose.

### Elementos de la pantalla

**Indicador de la barra de tareas**

| Elemento | Significado |
|---|---|
| Círculos (de izquierda a derecha) | Uno por cuenta (solo servicios con sesión iniciada; el orden se cambia en la ventana de estado). Un círculo vacío si no hay nada que mostrar |
| Anillo exterior | Uso semanal (mensual en los servicios con límite mensual, como Copilot) |
| Anillo interior | Uso de 5 horas (solo en servicios con límite de 5 horas) |
| Color del anillo | 0–20 % verde, 20–40 % verde lima, 40–60 % amarillo, 60–80 % naranja, 80–100 % rojo |
| Pasar el ratón | `% de 5 horas / % semanal` por cuenta |
| Clic | Abrir la ventana de estado |
| Clic derecho | Menú (tabla siguiente) |

**Menú contextual**

| Menú | Qué hace |
|---|---|
| **Aseul** | Abre la ventana de estado — igual que hacer clic en el indicador |
| **Configuración** | Abre la ventana de configuración |
| **Creado por Kilho Oh** | Abre el sitio web |
| **Salir** | Cierra Aseul |

**Ventana de estado**

| Elemento | Significado |
|---|---|
| Botón de configuración (barra de título) | Abre Configuración |
| Nombre del servicio | Icono y nombre, seguidos del correo de la cuenta con la sesión iniciada |
| **Con margen** · **A este ritmo, límite en unos …** · **Límite alcanzado** | Previsión del límite según tu ritmo hasta ahora, para el más urgente entre el de 5 horas y el semanal |
| Esferas **5 h** · **Semanal** | El número del centro es el uso. El arco de color es lo que has usado; la aguja blanca, el tiempo transcurrido desde el reinicio. Los servicios con límite mensual muestran **Mensual** |
| **Se reinicia en …** | Tiempo que falta para que ese límite vuelva a 0 |
| Gráfico de 7 días | Una barra por día, con hoy a la derecha del todo |
| **⠿** | Aparece a la izquierda al pasar el ratón por un servicio. Arrástralo para cambiar el orden |

**Configuración**

| Pestaña | Qué puedes hacer |
|---|---|
| **General** | Tema, idioma, fondo y esquinas del indicador (Windows), ejecutar al iniciar |
| **Cuenta** | Añadir, eliminar e iniciar sesión en cuentas; mostrarlas u ocultarlas con las casillas |
| **Acerca de** | Versión, sitio web, licencias |

### Consejos para situaciones habituales

**Comprobar lo que queda antes de una tarea larga**
Pasa el ratón por el indicador para ver al instante el uso de 5 horas / semanal, como `Claude : 35% / 72%`. Si el uso semanal se acerca al tramo rojo, puedes dejar los trabajos grandes para después del reinicio.

**Saber cuándo se reinicia un límite**
Haz clic en el indicador para abrir la ventana de estado. Debajo de las esferas 5 h y Semanal verás el tiempo que falta, como **Se reinicia en 2 d 21 h**.

**Saber si llegarás hasta el reinicio**
Mira el extremo derecho de la línea del nombre en la ventana de estado. **Con margen** significa que, al ritmo actual, llegas hasta el reinicio; algo como **5 h: A este ritmo, límite en unos 48 min** significa que alcanzarás el límite más o menos entonces. También basta con mirar si el color de la esfera ha adelantado a la aguja.

**Ver qué días de esta semana usaste más**
Cada servicio de la ventana de estado tiene a la derecha un gráfico de los últimos 7 días. Hay una barra por día, con hoy a la derecha del todo. La altura de la barra es el uso semanal de ese día; la parte superior más intensa es lo que subió ese día. Pasa el ratón por una barra para ver la fecha, el uso semanal y el aumento de ese día, como `10/15(jue.) · 56% (+12%)`.

**Ver también Copilot, Grok o Cursor**
No hay que hacer nada en Aseul. Si has iniciado sesión en la aplicación en este PC, aparece sola en la siguiente comprobación. Lo mismo vale para OpenCode Go y MiniMax Code; para GitHub Copilot, inicia sesión en GitHub CLI (`gh`). En los servicios con límite mensual, el anillo exterior y la segunda esfera muestran el uso mensual.

**Ver también el uso de Gemini (Windows)**
Basta con iniciar sesión en Antigravity con tu cuenta de Google. En la siguiente comprobación se añade un círculo de Gemini al indicador y una sección de Gemini a la ventana de estado. Si tu cuenta no tiene límite de 5 horas, solo se dibuja el anillo exterior (semanal) y la información emergente muestra `-` en el lugar de las 5 horas, como `Gemini : - / 5%`.

**Usar solo la aplicación o la web de Claude, o ChatGPT**
No hace falta instalar Claude Code ni Codex. Clic derecho en el indicador → **Configuración** → **Cuenta** → **Añadir** y elige **Iniciar sesión en Claude** o **Iniciar sesión en Codex**; se abre el navegador. Al terminar de iniciar sesión aparece tu uso.

**Usar a la vez una cuenta de trabajo y una personal**
En Configuración, ve a **Cuenta** → **Añadir** e inicia sesión otra vez con otra cuenta de Claude o Codex. Cada cuenta tiene su círculo en el indicador y su sección en la ventana de estado. La información emergente añade el correo, como `Claude (kim@example.com) : 35% / 72%`, para que las distingas.

**Usar un solo servicio**
No hay nada que configurar. Solo los servicios con sesión iniciada tienen un círculo en el indicador y una sección en la ventana de estado.

**Ocultar una cuenta que no quieres ver**
En **Cuenta**, en Configuración, desmarca la casilla de esa cuenta. Desaparece del indicador, de la información emergente y de la ventana de estado. La sesión se conserva, así que al volver a marcarla reaparece enseguida.

**Poner primero el servicio que más consultas**
En la ventana de estado, pasa el ratón por un servicio, agarra **⠿** a la izquierda y arrástralo arriba o abajo. Los círculos del indicador y la información emergente siguen el mismo orden, que se mantiene la próxima vez que abras Aseul.

**Comprobar de qué cuenta es el uso**
En la ventana de estado, junto al nombre del servicio, se ve el correo de la cuenta con la sesión iniciada. En **Cuenta**, en Configuración, una tabla reúne el correo y el estado de conexión de todas las cuentas.

**Usar una barra de tareas clara**
Detrás del indicador aparece un panel LED negro para que los colores de los anillos se vean bien. Cambia a oscuro y el panel desaparece, dejando solo los anillos. Los cambios de tema se aplican al instante.

**Igualar el indicador al color de la barra de tareas (Windows)**
En **General**, en Configuración, elige **Elegir color...** en **Fondo del indicador** y escoge el color que quieras. Con **Ninguno** solo se ven los anillos. Activa **Esquinas redondeadas del indicador** para redondear las esquinas del fondo.

**Cambiar los colores de la ventana de estado**
Elige uno en **Tema**, en la pestaña **General** de Configuración. La ventana de estado y la de configuración cambian al momento.

**Usar dos monitores (Windows)**
Si el segundo monitor tiene barra de tareas, el indicador también aparece allí. Haz clic en el indicador más cercano y la ventana de estado se abre en ese monitor.

**Cambiar el tamaño de la barra de tareas**
Cuando cambia la altura de la barra de tareas, por ejemplo con botones pequeños o una barra de dos filas, el indicador se vuelve a dibujar al momento para ajustarse. Los círculos tienen el tamaño de un icono de la bandeja, así que se ven nítidos en monitores de alta resolución.

**Mostrar el indicador cada vez que se enciende el PC**
Activa **Ejecutar al iniciar** en la pestaña **General** de Configuración. El instalador ya lo deja activado.

**Después de volver a iniciar sesión en Claude Code, Codex o Antigravity**
No hay que hacer nada en Aseul. La siguiente comprobación recoge los nuevos valores y el indicador continúa. Mientras tanto, la ventana de estado muestra atenuados los últimos valores recibidos.

**Ejecutar Aseul antes de iniciar sesión**
Se abre la ventana de estado con "No hay ninguna IA con sesión iniciada. Añada una cuenta en Configuración." y el indicador muestra un círculo vacío. Inicia sesión desde **Cuenta**, en Configuración, y listo. Para hacerlo más tarde, cierra la ventana de estado y haz clic en el círculo vacío para volver a abrirla.

**Volver a encontrar la ventana de estado**
La ventana de estado no añade su propio botón a la barra de tareas. Al hacer clic en el indicador se abre la primera vez en el centro del monitor donde está el indicador y, después, donde la dejaste por última vez, o pasa al frente si ya estaba abierta. Ejecutar Aseul una segunda vez también abre la ventana de estado en lugar de iniciar otra copia.

**Usar Aseul en macOS**
Haz clic en el indicador de la barra de menús para abrir la ventana de estado justo debajo, y haz clic fuera para cerrarla. Con el clic derecho aparece el mismo menú que en Windows.

**Cerrar Aseul por completo**
Clic derecho en el indicador → **Salir**. Cerrar solo la ventana de estado no cierra el programa; el indicador se queda.

## Configuración

Clic derecho en el indicador → **Configuración**, o haz clic en el botón de configuración de la barra de título de la ventana de estado. Los cambios se aplican al momento.

| Elemento | Opciones | Valor inicial |
|---|---|---|
| Tema | Sistema, Claro, Oscuro, Lavanda, Menta, Sepia, Rosa, Medianoche, Bosque | Oscuro |
| Idioma | Sistema, 22 idiomas | Sistema |
| Fondo del indicador (Windows) | Automático (según el tema de la barra de tareas), Ninguno, Elegir color | Automático |
| Esquinas redondeadas del indicador (Windows) | Activado, desactivado | Desactivado |
| Ejecutar al iniciar | Activado, desactivado | Activado con el instalador; si no, desactivado |
| Cuentas | Añadir, eliminar, mostrar u ocultar | Todas las cuentas con sesión iniciada |

El orden de las cuentas se cambia arrastrándolas en la ventana de estado. El tamaño del indicador se ajusta solo al de los iconos de la bandeja.

## Requisitos

- Windows 10 · Windows 11 (64 bits)
- macOS 13 o posterior (Apple Silicon · Intel)
- Tener la sesión iniciada en al menos una de las IA compatibles.
  - Claude: inicia sesión con tu cuenta de Claude en Aseul, o en Claude Code
  - Codex: inicia sesión con tu cuenta de ChatGPT en Aseul, o en Codex con una cuenta de ChatGPT (el inicio de sesión con clave de API no tiene datos de uso, así que no se muestra)
  - Gemini (Windows): Antigravity instalado y con sesión iniciada con una cuenta de Google
  - GitHub Copilot: sesión iniciada en GitHub CLI (`gh`)
  - Grok · Cursor · OpenCode Go · MiniMax Code: sesión iniciada en la aplicación
- Se necesita conexión a Internet para obtener el uso.
- No se necesita ningún runtime adicional. El instalador usa permisos de administrador solo durante la instalación.

## Actualizaciones

Aseul **no** se actualiza solo. Al iniciarse comprueba si hay una versión nueva y muestra un aviso; al pulsar **Sí** se abre la página de descarga y el programa se cierra. Las nuevas versiones se publican manualmente tras una verificación interna y se anuncian en la [página de Aseul](https://kilho.net/aseul). Consulte el [aviso sobre la política de actualizaciones](https://en.kilho.net/archives/notice/2940).

## Licencia

Aseul es **freeware**. Puede usarse en cualquier lugar —en la oficina, en casa, en organismos públicos o en la escuela— de forma gratuita y sin restricciones, y puede redistribuirse libremente.

## Enlaces

- Sitio web: <https://kilho.net/aseul>
- Foro: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
