# Prácticas de asistencia remota

**Servicios en Red · 2.º de SMR**  
**Modalidad:** por parejas · **Duración:** 50 minutos para el itinerario básico, con las aplicaciones ya descargadas.

## Objetivo

Presta asistencia a un compañero en Windows 11 o Linux Mint XFCE. Comprueba quién inicia la conexión, qué permisos recibe el técnico y cómo puede el usuario finalizar la sesión.

## Preparación

1. Utilizad el Windows 11 anfitrión y una VM con Linux Mint XFCE. Para **Asistencia rápida** necesitáis dos Windows. Podéis usar una VM Windows o el equipo Windows de vuestro compañero.
2. En VirtualBox, comprobad que la VM tiene un adaptador en modo **NAT** y que podéis navegar desde ella. Las prácticas usan los servicios en línea de las aplicaciones.
3. Trabajad en parejas. Una persona será el **técnico** y la otra el **usuario asistido**. Alternad los papeles después de cada conexión.
4. En el escritorio del equipo asistido, cread `incidencia.txt` con el texto `Soporte SMR – Equipo XX`. El técnico deberá localizar el archivo, abrirlo y añadir la línea `Incidencia resuelta` cuando tenga permiso de control.
5. Descargad las aplicaciones desde los enlaces oficiales de cada ejercicio. Compartid códigos y contraseñas temporales solo con vuestro compañero. Usad cuentas y archivos de prácticas.

### Instalar un paquete .deb en Linux Mint

Abrid una terminal en la carpeta donde se descargó el archivo y ejecutad:

```bash
ls -lh *.deb
sudo apt install ./nombre-real-del-paquete.deb
```

Sustituid `nombre-real-del-paquete.deb` por el nombre exacto de la descarga. El prefijo `./` indica que se instala un archivo local. Tras instalarlo, buscad la aplicación en el menú de Mint.

## Ejercicio 1. Asistencia rápida de Microsoft

**Montaje:** Windows → Windows.

1. Buscad **Asistencia rápida** en Inicio en ambos equipos. Si falta, instaladla desde **Microsoft Store**.
2. El técnico pulsa **Ayudar a alguien**, inicia sesión con la cuenta solicitada y comunica al usuario el código de seis dígitos.
3. El usuario introduce el código en **Obtener ayuda** y permite compartir la pantalla.
4. El técnico comprueba que ve el escritorio, solicita el control y espera a que el usuario lo autorice.
5. Completad la incidencia y finalizad la sesión desde el equipo asistido.

**Anotad:** ¿qué diferencia observasteis entre compartir la pantalla y conceder el control?

[Guía de Microsoft](https://support.microsoft.com/en-us/windows/apps/solve-pc-problems-remotely-using-quick-assist) · [Solución de problemas](https://support.microsoft.com/en-us/windows/apps/troubleshoot-problems-installing-and-running-quick-assist)

## Ejercicio 2. TeamViewer QuickSupport

**Montaje:** Windows → Mint XFCE, o Mint XFCE → Windows. El técnico usa el cliente completo y el usuario usa QuickSupport.

1. En el equipo del técnico, descargad **TeamViewer Remote**. En Windows, ejecutad el instalador. En Mint, descargad el paquete **Ubuntu/Debian de 64 bits** e instaladlo siguiendo el apartado de paquetes `.deb`.
2. En el equipo asistido, descargad **QuickSupport**. En Windows, abrid el ejecutable. En Mint, si la descarga viene comprimida, extraedla y abrid el lanzador desde la carpeta extraída.
3. El técnico inicia sesión en TeamViewer Remote, crea una sesión de soporte y comparte el enlace o el código que facilite su versión.
4. El usuario abre la sesión con QuickSupport y autoriza la conexión cuando aparezca la solicitud.
5. Completad la incidencia. Después, el usuario finaliza la sesión y cierra QuickSupport.

**Anotad:** ¿qué tuvo que instalar el técnico y qué tuvo que ejecutar el usuario?

[Descarga para Windows](https://www.teamviewer.com/en-us/download/windows/) · [Descarga para Linux](https://www.teamviewer.com/en-us/download/linux/) · [Documentación de QuickSupport](https://www.teamviewer.com/en-us/global/support/knowledge-base/teamviewer-classic/modules/quicksupport/)

## Ejercicio 3. AnyDesk

**Montaje:** Windows → Mint XFCE. Repetid en sentido inverso si hay tiempo.

1. En Windows, descargad y ejecutad AnyDesk en **modo portátil**. En Mint, descargad e instalad el paquete `.deb` de 64 bits.
2. En el Mint asistido, ejecutad `echo "$XDG_SESSION_TYPE"` en una terminal. Para recibir conexiones con AnyDesk, el escritorio debe utilizar Xorg y mostrar `x11`.
3. El usuario comunica al técnico la **dirección AnyDesk** que aparece en su aplicación.
4. El técnico introduce esa dirección y solicita conectarse. El usuario acepta con permisos de **solo visualización**, deshabilitando el control de teclado y ratón. Comprobad que el técnico puede ver el escritorio.
5. Autorizad el teclado y el ratón en la sesión, o iniciad otra conexión que permita el control. Completad la incidencia y finalizad desde el equipo asistido.

**Anotad:** ¿qué pudo hacer el técnico en cada conexión?

[Descargas de AnyDesk](https://anydesk.com/en/downloads) · [Modo portátil e instalación](https://support.anydesk.com/docs/portable-vs-installed) · [Requisitos para Linux](https://support.anydesk.com/anydesk-for-linux-raspberry-pi)

## Ejercicio 4. RustDesk

**Montaje:** Windows y Mint XFCE. Elegid qué equipo será el asistido.

1. En Windows, descargad y abrid el ejecutable oficial. En Mint, descargad e instalad el paquete `.deb` para **amd64**. Abrid RustDesk en ambos equipos.
2. El usuario comunica su **ID de RustDesk** al técnico.
3. El técnico introduce ese ID e inicia la conexión. El usuario acepta la solicitud en su pantalla.
4. Completad la incidencia y pedid que el usuario finalice la sesión.
5. Intercambiad los papeles. Comprobad si ambos equipos pueden recibir la solicitud.

**Anotad:** ¿quién proporcionó el ID y quién autorizó la conexión?

[Descarga de RustDesk](https://github.com/rustdesk/rustdesk/releases) · [Instalación del cliente](https://rustdesk.com/docs/en/client/)

## Ejercicio 5. Escritorio remoto de Chrome

**Montaje:** técnico en Mint con Chrome y usuario asistido en Windows.

1. En el Windows asistido, abrid Chrome, iniciad sesión con una cuenta de Google y acceded a [Asistencia remota de Chrome](https://remotedesktop.google.com/support).
2. En **Obtener asistencia**, pulsad **Descargar** e instalad el componente que ofrece la web. Volved a la página y pulsad **Generar código**.
3. En Mint, el técnico abre la misma página. En **Proporcionar asistencia**, introduce el código y pulsa **Conectar**.
4. El usuario revisa la cuenta de quien solicita el acceso y pulsa **Compartir**.
5. Completad la incidencia. El usuario pulsa **Dejar de compartir**. Intentad volver a usar el mismo código y anotad el resultado.

**Anotad:** ¿quién generó el código en este ejercicio? Comparadlo con Asistencia rápida.

[Guía de Escritorio remoto de Chrome](https://support.google.com/chrome/answer/1649523?hl=es)

## Ejercicio 6. DWService

**Montaje:** técnico en Windows desde el navegador y usuario asistido en Mint XFCE.

1. Descargad el agente oficial **DWAgent** para Linux. Desde la carpeta donde se descargó, ejecutad el comando siguiente si el archivo se llama `dwagent.sh`.

   ```bash
   bash ./dwagent.sh
   ```

   Si queréis probar la conexión inversa, en Windows descargad el agente para ese sistema y abrid el ejecutable.

2. En el equipo asistido, elegid **Run / Ejecutar** para abrir el agente en modo temporal. Mantened la ventana abierta y facilitad al técnico el usuario y la contraseña que aparezcan.
3. En Windows, el técnico entra en [DWService](https://www.dwservice.net/) con esas credenciales y abre **Screen / Pantalla**.
4. Completad la incidencia. El usuario cierra el agente temporal y el técnico comprueba que se pierde la conexión.

**Anotad:** ¿qué software necesitó el técnico? ¿Qué pasó al cerrar el agente?

[Descarga de DWAgent](https://www.dwservice.net/download.html) · [Documentación del modo temporal](https://docs.dwservice.net/docs/site/basic-definitions/run-the-agent/)

## Itinerario de 50 minutos y entrega

| Tiempo | Trabajo |
| --- | --- |
| 10 min | Ejercicio 1. Asistencia rápida |
| 15 min | Ejercicio 2 o 3. TeamViewer o AnyDesk |
| 15 min | Ejercicio 5 o 6. Asistencia desde el navegador |
| 10 min | Preparar evidencias y comparar las herramientas |

El **ejercicio 4** y los ejercicios de las parejas de alternativas que os queden pendientes sirven como ampliación.

Entregad una captura por ejercicio realizado con el archivo abierto durante la sesión. Ocultad los códigos, identificadores, contraseñas, nombres de cuenta y otros datos personales. Acompañad las capturas con una tabla como esta:

| Herramienta | Equipo técnico → asistido | Quién compartió el código o ID | Permiso concedido | Cómo terminó la sesión |
| --- | --- | --- | --- | --- |
| | | | | |

Responded al final en dos o tres líneas: **¿qué aplicación elegiríais para ayudar a un usuario de Mint desde Windows y qué tendría que hacer ese usuario para aceptar y terminar la asistencia?**

## Si una conexión falla

- Si el código caduca o ya se utilizó, generad uno nuevo y repetid la conexión.
- Si ninguna aplicación conecta desde la VM, comprobad la salida a Internet y el adaptador NAT.
- Si AnyDesk conecta en un sentido pero Mint rechaza las conexiones entrantes, comprobad `echo "$XDG_SESSION_TYPE"` y que la sesión XFCE esté abierta.
- Si Asistencia rápida muestra un error de **WebView2**, consultad la guía de diagnóstico de Microsoft enlazada en el ejercicio 1.
- Si el problema continúa, anotad el mensaje exacto, la comprobación que hicisteis y el resultado del segundo intento.
