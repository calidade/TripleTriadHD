# Triple Triad HD · Cambios

[English](CHANGELOG.md) · [Inicio](README.md)

## Novedades de la 1.2.5

- **Bluetooth LE integrado.** Antes, jugar con iPhone desde Android o Windows requería un complemento con su propia partida. Ahora puedes usar la misma colección y los mismos mazos sin cambiar de aplicación. Se mantienen el QR, la dirección manual, Tailscale y el Bluetooth clásico entre Android.
- **Con un iPhone o iPad**, el dispositivo Apple crea la sala Bluetooth. En Android 12+, Windows con Chrome o Edge, o Steam Deck, abre **Versus local → Unirme a iOS · Bluetooth LE → Buscar salas**. Elige la sala e introduce las seis cifras. En iOS sigue siendo necesaria la firma personal.
- **Steam Deck.** El lanzador de Windows fallaba al iniciar el servidor con Proton. Extrae el ZIP en modo Escritorio y ejecuta **Jugar.sh** desde la carpeta completa. Usa un navegador y el servidor Linux incluido. Funciona con el puerto 8080 ocupado. Pruebas en Linux virtualizado y con Bluetooth simulado. Falta la comprobación en una Deck física y con un iPhone real.
- **Historia.** Estadísticas solo muestra resultados posibles, desde 6–4 hasta 9–1. Se conserva el historial y el premio de 100 giles por ganar 9–1.

### Antes de actualizar

1. Abre **Ajustes → Exportar partida** en la versión antigua. Si usabas **TTHD · iOS BLE** o el **HTML de invitado**, exporta también desde ese complemento antes de quitarlo. Guarda los archivos JSON por separado.
2. Actualiza la aplicación principal sin desinstalar. En Windows conserva el navegador y el perfil. En iOS firma con la misma cuenta e identificador.
3. Para trasladar otro progreso, usa **Ajustes → Importar partida**, revisa el resumen y confirma. **La importación sustituye los datos y no combina partidas.**
4. Comprueba las cartas, los giles y los mazos de Historia antes de retirar el complemento antiguo. Guarda ambas copias.

## Novedades de la 1.2.4

- iOS e iPadOS pasan a versión estable tras superar las pruebas de juego. El IPA y los complementos Bluetooth se distribuyen junto a Android y Windows. La firma personal sigue siendo necesaria.

- **Partidas portátiles** · Exporta e importa tu progreso desde Ajustes.
- **Versus** · El anfitrión puede elegir Una, Diferencia, Directa o Todas. Ambos usan mazos de Historia y el invitado vuelve a aceptar si cambian las reglas. Las ganancias y pérdidas son permanentes, sin duplicados ni giles. En Una y Diferencia tienes 30 segundos para elegir antes de que se asignen las cartas más potentes.
- **Revancha** · Conserva sala, código, reglas y marcador. Cambia de mazo o repón las cartas perdidas. Si la partida queda sin terminar, no hay intercambio. Al finalizar, espera a que ambos dispositivos guarden antes de salir.
- **Música** · Blue Fields en menús y Shuffle or Boogie en el tablero, incluso tras perder o empatar. The Winner suena una vez al ganar y luego vuelve Boogie si sigues en el tablero. Se ha revisado la recuperación del audio tras el bloqueo.

## 1.2.3 · Hitos de Historia y avisos de actualización

[Android y Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3) · [iOS y complementos Bluetooth LE](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3-ios-beta.1)

- Se ha corregido un error detectado por el usuario de pruebas en el hito «Dominio absoluto». Se ha eliminado porque pedía un marcador imposible con las reglas del tablero. Los **13 hitos** restantes se pueden completar sin reiniciar la aventura. Se conservan las cartas, los mazos y los giles.
- El menú avisa cuando GitHub publica una versión más reciente para tu plataforma. En **Ajustes → Buscar actualizaciones** puedes consultar la versión instalada y abrir la publicación para descargar el archivo manualmente.
- Se han actualizado las capturas, los manuales bilingües y los dos complementos de Bluetooth LE.

> Las versiones anteriores a la 1.2.3 se conservan aquí como historial. Para instalar el juego, consulta las [descargas actuales](README.md).

## 1.2.2 · Español e inglés

- Selector instantáneo en **Ajustes → Idioma** y en **Historia → Configuración**. La preferencia se guarda por dispositivo o perfil del navegador. Se mantiene la partida al cambiar y cada jugador de Versus puede elegir su idioma.
- Traducción de los modos de juego, reglas, ayuda, estadísticas, avisos de red, Bazar y consejos de Mog. Las 110 cartas admiten búsquedas en ambos idiomas.
- El reinicio de Historia pide **BORRAR** o **DELETE** según el idioma activo. El selector mantiene el progreso, la economía, las reglas y los nombres personalizados.
- Android incorpora los textos en inglés del escáner QR. El asistente y lanzador de Windows y las descripciones de permisos de iOS se adaptan al idioma del sistema.
- La beta de iOS conserva la corrección del cierre al iniciar. Se actualizan el IPA y ambos complementos. Pendiente de validar en un iPhone o iPad físico.
- Los tres manuales incluyen español e inglés. Se han verificado las 43 pruebas generales y el cambio de idioma en los paquetes, con los servicios móviles simulados.

## 1.2.1

### Corrección de arranque en iOS y iPadOS · 21 de diciembre de 2026

Se corrigió el IPA de la 1.2.1 Beta 2 sin cambiar la versión ni el identificador de la aplicación. La corrección se mantiene en las versiones posteriores. [Guía de instalación y verificación](docs/ios.md).

La declaración de `NSObject` usada al compilar desde Windows omitía los ocho bytes iniciales de la cabecera del objeto. La ventana y el servidor Bluetooth podían escribir sobre esa cabecera. La compilación comprueba ahora la distribución de los campos en el ejecutable antes de empaquetar el IPA.

Solo se ha sustituido el ejecutable nativo del IPA. Se mantienen los recursos del juego y los complementos. Queda pendiente comprobar el inicio y las conexiones en dispositivos Apple físicos.

### Colores al capturar cartas

El filtro que convertía el azul en rosa también afectaba a los azules de algunas criaturas. En las **110 cartas HD** la figura y el fondo se dibujan ahora por separado. Ambos jugadores ven la misma ilustración. Se mantienen las dos caras originales del modo clásico.

![Cada pareja muestra el aspecto de una carta antes y después de cambiar de dueño](docs/capturas/colores-121.png)

- **Fila superior**. Blinura mantiene el azul y Alienígena el turquesa. En Viento y Trueno, Viento tiene la oreja redondeada. Namtal-utok conserva los tonos azulados del torso y el icono de veneno. Cristalino conserva los reflejos del hielo.
- **Fila inferior**. Sirena, Rubí y Fénix mantienen los colores del pelo, la piel y las plumas. Shiva y Squall completan la comparación.

Las puntuaciones, los elementos, los intercambios, las recompensas y las partidas guardadas mantienen el formato de la versión 1.2.0.

### Compatibilidad al actualizar

- **Android y Windows x64**. Actualiza Android sobre la instalación que tienes. En Windows, sigue usando el mismo perfil del navegador. Consulta las [instrucciones de instalación](README.md#instalación).
- **iOS y iPadOS · Beta 2**. El IPA requería firma personal. Esta versión incluyó los dos complementos de Bluetooth LE actualizados para Android y Windows. [Guía actual de iOS](docs/ios.md).

### Comprobaciones

Se compararon las 110 cartas en Chrome y WebKit, con ambos fondos y en los modos HD y clásico. Pasaron las 43 pruebas automáticas de juego. Se verificaron también una partida con invitación por QR, la reconexión y la revancha. Las pruebas de iOS y Bluetooth LE se hicieron en entornos simulados. La validación física llegó con la 1.2.4.

Si ves otro cambio de color, [abre una incidencia](https://github.com/calidade/TripleTriadHD/issues/new) con el nombre de la carta, el dispositivo, el modo gráfico y, si puedes, una imagen antes y otra después de la captura.

## 1.2.0 · Historia y juego en red

- En Historia, las cartas de los rivales se adaptan a tu mano y a tu colección dentro de la dificultad elegida.
- El Bazar ofrece cartas por 100, 300 y 600 giles. Las victorias dan 50 giles y el 9–1 da 100. Empatar aporta 25 giles y perder no resta nada. La actualización recalculó las recompensas anteriores una sola vez.
- La regla **Todas** muestra las cinco cartas del rival y distingue las nuevas de las que ya tenías.
- Versus añadió Tailscale para jugar desde redes distintas y mantuvo la red local y el Bluetooth entre dispositivos Android.
- La primera beta de iOS y iPadOS incorporó los complementos de Bluetooth LE para que jugadores de Android y Windows pudieran unirse a una sala de iOS.
