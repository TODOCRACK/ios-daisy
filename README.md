# ios-daisy (En versión alpha)

(Dame créditos si haces uso del REPO porfis, gracias <3)

Xiaomi Redmi 6 Pro 64/4 (Daisy / Qualcomm MSM8953 Snapdragon 625), targeting iOS 16

The actual REPO where i'm working on updates :P

Pruebas de bring-up de iOS 16.7.16 en el **Xiaomi Mi A2 Lite (daisy, MSM8953)** de **4 GB**, mediante un kernel XNU
(línea vince, CI de proxer05) con un shim de arranque propio. :))
**Estado: experimental. No es un sistema operativo estable ni usable, puede dejar tu móvil como un ladrillo :P.**

El kernel y el shim se cargan siempre con `fastboot boot` (solo RAM). Lo único que se escribe en el móvil es la raíz
de iOS en la partición `userdata`.

**Advertencia:** la raíz de iOS ocupa `userdata`, así que Android no está en el móvil.
La copia de Android deberás guardarla en tu PC (ver docs/RESTORE_ANDROID.md). 
No flashear imágenes de terceros sin verificar su hash.

_Última actualización: 2026-11-30_

## Estado (verificado en el dispositivo)

| Paso | Resultado |
|---|---|
| Shim con `fastboot boot`, MMU de 4 KiB, GIC, temporizador | OK |
| Lectura de la eMMC (GPT, `userdata` de 107069407 sectores) | OK |
| Raíz de iOS 16.7.16 (20H392) de 50 GB en `userdata` (HFS+, construida con las herramientas de ios-sweet) | OK: arranca hasta la pantalla de inicio |
| Táctil: alimentación L10/L6 por RPM e identidad del controlador (id 0x5422) | OK |
| Táctil: desbloqueo, Ajustes, cambio de idioma y región | OK, lento e irregular |
| 1 núcleo (`cpus=1`) | Es lento de cojones, puedes irte a echar un café volver y aun sigue cargando, este modo es para poder hacer un log de arranque de todo el SO con daisylog=1 al construir la imagen, si no quieres log, usa el de abajo. |
| 8 núcleos (`cpus=8`) | Arranca, es estable pero tarda como 5 mins en arrancar; sin medir con exactitud |
| Registro de consola persistente (`daisylog=1`, solo con 1 núcleo) | OK |
| Brillo fijo de la pantalla (WLED del PMI8950, ~6 %) | OK (parche 0217) |
| Apagar la retroiluminación con la pantalla apagada y volver a encenderla | En pruebas (parche 0219) |
| Control de brillo de iOS | No funciona todavía |
| Standby de la CPU / apagado del móvil | No implementado |
| Aceleración GPU (Adreno 506) | No implementada |
| WiFi (WCNSS "Pronto") | No implementado |
| Tarjeta SD como almacenamiento | No: el controlador no genera comandos |
| Audio, cámara, sensores | No implementado |

## Brillo (cómo se hizo)

La pantalla es un LCD (hx8399c, 1080x2280) y su retroiluminación la regula el **WLED del PMI8950** (bus SPMI, páginas
`0xD8` de control y `0xD9` de sink), no el panel. Lo que hizo falta:

- Escribir el nivel de 12 bits (byte bajo y alto) en las **tres tiras**: `D957/D958`, `D967/D968` y `D977/D978`.
- Pulsar el registro de sincronización **`D947`** (`0x0F` y después `0x00`) para que el controlador aplique el valor.
  Sin ese pulso los registros guardaban el valor, pero el panel no cambiaba.
- Los registros se localizaron comparando `cat /sys/class/leds/wled/dump_regs` en TWRP con dos brillos distintos,
  y la secuencia se verificó contra el driver `leds-qpnp-wled.c` de Android.

Argumentos de arranque: `daisywled=1` (volcado de solo lectura), `daisywledw=1` (activa la escritura) y
`daisywledlvl=N` (nivel entre 16 y 4095; por defecto 256, ~6 %).

## Línea de comandos de referencia (1 núcleo, con registro)

```
debug=0xc serial=3 cpus=1 keepsyms=1 io=0x3f -noprogress wdt=-1 wdt_test=no_user_checkin rd=mmcroot0 mmcrw=1 rootrw=1
unentitled_ios_sim_launch=1 launchd_unsecure_cache=1 ignition_level=1 vincefix=bluetool vincetouch=0 vincekeys=1
daisytouch=1 daisytouch_gpio=1 daisytouch_power=1 daisytouch_hid=1 daisytouch_busywait=1 startup_debug=0
-disable_kprintf daisylog=1 daisywled=1 daisywledw=1
```

(Todo en una línea.) El registro se guarda en `/private/var/log/daisy-console.log`, dentro del volumen de iOS, y se
extrae con SleuthKit (`fls` / `icat`) desde una copia de `userdata`.

## Parches y componentes

- `patches/0001-*.patch`: corrección del mapa de memoria de la MMU para 4 GB
  (la RAM desde `0x10000000` debe ser memoria normal y ejecutable).
- Parches de kernel propios, que se aplican en `xnu/patches/` sobre la línea de proxer05:

| Parche | Qué hace |
|---|---|
| 0212 | Volcado de solo lectura del WLED (páginas `0xD8` y `0xD9`) y amplía la caché de canales del PMIC |
| 0214 | Escritura del WLED (`daisywledw=1`) y prueba repetida con lectura de vuelta |
| 0216 | Registro de los valores que manda iOS al framebuffer y escritura de las tres tiras |
| 0217 | Función de nivel de brillo con el pulso de sincronización `D947` (la pieza que faltaba) |
| 0218 | Traza de diagnóstico de llamadas y escrituras de propiedades IOKit (opcional) |
| 0219 | Apaga y enciende la retroiluminación con el estado de la pantalla (en pruebas) |

- `shim/`: sources del shim (MMU, GIC, temporizador, consola, lectura de eMMC).
- `tools/`: borrador del generador del árbol de dispositivo (ADT) para daisy.
- `research/device_dumps/live_fdt.dtb`: mapa de hardware del dispositivo.

El kernel XNU, el árbol de dispositivo de Apple y los IPSW no están en este repositorio:
se obtienen de los proyectos de origen (ver Créditos).

## Pendiente

- **WiFi.** La parte de XNU (interfaz `en0`, driver `wcn36xx` adaptado) viene en la línea vince. Según un comentario de
  su código, el chip lo arranca el shim antes de entregar el control (firmware, autenticación, protocolo SMD y
  calibración), y esa parte no está en el repositorio público. Habría que escribirla para daisy.
- **Standby y apagado.** Apagar la CPU/frecuencia en reposo y que iOS pueda apagar el móvil.
- **GPU Adreno 506.** Es la causa principal de la lentitud (todo se renderiza por software).
- **Control de brillo de iOS.** La orden de brillo no llega por las llamadas al framebuffer que vigilamos;
  falta averiguar por dónde sale (parche 0218).
- **Táctil.** Coherencia de los informes, alineación y fluidez.

## Qué NO está en este R.E.P.O

- Copias de particiones (`userdata`, `gpt`, `ssd`, `keystore`, `boot`...). Son MIOSSS ;P
- Firmware propietario del móvil (WiFi, GPU) y la calibración/MAC.
- IPSW de iOS ni el árbol de dispositivo de Apple (`DeviceTree.d22ap`). Hay que obtenerlos del propio IPSW de Apple.
- Binarios del kernel XNU compilados.

## Créditos

- mi queridísimo compa el Claude
- arabaci0711-ux/ios-vince: base del shim y de los parches XNU para vince.
- proxer05/ios-vince: rama daisy, sonda táctil, configuración de alimentación y registro persistente.
- dipa-studio/ios-sweet: scripts de construcción de la raíz de iOS.
- blacktop/darwin-xnu-build: compilación del kernel en el CI.
- LineageOS/android_kernel_xiaomi_msm8953 (`leds-qpnp-wled.c`): referencia de la secuencia de brillo del WLED.
- Dumped files from https://github.com/frost2k5-org/xiaomi_daisy_sprout_dump
- postmarketOS y msm8953-mainline: referencia de hardware.
- Apple: XNU de código abierto.
