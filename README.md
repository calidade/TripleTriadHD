<p align="center"><strong>Español</strong>　·　<a href="README.en.md"><strong>English</strong></a>　·　<a href="#idioma">Cambiar el idioma</a></p>

<p align="center">
  <img src="docs/capturas/lanzamiento-125.png" width="100%" alt="Triple Triad HD · Ya disponible / Now available · Android · Windows · iOS · Steam Deck">
</p>

<p align="center"><strong>Triple Triad HD · 1.2.5</strong><br>
Cinco cartas en la mano, nueve casillas y una última jugada que puede darle la vuelta a la partida.</p>

<p align="center">
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Android.apk"><img src="docs/botones/android.svg" width="23%" alt="Descargar Android · APK · 39,6 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Windows-x64.exe"><img src="docs/botones/windows.svg" width="23%" alt="Descargar Windows x64 · EXE · 78,2 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa"><img src="docs/botones/ios.svg" width="23%" alt="Descargar iOS · IPA · 39,5 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-SteamDeck.zip"><img src="docs/botones/deck.svg" width="23%" alt="Descargar Steam Deck · ZIP · 87,1 MB"></a>

</p>

<p align="center">
  <a href="https://paypal.me/ESPCalidade"><img src="docs/botones/paypal.svg" width="350" alt="Apoya el desarrollo · PayPal · ESPCalidade"></a><br>
  <em>Si Triple Triad HD te ha regalado buenos ratos, tu donación me ayuda a seguir preparando la próxima actualización.</em>
</p>

<p align="center">
  <a href="docs/manuales/Manual-Android.pdf">Manual de Android</a> ·
  <a href="docs/manuales/Manual-Windows.pdf">Manual de Windows</a> ·
  <a href="docs/manuales/Manual-iOS.pdf">Manual de iOS</a> ·
  <a href="docs/manuales/Manual-SteamDeck.pdf">Manual de Steam Deck</a> ·
  <a href="https://github.com/calidade/TripleTriadHD/releases">Todas las descargas</a>
</p>

<p align="center">
  <strong>iPhone y iPad</strong> · El IPA se instala con firma personal.<br>
  Con una cuenta gratuita de Apple hay que renovar la firma cada <strong>7 días</strong>.<br>
  <a href="docs/ios.md">Cómo instalar y renovar</a> · <a href="https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md">Compartir una prueba o proponer otra forma de instalación</a>
</p>

> [!TIP]
> **Bluetooth con iPhone o iPad ya viene integrado.** En el dispositivo Apple, abre **Versus local → Bluetooth → Crear sala Bluetooth**. En Android 12+, Windows o Steam Deck, elige **Versus local → Unirme a iOS · Bluetooth LE → Buscar salas**. Selecciona la sala y escribe el código de seis cifras. [Guía con capturas](docs/ios.md#bluetooth-con-iphone-o-ipad).

Juego de cartas en español e inglés inspirado en el minijuego de **Final Fantasy VIII**. Puedes practicar con las 110 cartas, empezar una colección desde cero en Historia o retar a otra persona desde el móvil o el PC. Los modos individuales funcionan sin conexión.

**Proyecto fan de @Calidade_ESP** · Uso personal y sin ánimo de lucro · Sin vinculación con Square Enix.

[Descargas y guardado](#antes-de-actualizar) · [Instalación](#instalación) · [Steam Deck](#steam-deck) · [iOS](#ios-y-ipados) · [Primera partida](#primera-partida) · [Reglas](#reglas) · [Historia](#historia) · [Versus](#versus) · [Guardado](#guardado) · [Ayuda](#ayuda)

## Novedades de la 1.2.5

- **Bluetooth LE integrado.** Antes, jugar con iPhone desde Android o Windows requería un complemento con su propia partida. Ahora puedes usar la misma colección y los mismos mazos sin cambiar de aplicación. Se mantienen el QR, la dirección manual, Tailscale y el Bluetooth clásico entre Android.
- **Con un iPhone o iPad**, el dispositivo Apple crea la sala Bluetooth. En Android 12+, Windows con Chrome o Edge, o Steam Deck, abre **Versus local → Unirme a iOS · Bluetooth LE → Buscar salas**. Elige la sala e introduce las seis cifras. En iOS sigue siendo necesaria la firma personal.
- **Steam Deck.** El lanzador de Windows fallaba al iniciar el servidor con Proton. Extrae el ZIP en modo Escritorio y ejecuta **Jugar.sh** desde la carpeta completa. Usa un navegador y el servidor Linux incluido. Funciona con el puerto 8080 ocupado. Pruebas en Linux virtualizado y con Bluetooth simulado. Falta la comprobación en una Deck física y con un iPhone real.
- **Historia.** Estadísticas solo muestra resultados posibles, desde 6–4 hasta 9–1. Se conserva el historial y el premio de 100 giles por ganar 9–1.

### Antes de actualizar

1. Abre **Ajustes → Exportar partida** en la versión antigua. Si usabas **TTHD · iOS BLE** o el **HTML de invitado**, abre también el complemento original de la 1.2.4 y exporta su partida antes de quitarlo. Para el HTML usa el navegador, el perfil y la ubicación del archivo originales. Guarda los archivos JSON por separado.
2. Actualiza la aplicación principal sin desinstalar. En Windows conserva el navegador y el perfil. En iOS firma con la misma cuenta e identificador.
3. Para trasladar otro progreso, usa **Ajustes → Importar partida**, revisa el resumen y confirma. **La importación sustituye los datos y no combina partidas.**
4. Comprueba las cartas, los giles y los mazos de Historia antes de retirar el complemento antiguo. Guarda ambas copias.

**Actualizaciones desde la 1.2.3** · Al abrir el menú, el juego compara tu versión con las publicaciones públicas de GitHub. Si hay una más reciente para tu plataforma, pulsa **Actualización disponible**. También puedes ir a **Ajustes → Buscar actualizaciones**. Si estás al día, verás «No hay actualizaciones disponibles». Si falla la consulta, puedes volver a intentarlo y seguir jugando sin conexión.

En GitHub elige el archivo en **Assets** y descárgalo manualmente. El juego no pide credenciales ni instala nada. La consulta solo solicita la lista de versiones, sin enviar partidas ni mazos.

## Idioma

**Español e inglés** · Abre el engranaje de **Ajustes → Idioma** y elige **Español** o **English**. Puedes cambiar en mitad de una partida desde **Pausa → Ajustes** o **Menú → Ajustes** en Versus. También está en **Historia → Configuración**.

| [![Selector con Español activo](docs/capturas/settings-es.jpg)](docs/capturas/settings-es.jpg) | [![El mismo menú en inglés, con English activo](docs/capturas/settings-en.jpg)](docs/capturas/settings-en.jpg) |
| :---: | :---: |
| **Ajustes → Idioma** | **Settings → Language** |

- El cambio es inmediato. Conservas la carta seleccionada, el tablero y el turno. Abrir el menú en Versus no detiene la partida.
- Cada jugador puede usar su propio idioma. Se recuerda en el dispositivo o perfil del navegador.
- Busca cualquiera de las 110 cartas por su nombre en ambos idiomas. Por ejemplo, **Rubí** y **Carbuncle** encuentran la misma carta.
- Los menús, las reglas, Historia, las recomendaciones de Mog y los avisos de conexión cambian de idioma. Tus mazos conservan sus nombres.

[Ver todos los cambios](CAMBIOS.md) · [Descargas 1.2.5](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.5)

## Instalación

| Plataforma | Necesitas | El paquete incluye |
| --- | --- | --- |
| **Android** | Android 8 o posterior y Android System WebView actualizado | Juego completo, música, efectos, lector QR y servidor para dos móviles. |
| **Windows** | Windows x64, navegador actualizado como Edge o Chrome y el puerto local `8080` disponible | Asistente, lanzador y servidor local con Node.js incluido. |
| **[iPhone y iPad](docs/ios.md)** | iOS o iPadOS 16 o posterior y firma personal | Instala el IPA con tu cuenta de Apple. |
| **[Steam Deck](#steam-deck)** | SteamOS en modo Escritorio y un navegador | ZIP para Linux x86-64 con servidor incluido. |

Elige **APK** para Android, **EXE** para Windows, **IPA** para iOS o **ZIP de Steam Deck** para Linux. Los archivos automáticos *Source code* solo contienen la documentación del repositorio.

[Comprueba la huella SHA-256 de tu descarga](docs/SHA256SUMS.txt). En iOS hazlo antes de firmar.

### Android

1. Abre el APK desde **Archivos**. Si Android lo pide, revisa el origen de la descarga antes de [autorizar la instalación desde esa aplicación](https://support.google.com/android/answer/9457058?hl=es). Puedes retirar el permiso después.
2. Pulsa **Instalar** o **Actualizar**. Si ya juegas a Historia, **actualiza sobre la instalación anterior** para conservar el progreso.
3. Abre **Triple Triad HD**. La cámara se utiliza al escanear un QR. Para Bluetooth, Android 12 o posterior puede pedir permiso de [Dispositivos cercanos](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions?hl=es-419).

### Windows

1. Si el juego ya está abierto, pulsa **Cerrar servidor** antes de actualizar. Ejecuta el EXE. El asistente instala el juego para tu usuario y crea accesos en el escritorio y en Inicio.
2. Abre **Triple Triad HD**. El lanzador inicia el servidor del PC y abre `http://127.0.0.1:8080/` en tu navegador. **Deja abierta la ventana del servidor** mientras juegas.
3. Si cierras la pestaña, pulsa **Abrir el juego**. Cuando termines, pulsa **Cerrar servidor**. No hace falta instalar Node.js aparte.

> [!IMPORTANT]
> **¿Windows muestra «Windows protegió su PC» o «Editor desconocido»?** El instalador 1.2.5 carece de firma digital de editor. [Microsoft Defender SmartScreen](https://learn.microsoft.com/es-es/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) puede avisar si una descarga tiene poca reputación. Comprueba el origen y la huella del archivo antes de decidir si continúas. Mantén activas las protecciones. Si el antivirus detecta una amenaza concreta o la huella difiere, detén la instalación.

<details>
<summary><strong>Cómo comprobar el instalador con PowerShell</strong></summary>

Abre PowerShell en la carpeta de la descarga y ejecuta la línea correspondiente al archivo que quieras comprobar.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.5-Windows-x64.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.5-Android.apk'
```

Compara la columna **Hash** con la línea del mismo archivo en [SHA256SUMS.txt](docs/SHA256SUMS.txt). Mayúsculas y minúsculas son equivalentes. La coincidencia confirma que tienes los mismos bytes que la copia de referencia. [Ayuda de Get-FileHash](https://learn.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.5).

</details>

### iOS y iPadOS

**[Triple Triad HD para iPhone y iPad](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.5)** se distribuye con el resto de plataformas. La instalación fuera de la App Store sigue necesitando firma.

1. Descarga el [IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) y sigue la [guía de instalación desde Windows](docs/ios.md). Necesitas firmar el archivo para tu dispositivo.
2. Con una [cuenta gratuita de Apple](https://developer.apple.com/help/account/basics/about-your-developer-account) el perfil caduca a los **7 días**. Renueva con la misma cuenta y el mismo identificador de aplicación. Desinstalar puede borrar tu partida.
3. Si consigues jugar, encuentras un error o conoces otra forma de instalar el juego, [cuéntalo en GitHub Issues](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md). Indica el modelo, la versión del sistema y los pasos que has probado.

### Steam Deck

1. En **modo Escritorio**, instala Chrome o Firefox desde Discover si hace falta y descarga el [ZIP para Steam Deck](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-SteamDeck.zip). Extrae la carpeta completa en tu carpeta personal.
2. En Dolphin, abre **Propiedades → Permisos** de `Jugar.sh`, permite su ejecución y elige **Ejecutar**. También puedes abrir una terminal en la carpeta y escribir `bash Jugar.sh`. Si el navegador no se abre, visita la dirección que aparece en la terminal.
3. Juega con la pantalla táctil o el panel táctil como ratón. Si lo añades a Steam como juego externo, selecciona `Jugar.sh` y deja Proton desactivado. Cierra la pestaña al terminar. El servidor se detiene después de tres minutos sin contacto.
4. Para actualizar, conserva el navegador y el perfil. El puerto local habitual es `18925`. Si la dirección cambia, vuelve a la anterior para exportar tu partida.

[Manual de Steam Deck](docs/manuales/Manual-SteamDeck.pdf) · Pruebas de arranque en Linux virtualizado con el puerto 8080 ocupado, interfaz a 1280 × 800 y Bluetooth simulado. Falta comprobar SteamOS y el enlace con un iPhone en una Deck física.

![Versus local en el paquete de Steam Deck](docs/capturas/deck-es.jpg)

## Primera partida

Entra en **Jugar contra la CPU**, elige un mazo y prueba **Fácil** con **Abierto** activado. Así verás las dos manos. Para practicar sin modificadores, deja desactivadas las demás reglas.

![Partida con dos manos a los lados del tablero y símbolos elementales sobre las casillas](docs/capturas/tablero.jpg)

1. Elige una de tus cinco cartas azules y colócala en una casilla libre. Cada lado tiene un valor del **1 al 9** o una **A**, que vale **10**.
2. Compara los lados que se tocan. Si colocas un **8** frente al **6** de una carta rosa, la capturas y pasa a ser azul. Puedes capturar en varias direcciones a la vez.
3. Cuando se llenan las nueve casillas, cuenta también la décima carta que queda en la mano. Con seis o más cartas de tu color, ganas.

**En el móvil** puedes tocar la carta y la casilla o arrastrar. **En el PC** también puedes elegir con las teclas **1–5**, mover el cursor con las flechas y confirmar con **Intro**. **Esc** cancela la selección o abre la pausa.

### Tus cartas y tus mazos

| [![Editor de mazos con cinco cartas seleccionadas y catálogo completo](docs/capturas/mazos.jpg)](docs/capturas/mazos.jpg) | [![Preparación de una partida con dificultad y reglas](docs/capturas/reglas.jpg)](docs/capturas/reglas.jpg) |
| :---: | :---: |
| **Mis mazos** · Busca por nombre, nivel o elemento. | **Preparar partida** · Elige dificultad y reglas. |

En el modo libre y en Versus sin intercambio tienes las **110 cartas** desde el principio. Guarda **tres mazos** de cinco cartas distintas o prepara una mano para un solo duelo. En **Ajustes** puedes regular música y efectos por separado, acelerar las animaciones y alternar entre las ilustraciones HD y las originales de *Triple Triad Gold*.

## Reglas

| Regla | Cómo cambia la partida |
| --- | --- |
| **Abierto** | Los dos jugadores ven la mano del rival. |
| **Igual** | Si al colocar una carta igualas dos o más lados enfrentados, capturas las rivales que coinciden. Una carta tuya puede completar la coincidencia. |
| **Suma** | Si dos o más parejas de lados enfrentados suman lo mismo, giras las rivales de ese grupo. Por ejemplo, 3 + 4 y 2 + 5 suman 7. |
| **Pared** | Los bordes exteriores valen A para completar una coincidencia de Igual. Al activar Pared se activa Igual. |
| **Cadena** | Tras Igual o Suma, las cartas capturadas pueden girar otras por superioridad. Se aplica automáticamente. |
| **Elemental** | Una carta del mismo elemento que la casilla suma 1 en los cuatro lados. Si difiere o carece de elemento, resta 1. Igual y Suma usan los valores impresos. |
| **Mano mezclada** | Recibes cinco cartas al azar y tus mazos guardados se conservan. En Historia solo te pueden tocar cartas de tu colección. |
| **Hasta la muerte** | Si empatas, cada jugador se queda con las cinco cartas de su color para la siguiente ronda. Se repite hasta que alguien gane. |

## Historia

Empiezas con **10 cartas básicas**, tres mazos y **0 giles**. Juega para conseguir cartas y reúne las 110 del álbum. Hay **13 hitos**, estadísticas de victorias y rachas, y un historial de compras e intercambios.

| [![Pantalla de Historia con los primeros pasos de la aventura](docs/capturas/historia.jpg)](docs/capturas/historia.jpg) | [![Mog recomienda una carta del Bazar](docs/capturas/bazar.jpg)](docs/capturas/bazar.jpg) |
| :---: | :---: |
| **Tu trayectoria** · Colección, mazos e hitos. | **Bazar Moguri** · Compara cartas y consulta a Mog. |

Elige **Fácil**, **Normal** o **Experta**. A medida que mejoras tu mano y tu colección, la CPU usa cartas más fuertes dentro de la dificultad elegida. Cambiar la dificultad o las reglas no modifica los giles de la recompensa.

### Premios y Bazar Moguri

| Resultado | Giles |
| --- | ---: |
| Victoria 6–4, 7–3 u 8–2 | **50** |
| Victoria 9–1 | **100** |
| Empate 5–5 | **25** |
| Derrota | **0** |

En una partida normal, **9–1 es el máximo**. Una carta queda en la mano de quien juega en segundo lugar y la última carta colocada ya no puede ser capturada.

| Tipo de carta | Niveles | Precio |
| --- | :---: | ---: |
| Básica | 1–3 | **100 giles** |
| Media | 4–7 | **300 giles** |
| Especial · Invocaciones y personajes | 8–10 | **600 giles** |

Con dos victorias normales ya puedes comprar una básica. En el Bazar puedes consultar sus cuatro valores y su elemento, filtrar por precio o categoría y pedir consejo a Mog sobre los puntos débiles de tu mazo.

### Qué cartas te llevas

La regla de intercambio se elige antes del duelo. Perder cuesta **0 giles**, pero las cartas que arriesgas dependen de esa elección.

| Intercambio | Resultado |
| --- | --- |
| **Sin intercambio** | Mantienes tu colección y cobras los giles del resultado. |
| **Una** | El ganador elige una carta rival que le falte. |
| **Diferencia** | El ganador elige tantas cartas como puntos de ventaja, hasta cinco y según las disponibles. Un 6–4 permite elegir dos. |
| **Directa** | Te quedas con las cartas de tu color al final del duelo, incluso si hay empate. Puedes ganar y perder cartas a la vez. |
| **Todas** | El ganador recibe las cinco cartas originales del rival, incluida la que pueda permanecer en su mano. Si pierdes, arriesgas tus cinco cartas. |

La CPU puede llevar cartas que ya tengas en el álbum. **Cada carta se colecciona una sola vez.** En [este ejemplo de Todas](docs/capturas/todas.jpg), ganas 7–3 y recibes 50 giles. De las cinco cartas rivales, dos ya estaban en tu colección y tres se incorporan al álbum.

| [![Victoria 9–1 y elección de una carta como recompensa](docs/capturas/victoria.jpg)](docs/capturas/victoria.jpg) | [![Resumen de giles, victorias, colección e historial](docs/capturas/estadisticas.jpg)](docs/capturas/estadisticas.jpg) |
| :---: | :---: |
| **Botín de batalla** · Elige tu recompensa. | **Estadísticas** · Sigue tus avances. |

Si pierdes una carta, se retira de todos los mazos que la usaban. Cubre los huecos antes del próximo duelo. Si te quedan menos de cinco, Mog te entrega las básicas necesarias para seguir jugando.

## Versus

Para jugar con un iPhone o iPad, consulta [Versus en iOS](docs/ios.md#versus).

**Dos jugadores, dos pantallas.** El anfitrión elige las reglas. Cuando aparezcáis en línea, preparad vuestras manos y pulsad **Estoy listo** en ambos dispositivos. Cada jugador ve sus cartas en azul y las del rival en rosa. Al terminar podéis pedir una revancha.

| Conexión | Dispositivos | Quién crea la sala |
| --- | --- | --- |
| [Red local](#red-local) | Android, iOS, Windows o Steam Deck en el mismo router | Windows o Steam Deck si participan. Entre móviles, cualquiera de los dos. |
| [Bluetooth clásico](#bluetooth) | Dos Android vinculados y cercanos con la APK habitual | Cualquiera de los dos móviles. |
| [Bluetooth LE](docs/ios.md#bluetooth-con-iphone-o-ipad) | iPhone o iPad con otro dispositivo Apple, Android 12+, Windows o Steam Deck con Bluetooth LE | El iPhone o iPad crea la sala. El rival se une desde el juego. |
| [Tailscale](#tailscale) | Dos dispositivos con Internet, conectados a la misma red Tailscale (tailnet) y con acceso mutuo | Si hay un PC, uno de los PC. Entre móviles, cualquiera de los dos. |

### Red local

| [![Sala del ordenador con QR de ejemplo y reglas de partida](docs/capturas/sala.jpg)](docs/capturas/sala.jpg) | [![La misma partida de Bluetooth desde la perspectiva de cada jugador](docs/capturas/bluetooth.jpg)](docs/capturas/bluetooth.jpg) |
| :---: | :---: |
| **Sala de Windows** · El QR de la imagen es de ejemplo. | **Dos Android** · Cada jugador ve su mano en azul. |

**Desde Windows o Steam Deck.** Conecta ambos equipos al mismo router. Abre **Versus local → Crear sala · Wi-Fi o Tailscale** desde el juego. El invitado escanea el QR con el móvil o escribe la dirección, el puerto y las seis cifras.

**Entre dos Android.** En el primero, entra en **Versus local → Crear sala**. En el segundo, usa **Escanear QR** dentro del juego o **Escribir dirección y código**. Mantened la aplicación abierta en ambos móviles.

Las salas locales utilizan HTTP. Jugad en una red privada de confianza y compartid la invitación solo con vuestro rival. No hace falta abrir puertos en el router.

### Bluetooth

**Con un iPhone o iPad**

1. En iOS, abre **Versus local → Bluetooth · Sin wifi → Crear sala Bluetooth**. Mantén la aplicación abierta.
2. En Android 12+, Windows o Steam Deck, abre **Versus local → Unirme a iOS · Bluetooth LE → Buscar salas**. En Windows usa el servidor local con Chrome o Edge. En otro iPhone o iPad elige **Bluetooth → Buscar salas**.
3. Selecciona la sala del rival, introduce el código de seis cifras que muestra el dispositivo Apple y pulsa **Unirse a la sala**. Elegid vuestros mazos y pulsad **Estoy listo** en ambas pantallas.

[Guía ilustrada y solución de problemas](docs/ios.md#bluetooth-con-iphone-o-ipad) · [Comunicar el resultado](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)

**Entre dos Android · Versión estable**

Usad la APK habitual, sin wifi ni datos.

1. Activad Bluetooth y vinculad los dos dispositivos desde los ajustes de Android.
2. En ambos móviles, entrad en **Versus local → Bluetooth · Sin wifi**. Conceded el permiso de **Dispositivos cercanos** si se solicita.
3. En el primero, pulsad **Crear sala Bluetooth**. En el segundo, seleccionad al anfitrión y escribid el código de seis cifras de la sala. El código de vinculación de Android es distinto.
4. Pulsad **Unirse a la sala** en el segundo móvil. Mantened los dispositivos cerca y el juego en primer plano.

### Tailscale

Para jugar desde redes distintas, [instalad Tailscale](https://tailscale.com/download) en todos los dispositivos que vayan a participar.

> [!IMPORTANT]
> **Todos los jugadores deben estar conectados a la misma red privada de Tailscale (tailnet)** y tener permiso para comunicarse. No basta con que cada uno tenga la VPN conectada si pertenece a una red distinta.
>
> Si estás usando varios dispositivos propios, puedes iniciar sesión con la misma cuenta en todos ellos. Si vais a jugar entre amigos, uno crea la red e [invita al resto desde Users → Invite external users](https://tailscale.com/docs/features/sharing/how-to/invite-any-user). Cada persona acepta la invitación e inicia sesión con su propia cuenta en esa misma red. No compartáis contraseñas; limitad el acceso a los dispositivos necesarios para jugar.

Antes de crear una sala, comprobad que el anfitrión y el invitado aparecen en la misma red y que sus dispositivos pueden comunicarse mediante su dirección IP de Tailscale.

1. **Conectad Tailscale antes de abrir el juego.** Comprobad que los dos dispositivos aparecen conectados a la misma tailnet.
2. **En Windows o Steam Deck**, pulsa **Versus local → Crear sala · Wi-Fi o Tailscale** y elige la dirección Tailscale de la sala. En un móvil, usa **A distancia · Tailscale → Crear sala**.
3. **El anfitrión comparte en privado** la dirección con el puerto y las seis cifras de la sala.
4. **El invitado en Android** pulsa **A distancia · Tailscale → Unirme con dirección y código**. Si la sala se creó en un PC, el invitado también puede abrir la dirección en su navegador y escribir el código.

> [!TIP]
> **¿Solo ves la IP de la wifi en Windows?** El selector junto al QR aparece cuando el servidor detecta varias direcciones. Pulsa **Cerrar servidor**, conecta Tailscale y vuelve a abrir el acceso directo. Si Tailscale es la única red detectada, la dirección se muestra directamente. Recargar la pestaña por sí sola no vuelve a detectar los adaptadores.

El juego usa la dirección IPv4 de Tailscale. En una prueba aislada con dos nodos se completaron los nueve turnos, la reconexión y la revancha. Sigue pendiente la prueba entre dos teléfonos físicos conectados desde redes distintas.

## Guardado

Historia guarda los cambios confirmados automáticamente. También puedes pulsar **Guardar** junto al punto de guardado y consultar la hora en **Configuración**. Si sales con una recompensa pendiente, al volver a Historia podrás recogerla. Los turnos a medio jugar y los cambios de mazo sin confirmar no se guardan.

- **En Windows**, usa el mismo navegador y perfil y entra desde el acceso directo. La partida está asociada a `http://127.0.0.1:8080/`. El archivo HTML independiente y otros navegadores tienen sus propios datos.
- **En Android**, actualiza la aplicación sin desinstalarla ni borrar sus datos. La actualización conserva las compras, la colección y los mazos.
- **En iPhone y iPad**, exporta una copia antes de renovar la firma y conserva la aplicación instalada.
- **En todas las plataformas**, el progreso es local. Evita la navegación privada y el borrado de datos si quieres conservarlo.

### ¿Puedo trasladar mi partida a otro dispositivo?

Sí. En el menú principal abre **Ajustes → Exportar partida** y traslada el archivo JSON. Guarda antes una copia del progreso del dispositivo de destino. Pulsa **Importar partida**, revisa el resumen y confirma. La importación sustituye los datos sin fusionarlos. Si el archivo no supera la validación, se conserva tu partida.

Las cuatro plataformas comparten el formato de cartas, giles, mazos, estadísticas, historiales, hitos y progreso de Historia. [Cómo recuperar la partida del complemento antiguo](#antes-de-actualizar).

**Para salir de un duelo**, elige **Pausa → Abandonar partida → Salir**. En Historia, abandonar no concede giles ni intercambia cartas.

<details>
<summary><strong>Reiniciar Historia desde cero</strong></summary>

Recoge primero el botín pendiente. Entra en **Historia → Configuración → Reiniciar Historia → Continuar**. Escribe **BORRAR** en mayúsculas y confirma con **Borrar y empezar de cero**. En inglés escribe **DELETE** y pulsa **Delete and start over**.

**Es irreversible.** Se borran la colección de Historia, los giles, los mazos de la aventura, los hitos, las estadísticas y el historial. Vuelves a tener diez cartas básicas, tres mazos iniciales y cero giles. Los ajustes generales y los mazos del modo libre y de Versus se conservan.

</details>

## Ayuda

**¿Estás usando iOS?** Consulta la [guía de firma y renovación](docs/ios.md#renovar-la-firma) o [abre una incidencia sobre iOS](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md).

<details>
<summary><strong>Windows indica que el puerto 8080 está ocupado o no abre el juego</strong></summary>

Comprueba si ya tienes una ventana de Triple Triad HD abierta. Pulsa **Abrir el juego** en esa ventana. Si quieres reiniciar, pulsa **Cerrar servidor** y abre un solo acceso directo. Si otra aplicación que conoces ocupa el puerto, ciérrala antes de iniciar el juego. Si el servidor sigue activo y falla el navegador, abre `http://127.0.0.1:8080/` en Edge o Chrome.

Si aparece **«No se pudo iniciar el juego»**, cierra el lanzador y vuelve a ejecutar el instalador de Windows x64. El servidor viene incluido. Revisa también el [aviso de instalación](#windows).

</details>

<details>
<summary><strong>El móvil no entra en la sala del PC o el QR no funciona</strong></summary>

Comprueba que el servidor sigue abierto y que los dos dispositivos están en la misma red. Evita las redes de invitados que aíslan los equipos. Si Windows solicita permiso para la red, limita el acceso a tu red privada de confianza. Usa la dirección que aparece junto al QR y el código de la sala actual. En el móvil, la dirección `127.0.0.1` apunta al propio teléfono.

Si cambiaste de red, cierra el servidor y abre el juego de nuevo. Si el anfitrión es otro Android, usa el lector QR de la APK.

</details>

<details>
<summary><strong>Android muestra «Página web no disponible» o no permite actualizar</strong></summary>

Si el error menciona `appassets.androidplatform.net/index.html`, instala la APK 1.2.5 sobre la versión antigua y comprueba que Android System WebView está actualizado. El juego incluye los recursos para jugar sin conexión. Si Android rechaza la actualización, comprueba el origen y la versión de la APK antes de borrar nada. Desinstalar puede eliminar tu aventura.

</details>

<details>
<summary><strong>Falta el botón Bluetooth o está desactivado</strong></summary>

**Con iPhone o iPad**, usa el juego actualizado. En Android necesitas Android 12 o superior para unirte por Bluetooth LE. En Windows abre la dirección local del lanzador en Chrome o Edge. En Deck activa Bluetooth antes de buscar. [Pasos y permisos](docs/ios.md#bluetooth-con-iphone-o-ipad).

**Entre dos Android**, abre la aplicación habitual en ambos móviles. Comprueba que ambos móviles tienen la versión 1.2.5 y Bluetooth activo. Revisa **Ajustes → Aplicaciones → Triple Triad HD → Permisos → Dispositivos cercanos** si tu versión de Android lo solicita. Al volver al juego se actualiza el estado. Si falta el rival, verifica la vinculación y pulsa **Actualizar**.

</details>

<details>
<summary><strong>Tailscale está activo y la invitación no conecta</strong></summary>

Comprueba que la dirección y el puerto son los que muestra la sala, que ambos jugadores han seleccionado la misma tailnet y tienen acceso entre sí, y que la VPN incluye el juego. En Android revisa que Triple Triad HD no esté excluido de Tailscale. Si cambió la dirección del anfitrión, crea otra sala y comparte los datos nuevos en privado.

</details>

---

## Créditos y aviso legal

**Triple Triad HD** es un proyecto independiente de aficionados creado por **@Calidade_ESP** para uso personal y sin fines comerciales. Está inspirado en *Triple Triad*, el juego de cartas de *Final Fantasy VIII*. Parte de las ilustraciones clásicas, la música y los efectos proceden de *Triple Triad Gold*.

**Square Enix no ha desarrollado, publicado, patrocinado ni aprobado este proyecto.** No existe afiliación con Square Enix. *Final Fantasy VIII*, sus personajes, diseños, música, nombres y marcas pertenecen a sus respectivos titulares.

El acceso al repositorio no concede derechos de redistribución sobre los recursos de terceros.

<p align="center"><a href="#instalación">Instalación</a> · <a href="https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.5">Descargas 1.2.5</a> · <a href="docs/ios.md#bluetooth-con-iphone-o-ipad">Bluetooth con iOS</a> · <a href="#steam-deck">Steam Deck</a> · <a href="#versus">Preparar un duelo</a></p>
