# Triple Triad HD para iPhone y iPad

**Versión 1.2.0 · Beta 1**　|　iOS o iPadOS 16 en adelante　|　14,3 MB

[Descargar el IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.0-ios-beta.1/Triple-Triad-HD-1.2.0-iOS.ipa) · [Manual ilustrado en PDF](manuales/Manual-iOS.pdf) · [Archivos de la beta](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.0-ios-beta.1) · [Informar de una prueba](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)

> [!IMPORTANT]
> **Todavía no se ha confirmado que el juego arranque en un iPhone o iPad real.** La primera prueba que necesitamos es saber si consigues firmar el IPA, instalarlo y llegar al menú. Aunque te quedes a mitad de camino, indica en qué paso ocurrió.

## Instalar desde Windows

El IPA contiene el juego y sus recursos. Se distribuye fuera de la App Store y **necesita una firma personal**. La descarga por sí sola no instala la aplicación.

1. Descarga el [IPA de la beta](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.0-ios-beta.1/Triple-Triad-HD-1.2.0-iOS.ipa) en el PC. El nombre es `Triple-Triad-HD-1.2.0-iOS.ipa`. Si GitHub muestra un error 404, comprueba que has iniciado sesión con una cuenta que tenga acceso a este repositorio privado.
2. Descarga [Sideloadly](https://sideloadly.io/) desde su sitio oficial. Es una herramienta de terceros. Revisa allí los requisitos de iTunes e iCloud para Windows.
3. Conecta el iPhone o iPad al PC por USB y desbloquéalo. Si aparece el aviso de confianza, comprueba que reconoces el equipo.
4. Abre Sideloadly, selecciona tu dispositivo y arrastra el IPA a la ventana. Usa tu propia cuenta de Apple y pulsa **Start** para firmar e instalar.
5. Si el sistema solicita verificar el perfil, revisa **Ajustes → General → VPN y gestión de dispositivos**. Comprueba que corresponde a tu cuenta. Si pide [Modo de desarrollador](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device), sigue las indicaciones de Apple en **Ajustes → Privacidad y seguridad**.
6. Abre **Triple Triad HD**. Si aparece el menú, prueba primero una partida contra la CPU. Si se cierra o queda en blanco, [indica qué viste](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md).

<details>
<summary>Comprobar el archivo descargado</summary>

En PowerShell, desde la carpeta de la descarga, ejecuta la siguiente orden antes de firmar el archivo.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.0-iOS.ipa'
```

Compara el resultado con [las huellas de esta beta](SHA256SUMS-iOS.txt). El IPA cambia al firmarlo. Si la huella de la descarga original difiere, detente y vuelve a descargarla desde esta versión.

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

Con Android o Windows, empieza por wifi o Tailscale con la [versión estable 1.2.0](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.0). Los invitados Bluetooth LE para esas plataformas que se mencionan en la página 4 del manual son complementos experimentales aparte y no se incluyen en esta descarga. El modo Bluetooth clásico de la APK habitual es para dos Android.

## Qué se ha probado

| Entorno | Resultado y límites |
| --- | --- |
| WebKit en formato teléfono y tableta | Se probaron Historia, Bazar, premios y mazos. Se simuló el guardado nativo. |
| Red de laboratorio | Se completaron duelos, reconexiones y revanchas. Se ensayó Tailscale con dos nodos de prueba. |
| Bluetooth simulado | Se probaron los mensajes del juego. Falta validar la comunicación por radio con CoreBluetooth. |
| iPhone o iPad físico | Pendientes la firma, instalación, apertura, renovación, conservación de partidas, audio, orientación, cámara, permisos y multijugador. |

## Compartir una prueba o un método alternativo

**[Abrir un reporte de iOS en GitHub Issues](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta.md)** · [Consultar reportes existentes](https://github.com/calidade/TripleTriadHD/issues?q=is%3Aissue%20%22iOS%22)

También nos ayuda saber si todo salió bien. Si has encontrado otra forma de instalar el IPA o mantenerlo funcionando, explica qué utilizaste, si requiere un ordenador o una cuenta de pago, cuánto dura la firma y si se conserva el progreso. Distingue lo que comprobaste de lo que aún queda por probar.

Oculta correos, direcciones de red, códigos de sala y datos personales en las capturas. No adjuntes credenciales, certificados ni perfiles de aprovisionamiento.

[Volver a la página del juego](../README.md) · Proyecto fan independiente de @Calidade_ESP, sin afiliación con Square Enix.
