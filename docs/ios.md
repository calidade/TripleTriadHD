[Español](ios.md) · [English](ios.en.md) · [Inicio](../README.md)

# Triple Triad HD para iPhone y iPad

**Versión 1.2.4 · Beta 1**　|　iOS o iPadOS 16 en adelante　|　39,5 MB

[Descargar el IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4-ios-beta.1/Triple-Triad-HD-1.2.4-iOS.ipa) · [Manual ilustrado en PDF](manuales/Manual-iOS.pdf) · [Complementos Bluetooth](#bluetooth-con-iphone-o-ipad) · [Archivos de la beta](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.4-ios-beta.1) · [Informar de una prueba](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)

> [!IMPORTANT]
> **Antes de actualizar**, firma la nueva versión con tu misma cuenta e identificador. No desinstales la aplicación si quieres conservar el progreso. La beta mantiene la corrección del cierre al iniciar. Falta validar la apertura y la conservación del guardado en un dispositivo Apple físico.
>
> La corrección del inicio y de la memoria del servidor Bluetooth se comprobó en el ejecutable ARM64. Sigue pendiente confirmar el arranque en un dispositivo real. [Indica si llegas al menú y puedes completar una partida](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md).

**Español e inglés** · Puedes cambiar entre español e inglés en **Ajustes → Idioma**. La selección se aplica al instante en el juego. Cada participante puede utilizar un idioma distinto. Los avisos de permisos de iOS siguen el idioma del sistema. [Ver cambios](../CAMBIOS.md).

**Actualizaciones desde la 1.2.3** · Al abrir el menú, el juego compara tu versión con las publicaciones públicas de GitHub. Si hay una más reciente para tu plataforma, pulsa **Actualización disponible**. También puedes ir a **Ajustes → Buscar actualizaciones**. Si estás al día, verás «No hay actualizaciones disponibles». Si falla la consulta, puedes volver a intentarlo y seguir jugando sin conexión.

En GitHub elige el archivo en **Assets** y descárgalo manualmente. El juego no pide credenciales ni instala nada. La consulta solo solicita la lista de versiones, sin enviar partidas ni mazos. Elige el IPA y fírmalo antes de instalarlo.

## Instalar desde Windows

El IPA contiene el juego y sus recursos. Se distribuye fuera de la App Store y **necesita una firma personal**. La descarga por sí sola no instala la aplicación.

1. Descarga el [IPA de la beta](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4-ios-beta.1/Triple-Triad-HD-1.2.4-iOS.ipa) en el PC. El nombre es `Triple-Triad-HD-1.2.4-iOS.ipa`. Si GitHub muestra un error 404, comprueba que has iniciado sesión con una cuenta que tenga acceso al repositorio.
2. Descarga [Sideloadly](https://sideloadly.io/) desde su sitio oficial. Es una herramienta de terceros. Revisa allí los requisitos de iTunes e iCloud para Windows.
3. Conecta el iPhone o iPad al PC por USB y desbloquéalo. Si aparece el aviso de confianza, comprueba que reconoces el equipo.
4. Abre Sideloadly, selecciona tu dispositivo y arrastra el IPA a la ventana. Usa tu propia cuenta de Apple y pulsa **Start** para firmar e instalar.
5. Si el sistema solicita verificar el perfil, revisa **Ajustes → General → VPN y gestión de dispositivos**. Comprueba que corresponde a tu cuenta. Si pide [Modo de desarrollador](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device), sigue las indicaciones de Apple en **Ajustes → Privacidad y seguridad**.
6. Abre **Triple Triad HD**. Si aparece el menú, prueba primero una partida contra la CPU. Si se cierra o queda en blanco, [indica qué viste](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md).

<details>
<summary>Comprobar el archivo descargado</summary>

En PowerShell, desde la carpeta de la descarga, ejecuta la siguiente orden antes de firmar el archivo.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.4-iOS.ipa'
```

La huella SHA-256 del IPA antes de firmarlo es `119160a7effccea9cd46b153e355bfb6c8b5120f8e08a6e2de171f3eed3e72ec`. Compara el resultado con [las huellas de esta beta](SHA256SUMS-iOS.txt). El IPA cambia al firmarlo. Si la huella de la descarga original difiere, detente y vuelve a descargarla desde esta versión.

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

Son pruebas propuestas. El funcionamiento de las conexiones en equipos Apple reales sigue pendiente.

| Conexión | Cómo probarla |
| --- | --- |
| **Red local** | Conecta los dos equipos a la misma red de confianza y permite el acceso a la red local. Entre móviles, crea la sala en uno y usa **Escanear QR** o **Escribir dirección y código** en el otro. Si juega un PC, crea la sala en Windows. |
| **Tailscale** | Conecta ambos equipos a la misma red privada de [Tailscale](https://tailscale.com/download) antes de abrir el juego. Entra en **Versus local → A distancia · Tailscale**. Comparte en privado la dirección, el puerto y las seis cifras con tu rival. |
| **Bluetooth LE** | Entre dos dispositivos Apple, el primero elige **Bluetooth · Sin wifi → Crear sala Bluetooth**. El otro pulsa **Buscar salas** y escribe las seis cifras. Mantened la app abierta y los equipos cerca. |

Para wifi y Tailscale usa la [versión estable de Android o Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.4). Los dos complementos de la [pre-release de iOS](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.4-ios-beta.1) sirven para jugar **por Bluetooth LE** contra un iPhone o iPad cercano.

## Bluetooth con iPhone o iPad

**El iPhone o iPad crea la sala.** El rival descarga solo el archivo de su plataforma. Para este duelo no hace falta compartir wifi, usar Tailscale ni escanear un QR.

| Equipo | Descarga | Qué abrir |
| --- | --- | --- |
| iPhone o iPad con sistema 16 o posterior | [Beta 1 de iOS · IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4-ios-beta.1/Triple-Triad-HD-1.2.4-iOS.ipa) | Triple Triad HD, tras [firmar e instalar](#instalar-desde-windows) |
| Android 12 o posterior con Bluetooth LE | [Invitado para Android · APK · 39,6 MB](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4-ios-beta.1/Invitado-Bluetooth-Android.apk) | **TTHD · iOS BLE** |
| Windows con Bluetooth LE | [Invitado para Windows · HTML · 52,9 MB](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4-ios-beta.1/Invitado-Bluetooth-Windows.html) | El archivo descargado con Chrome o Edge |

[Comprobar las huellas SHA-256 de los dos complementos](SHA256SUMS-Bluetooth.txt).

### 1. Crea la sala en el iPhone o iPad

Activad Bluetooth en los dos equipos y mantenedlos cerca, con las pantallas encendidas. En la beta de iOS, entra en **Versus local → Bluetooth · Sin wifi → Crear sala Bluetooth**. Concede el permiso de Bluetooth cuando aparezca y mantén la sala abierta.

Dile a tu rival el **nombre de la sala** y el **código de seis cifras**. El nombre tiene un formato como `TTHD-1234`. Los cuatro números del nombre solo sirven para reconocer la sala. El código de entrada se muestra aparte.

### 2. Únete desde el equipo rival

**Desde Android**

1. Instala `Invitado-Bluetooth-Android.apk`. Aparece como **TTHD · iOS BLE** y guarda sus datos aparte. Puedes conservar la APK habitual y tu partida.
2. En esa aplicación entra en **Versus local → Unirme a iOS · Bluetooth LE → Buscar salas**. Si Android lo pide, concede acceso a **Dispositivos cercanos**.
3. Selecciona el nombre de la sala del iPhone o iPad. La opción **Bluetooth · Sin wifi** del menú de Android corresponde a partidas entre dos Android.

**Desde Windows**

1. Guarda `Invitado-Bluetooth-Windows.html` en el PC. Abre ese archivo local con **Google Chrome** o **Microsoft Edge**. El complemento funciona por separado del instalador de Windows.
2. Elige **Versus local → Buscar salas**. El navegador mostrará un selector de dispositivos Bluetooth.
3. Selecciona el nombre de la sala y confirma en el selector. Vuelve al juego para introducir el código.

**Desde otro iPhone o iPad**, usa la misma beta en ambos. El invitado elige **Versus local → Bluetooth · Sin wifi → Buscar salas** y selecciona la sala del anfitrión.

| iPhone o iPad | Invitado Android | Invitado Windows |
| :---: | :---: | :---: |
| ![Menú Bluetooth del anfitrión con el botón Crear sala Bluetooth](capturas/ios-ble-crear.png) | ![Menú Android con la opción Unirme a iOS · Bluetooth LE](capturas/ios-ble-android.png) | ![Sala de ejemplo en Windows con el campo para las seis cifras](capturas/ios-ble-windows.png) |

*Capturas de laboratorio con Bluetooth simulado. El nombre de sala que aparece en Windows es un ejemplo.*

### 3. Empieza la partida

El invitado escribe el **código de seis cifras** del anfitrión y pulsa **Unirse a la sala**. Cuando los dos aparezcáis en línea, el anfitrión elige las reglas. Cada jugador prepara su mano y pulsa **Estoy listo**. Mantened la aplicación o la pestaña en primer plano hasta el final de la partida.

### Si la sala no aparece

- **Android**. Si falta **Unirme a iOS · Bluetooth LE**, comprueba que abriste **TTHD · iOS BLE** y revisa el permiso de dispositivos cercanos.
- **Windows**. Si ves el QR del servidor, abre el archivo HTML de invitado. Si el navegador no ofrece ningún dispositivo, comprueba el adaptador Bluetooth LE y vuelve a pulsar **Buscar salas**.
- **En ambos**. Mantén abierta la sala en el iPhone o iPad. Si la vuelves a crear, busca el nuevo nombre y usa el código nuevo.
- **Si el fallo continúa**, [abre un reporte de la beta](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md). Indica los dos dispositivos, las versiones de sistema, el navegador si usaste Windows y el paso en que se detuvo la conexión. Omite códigos de sala y datos personales.

## Qué se ha probado

En la 1.2.4 se ha comprobado el contenido del IPA, la estructura del ejecutable ARM64 y la interfaz en WebKit con los servicios nativos simulados. Las pruebas de laboratorio del proyecto se resumen a continuación.

| Entorno | Resultado y límites |
| --- | --- |
| WebKit en formato teléfono y tableta | Se probaron Historia, Bazar, premios y mazos. Se simuló el guardado nativo. |
| Red de laboratorio | Se completaron duelos, reconexiones y revanchas. Se ensayó Tailscale con dos nodos de prueba. |
| Bluetooth simulado | Con cada complemento se completaron nueve turnos sincronizados y se probó la revancha. Falta verificar la conexión Bluetooth real con iPhone o iPad. |
| iPhone o iPad físico | Pendientes la firma, instalación, apertura, renovación, conservación de partidas, audio, orientación, cámara, permisos y multijugador. |

## Compartir una prueba o un método alternativo

**[Abrir un reporte de iOS en GitHub Issues](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)** · [Consultar reportes existentes](https://github.com/calidade/TripleTriadHD/issues?q=is%3Aissue%20%22iOS%22)

También nos ayuda saber si todo salió bien. Si has encontrado otra forma de instalar el IPA o mantenerlo funcionando, explica qué utilizaste, si requiere un ordenador o una cuenta de pago, cuánto dura la firma y si se conserva el progreso. Distingue lo que comprobaste de lo que aún queda por probar.

Oculta correos, direcciones de red, códigos de sala y datos personales en las capturas. No adjuntes credenciales, certificados ni perfiles de aprovisionamiento.

[Volver a la página del juego](../README.md) · Proyecto fan independiente de @Calidade_ESP, sin afiliación con Square Enix.
