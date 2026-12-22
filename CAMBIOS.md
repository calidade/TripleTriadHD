# Triple Triad HD · Cambios

[English](CHANGELOG.md) · [Inicio](README.md)

## 1.2.3 · Hitos de Historia y avisos de actualización

[Android y Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3) · [iOS y complementos Bluetooth LE](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3-ios-beta.1)

- Se ha corregido un error detectado por el usuario de pruebas en el hito «Dominio absoluto». Se ha eliminado porque exigía ganar 10–0, un marcador imposible con las reglas del tablero. Los **13 hitos** restantes se pueden completar sin reiniciar la aventura. Se conservan las cartas, los mazos y los giles.
- El menú avisa cuando GitHub publica una versión más reciente para tu plataforma. En **Ajustes → Buscar actualizaciones** puedes consultar la versión instalada y abrir la publicación para descargar el archivo manualmente.
- Se han actualizado las capturas, los manuales bilingües y los dos complementos de Bluetooth LE.

## 1.2.2 · Español e inglés

[Android y Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.2) · [iOS y complementos Bluetooth LE](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.2-ios-beta.1)

- Selector instantáneo en **Ajustes → Idioma** y en **Historia → Configuración**. La preferencia se guarda por dispositivo o perfil del navegador. Se mantiene la partida al cambiar y cada jugador de Versus puede elegir su idioma.
- Traducción de los modos de juego, reglas, ayuda, estadísticas, avisos de red, Bazar y consejos de Mog. Las 110 cartas admiten búsquedas en ambos idiomas.
- El reinicio de Historia pide **BORRAR** o **DELETE** según el idioma activo. El selector mantiene el progreso, la economía, las reglas y los nombres personalizados.
- Android incorpora los textos en inglés del escáner QR. El asistente y lanzador de Windows y las descripciones de permisos de iOS se adaptan al idioma del sistema.
- La beta de iOS conserva la corrección del cierre al iniciar. Se actualizan el IPA y ambos complementos. Pendiente de validar en un iPhone o iPad físico.
- Los tres manuales incluyen español e inglés. Se han verificado las 43 pruebas generales y el cambio de idioma en los paquetes, con los servicios móviles simulados.

## 1.2.1

### Corrección de arranque en iOS y iPadOS · 21 de diciembre de 2026

Se ha sustituido el [IPA de la 1.2.1 Beta 2](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.1-ios-beta.2) sin cambiar la versión ni el identificador. Si ya tenías una copia anterior, descarga el archivo de nuevo y vuelve a firmarlo. [Guía de instalación y verificación](docs/ios.md).

La declaración de `NSObject` usada al compilar desde Windows omitía los ocho bytes iniciales de la cabecera del objeto. La ventana y el servidor Bluetooth podían escribir sobre esa cabecera. La compilación comprueba ahora la distribución de los campos en el ejecutable antes de empaquetar el IPA.

Solo se ha sustituido el ejecutable nativo del IPA. Se mantienen los recursos del juego y los complementos. Queda pendiente comprobar el inicio y las conexiones en dispositivos Apple físicos.

### Colores al capturar cartas

El filtro que convertía el azul en rosa también afectaba a los azules de algunas criaturas. En las **110 cartas HD** la figura y el fondo se dibujan ahora por separado. Ambos jugadores ven la misma ilustración. Se mantienen las dos caras originales del modo clásico.

![Cada pareja muestra el aspecto de una carta antes y después de cambiar de dueño](docs/capturas/colores-121.png)

- **Fila superior**. Blinura mantiene el azul y Alienígena el turquesa. En Viento y Trueno, Viento tiene la oreja redondeada. Namtal-utok conserva los tonos azulados del torso y el icono de veneno. Cristalino conserva los reflejos del hielo.
- **Fila inferior**. Sirena, Rubí y Fénix mantienen los colores del pelo, la piel y las plumas. Shiva y Squall completan la comparación.

Las puntuaciones, los elementos, los intercambios, las recompensas y las partidas guardadas mantienen el formato de la versión 1.2.0.

### Descargas y actualización

- **[Android y Windows x64](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.1)**. Actualiza Android sobre la instalación que tienes. En Windows, sigue usando el mismo perfil del navegador. Consulta las [instrucciones de instalación](README.md#instalación).
- **[iOS y iPadOS · Beta 2](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.1-ios-beta.2)**. El IPA requiere firma personal. Esta versión incluye también los dos invitados Bluetooth LE actualizados para Android y Windows. [Guía de la beta](docs/ios.md).

### Comprobaciones

Se compararon las 110 cartas en Chrome y WebKit, con ambos fondos y en los modos HD y clásico. Pasaron las 43 pruebas automáticas de juego. Se verificaron también una partida con invitación por QR, la reconexión y la revancha. Las pruebas de iOS y Bluetooth LE se hicieron en entornos simulados. Falta validar la beta en un iPhone o iPad físico.

Si ves otro cambio de color, [abre una incidencia](https://github.com/calidade/TripleTriadHD/issues/new) con el nombre de la carta, el dispositivo, el modo gráfico y, si puedes, una imagen antes y otra después de la captura.
