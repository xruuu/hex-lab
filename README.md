<div align="center">
  <img src="./docs/hex-lab.svg" width="56" alt="">
  <h1>Hex Lab</h1>
  <p><strong>Configura tu Mars Gaming MMW-HEX16 desde el navegador.</strong></p>
  <p>16 botones programables · 6 niveles de DPI · Perfiles locales</p>
  <p><strong><a href="https://xruuu.github.io/hex-lab/">Abrir Hex Lab ↗</a></strong> · <a href="#primeros-pasos">Primeros pasos</a> · <a href="#compatibilidad">Compatibilidad</a> · <a href="#uso-local">Uso local</a></p>
</div>

![Editor de Hex Lab con el botón lateral 1 seleccionado en el ratón y la combinación Ctrl + 1 asignada](./docs/hex-lab.png)

## Un perfil para cada juego

Selecciona un botón en la imagen del ratón y elige qué hará. Por ejemplo, puedes asignar **Ctrl + 1** al primer botón lateral para seleccionar un grupo de unidades en un juego de estrategia. En otro perfil, ese mismo botón puede silenciar el audio.

| Panel | Qué puedes hacer |
| --- | --- |
| **Botones** | Localiza cada botón en el mapa y asígnale una tecla, una combinación o un control multimedia. |
| **Rendimiento** | Ajusta los niveles de DPI, la frecuencia de sondeo y las opciones del sensor, como Motion Sync, Angle Snapping y Ripple Control. |
| **Iluminación** | Personaliza los efectos y colores del ratón. |
| **Macros** | Graba una secuencia, revisa los eventos y ajusta las pausas antes de aplicarla. |
| **Perfiles** | Guarda configuraciones en el navegador, importa perfiles PSF y exporta una copia de seguridad. |

## Primeros pasos

1. Abre [Hex Lab](https://xruuu.github.io/hex-lab/) en **Chrome o Edge de escritorio**.
2. Elige **Continuar local** para explorar el editor o **Importar perfiles** si ya tienes una configuración.
3. Pulsa **Conectar ratón** y autoriza el dispositivo en el navegador. Comprueba el estado de conexión y la batería en la barra lateral.

> [!IMPORTANT]
> Con el ratón conectado, los ajustes compatibles se aplican al editarlos. Las macros requieren pulsar **Aplicar macros**. Abrir la aplicación, reconectar el ratón o seleccionar un perfil local no envía cambios pendientes.

Los perfiles se guardan en el navegador. Si cambias de equipo, de navegador o de dirección web, exporta antes una copia desde **Perfiles** e impórtala en el nuevo entorno.

## Compatibilidad

Hex Lab utiliza **WebHID** para comunicarse con el ratón. Puedes explorar el editor sin conectar ningún dispositivo.

- **DPI en tiempo real.** Con el receptor E9 de 2,4 GHz, Hex Lab identifica cuál de los seis niveles está en uso. La cifra de DPI procede del perfil local. Si el nivel 1 figura como 800 DPI, el receptor confirma el nivel 1, pero no el valor de 800 DPI.
- **Botones en juegos.** Los 16 botones son programables. El receptor E9 identifica cinco como botones nativos de ratón. Para los demás puedes asignar teclas o combinaciones que admita el juego.
- **Perfil activo.** El selector muestra el perfil que estás editando. La aplicación no lee qué perfil está activo en la memoria del ratón.

## Uso local

<details>
<summary><strong>Ejecutar Hex Lab en tu equipo</strong></summary>

Descarga el repositorio desde **Code → Download ZIP** y extrae los archivos. Con Python 3 instalado, abre una terminal en la carpeta que contiene [index.html](./index.html) y ejecuta el comando correspondiente.

| Sistema | Comando |
| --- | --- |
| Windows | `py -m http.server 8000 --bind 127.0.0.1` |
| macOS y Linux | `python3 -m http.server 8000 --bind 127.0.0.1` |

Abre [localhost:8000](http://localhost:8000/) en Chrome o Edge. Para detener el servidor, pulsa **Ctrl + C**.

</details>

---

<sub>Hex Lab es un proyecto independiente para el MMW-HEX16. No está afiliado a Mars Gaming.</sub>
