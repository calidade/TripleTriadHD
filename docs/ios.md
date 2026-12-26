[Español](ios.md) · [English](ios.en.md) · [Inicio](../README.md)

# Triple Triad HD para iPhone y iPad

**Versión 1.2.5**　|　iOS o iPadOS 16 en adelante　|　39,5 MB

[Descargar el IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) · [Manual ilustrado en PDF](manuales/Manual-iOS.pdf) · [Bluetooth integrado](#bluetooth-con-iphone-o-ipad) · [Archivos de iOS](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.5) · [Informar de una prueba](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)

> [!IMPORTANT]
> **Antes de actualizar**, exporta una copia y firma la nueva versión con tu misma cuenta e identificador. No desinstales la aplicación si quieres conservar el progreso.
>
> iOS es estable desde la 1.2.4. La 1.2.5 comparte versión con Android, Windows y Steam Deck. Ya puedes ver el número de versión sin la antigua etiqueta de pruebas.

**Español e inglés** · Puedes cambiar entre español e inglés en **Ajustes → Idioma**. La selección se aplica al instante en el juego. Cada participante puede utilizar un idioma distinto. Los avisos de permisos de iOS siguen el idioma del sistema. [Ver cambios](../CAMBIOS.md).

**Actualizaciones desde la 1.2.3** · Al abrir el menú, el juego compara tu versión con las publicaciones públicas de GitHub. Si hay una más reciente para tu plataforma, pulsa **Actualización disponible**. También puedes ir a **Ajustes → Buscar actualizaciones**. Si estás al día, verás «No hay actualizaciones disponibles». Si falla la consulta, puedes volver a intentarlo y seguir jugando sin conexión.

En GitHub elige el archivo en **Assets** y descárgalo manualmente. El juego no pide credenciales ni instala nada. La consulta solo solicita la lista de versiones, sin enviar partidas ni mazos. Elige el IPA y fírmalo antes de instalarlo.

## Instalar desde Windows

El IPA contiene el juego y sus recursos. Se distribuye fuera de la App Store y **necesita una firma personal**. La descarga por sí sola no instala la aplicación.

1. Descarga el [IPA de iOS](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) en el PC.
2. Descarga [Sideloadly](https://sideloadly.io/) desde su sitio oficial. Es una herramienta de terceros. Revisa allí los requisitos de iTunes e iCloud para Windows.
3. Conecta el iPhone o iPad al PC por USB y desbloquéalo. Si aparece el aviso de confianza, comprueba que reconoces el equipo.
4. Abre Sideloadly, selecciona tu dispositivo y arrastra el IPA a la ventana. Usa tu propia cuenta de Apple y pulsa **Start** para firmar e instalar.
5. Si el sistema solicita verificar el perfil, revisa **Ajustes → General → VPN y gestión de dispositivos**. Comprueba que corresponde a tu cuenta. Si pide [Modo de desarrollador](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device), sigue las indicaciones de Apple en **Ajustes → Privacidad y seguridad**.
6. Abre **Triple Triad HD**. Si aparece el menú, prueba primero una partida contra la CPU. Si se cierra o queda en blanco, [indica qué viste](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md).

<details>
<summary>Comprobar el archivo descargado</summary>

En PowerShell, desde la carpeta de la descarga, ejecuta la siguiente orden antes de firmar el archivo.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.5-iOS.ipa'
```

La huella SHA-256 del IPA antes de firmarlo es `8081d5dcde5e1354c69cb78cc594218bf0639efaaec496e1fe961da70449228b`. Compara el resultado con [las huellas de esta versión](SHA256SUMS.txt). El IPA cambia al firmarlo. Si la huella de la descarga original difiere, detente y vuelve a descargarla desde esta versión.

</details>

## Renovar la firma

Con una **cuenta gratuita de Apple**, el perfil de aprovisionamiento caduca **7 días después de su emisión**. [Apple explica este límite](https://developer.apple.com/help/account/basics/about-your-developer-account). Al caducar, el juego puede dejar de abrirse hasta que renueves la firma.

- **Antes de que caduque**, vuelve a firmar e instalar sobre la misma aplicación. Mantén la misma cuenta y el mismo identificador que utilizaste al instalarla por primera vez.
- **Si ya caducó**, intenta renovar sobre la instalación existente. Evita borrar la app. La partida se guarda en el dispositivo y podrías perderla al desinstalar.
- **Para automatizar la renovación**, [Sideloadly](https://sideloadly.io/) ofrece una función de renovación automática. El perfil gratuito sigue durando siete días. Aún falta probar esta función con el juego y comprobar que conserva Historia.

## Primera partida

<p align="center">
  <img src="capturas/ios-historia.png" width="29%" alt="Historia con diez cartas iniciales y el botón Guardar">
  <img src="capturas/ios-partida.png" width="29%" alt="Partida en vertical con seis cartas azules y cuatro rosas">
  <img src="capturas/ios-modos.png" width="29%" alt="Menú de Versus con QR, Bluetooth y Tailscale">
  <br><em>Historia, partida y Versus en WebKit con pantalla de móvil. Capturas de laboratorio.</em>
</p>

En **Jugar contra la CPU**, elige un mazo y juega los nueve turnos. Para probar el guardado, entra en **Historia**, termina una partida y recoge la recompensa. Pulsa **Guardar**, anota el saldo y el número de cartas, cierra la aplicación y vuelve a abrirla. Comprueba si ambos valores se mantienen.

Si quieres empezar de cero, consulta [cómo reiniciar Historia](../README.md#guardado). El reinicio elimina la aventura. Para probar una renovación de firma, conserva el progreso anterior y comprueba que siga ahí después.

## Versus

Si una conexión falla, indica los dispositivos y el tipo de red en el reporte.

| Conexión | Cómo probarla |
| --- | --- |
| **Red local** | Conecta los dos equipos a la misma red de confianza y permite el acceso a la red local. Entre móviles, crea la sala en uno y usa **Escanear QR** o **Escribir dirección y código** en el otro. En Windows o Steam Deck, crea la sala allí. |
| **Tailscale** | Conecta ambos equipos a la misma red privada de [Tailscale](https://tailscale.com/download) antes de abrir el juego. Entra en **Versus local → A distancia · Tailscale**. Comparte en privado la dirección, el puerto y las seis cifras con tu rival. |
| **Bluetooth LE** | Entre dos dispositivos Apple, el primero elige **Bluetooth · Sin wifi → Crear sala Bluetooth**. El otro pulsa **Buscar salas** y escribe las seis cifras. Mantened la app abierta y los equipos cerca. |

Para wifi, Tailscale y Bluetooth usa la misma [aplicación de cada plataforma](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.5). [Cómo trasladar tu partida](../README.md#antes-de-actualizar).

## Bluetooth con iPhone o iPad

**El iPhone o iPad crea la sala.** Activa Bluetooth en los dos equipos. Para este duelo no hace falta compartir wifi, usar Tailscale ni escanear un QR.

| Equipo | Descarga | Qué abrir |
| --- | --- | --- |
| iPhone o iPad con sistema 16 o posterior | [iOS · IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) | Triple Triad HD, tras [firmar e instalar](#instalar-desde-windows) |
| Android 12 o posterior con Bluetooth LE | [Android · APK](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Android.apk) | Juego principal con permiso de Dispositivos cercanos |
| Windows con Bluetooth LE | [Windows · EXE](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Windows-x64.exe) | Acceso directo del juego y Chrome o Edge |
| Steam Deck | [Linux · ZIP](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-SteamDeck.zip) | Jugar.sh en modo Escritorio con Bluetooth activo |

[Huellas SHA-256 de todas las descargas](SHA256SUMS.txt)

### 1. Crea la sala en el iPhone o iPad

Activad Bluetooth en los dos equipos y mantenedlos cerca, con las pantallas encendidas. En iOS, entra en **Versus local → Bluetooth · Sin wifi → Crear sala Bluetooth**. Concede el permiso de Bluetooth cuando aparezca y mantén la sala abierta.

Dile a tu rival el **nombre de la sala** y el **código de seis cifras**. El nombre tiene un formato como `TTHD-1234`. Los cuatro números del nombre solo sirven para reconocer la sala. El código de entrada se muestra aparte.

### 2. Únete desde el equipo rival

1. En Android 12+, Windows o Steam Deck, abre **Versus local → Unirme a iOS · Bluetooth LE → Buscar salas** en el juego principal.
2. En Android permite el acceso a **Dispositivos cercanos**. En Windows abre la dirección local desde el lanzador en Chrome o Edge y selecciona la sala en el cuadro del navegador. En Deck activa Bluetooth en el sistema antes de buscar.
3. Selecciona la sala que te indique el anfitrión. La opción **Bluetooth · Sin wifi** de Android se usa entre dos Android.

**Desde otro iPhone o iPad**, usa la misma versión en ambos. El invitado elige **Versus local → Bluetooth · Sin wifi → Buscar salas** y selecciona la sala del anfitrión.

| iPhone o iPad | Invitado Android | Invitado Windows |
| :---: | :---: | :---: |
| ![Menú Bluetooth del anfitrión](capturas/ios-ble-crear.png) | ![Menú de Android con Unirme a iOS](capturas/ios-ble-android.png) | ![Buscar salas en el juego de Windows](capturas/ios-ble-windows.png) |

*Capturas del entorno de pruebas. Cada sala genera su propio código.*

### 3. Empieza la partida

El invitado escribe el **código de seis cifras** del anfitrión y pulsa **Unirse a la sala**. Cuando los dos aparezcáis en línea, el anfitrión elige las reglas. Cada jugador prepara su mano y pulsa **Estoy listo**. Mantened la aplicación o la pestaña en primer plano hasta el final de la partida.

### Si la sala no aparece

- **Android**. Si falta la opción, comprueba que usas Android 12 o superior y la APK principal 1.2.5. Revisa el permiso de Dispositivos cercanos.
- **Windows o Steam Deck**. Si ya estás en una sala con QR, sal de ella y entra de nuevo en Versus para elegir Bluetooth LE. Si el equipo no admite esta conexión, usa la red local o Tailscale.
- **En ambos**. Mantén abierta la sala en el iPhone o iPad. Si la vuelves a crear, busca el nuevo nombre y usa el código nuevo.
- **Si el fallo continúa**, [abre un reporte de iOS](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md). Indica los dos dispositivos, las versiones de sistema, el navegador si usaste Windows y el paso en que se detuvo la conexión. Omite códigos de sala y datos personales.

## Qué se ha probado

En la 1.2.5 se ha comprobado el contenido del IPA, la estructura del ejecutable ARM64 y la interfaz en WebKit con los servicios nativos simulados. Las pruebas de laboratorio del proyecto se resumen a continuación.

| Entorno | Resultado y límites |
| --- | --- |
| WebKit en formato teléfono y tableta | Se probaron Historia, Bazar, premios y mazos. Se simuló el guardado nativo. |
| Red de laboratorio | Se completaron duelos, reconexiones y revanchas. Se ensayó Tailscale con dos nodos de prueba. |
| Bluetooth de laboratorio | Se completaron nueve turnos y una revancha con los clientes integrados. En Android hubo además una partida con dos emuladores. En Linux se probó el diálogo con BlueZ simulado. Falta la comprobación física con iPhone y Steam Deck. |
| Dispositivo Apple | Instalación, arranque y juego confirmados con la 1.2.4. La versión 1.2.5 se ha probado en el entorno de desarrollo. |

## Compartir una prueba o un método alternativo

**[Abrir un reporte de iOS en GitHub Issues](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)** · [Consultar reportes existentes](https://github.com/calidade/TripleTriadHD/issues?q=is%3Aissue%20%22iOS%22)

También nos ayuda saber si todo salió bien. Si has encontrado otra forma de instalar el IPA o mantenerlo funcionando, explica qué utilizaste, si requiere un ordenador o una cuenta de pago, cuánto dura la firma y si se conserva el progreso. Distingue lo que comprobaste de lo que aún queda por probar.

Oculta correos, direcciones de red, códigos de sala y datos personales en las capturas. No adjuntes credenciales, certificados ni perfiles de aprovisionamiento.

[Volver a la página del juego](../README.md) · Proyecto fan independiente de @Calidade_ESP, sin afiliación con Square Enix.
