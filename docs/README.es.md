# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**Mejor sonido en auriculares y altavoces económicos**

20xinaudio es un reproductor de música gratuito con mezclador en tiempo real para Windows. Permite controlar graves retumbantes, aclarar las voces, suavizar agudos molestos y mejorar la imagen estéreo en auriculares, altavoces de escritorio y equipos de alta fidelidad. Los profesionales de la mezcla pueden separar una grabación estéreo y procesar cada parte por separado.

**EQ dinámica de 24 bandas · 5 retardos independientes · 13 canales de mezcla · 80 presets de efectos**

Windows 10 / 11 x64 · [Instalador](https://github.com/20xin/20xin/releases/latest/download/20xinaudio.exe) · [ZIP portátil](https://github.com/20xin/20xin/releases/download/v1.1.10/20xinaudio_1.1.10_Windows_x64.zip) · [Versiones](https://github.com/20xin/20xin/releases/latest) · [Web oficial](https://www.2j8.com/es/)

## Ajuste de auriculares y altavoces

| Problema audible | Ajuste disponible |
| --- | --- |
| **Graves con poca presencia** | Refuerza la zona baja con un filtro de estantería. Equilibra bombo y bajo con un ecualizador paramétrico. |
| **Graves retumbantes** | Atenúa la resonancia y controla los picos con EQ dinámica o compresión de la banda grave. |
| **Voces apagadas** | Reduce la acumulación en los medios graves y ajusta la presencia. Tras la separación puedes tratar la voz principal por separado. |
| **Sibilantes o platillos estridentes** | Usa un de-esser para la voz y EQ dinámica para los agudos. Ajusta el umbral y la reducción máxima para conservar los detalles suaves. |
| **Centro débil en auriculares** | Ajusta la mezcla cruzada entre canales, la anchura estéreo y el tamaño de la imagen. |
| **Imagen desplazada en altavoces** | Compensa el retardo entre izquierda y derecha según tu posición. Alinea graves, medios y agudos de forma indepen&shy;diente y centra los graves. |

Guarda una escena por equipo. Copia A en B y compara el mismo fragmento a una sonoridad similar. El ajuste actúa sobre la señal de reproducción. El resultado depende de los transductores, el ajuste de los auriculares, la colocación y la acústica de la sala.

## Mezcla y masterización profesional

**13 cadenas independientes** para 8 canales de música, 2 micrófonos, un bus de acompañamiento, un bus vocal y el máster. La separación estima hasta 8 pistas a partir de un archivo estéreo. Escucha cada pista en solo, comprueba las filtraciones, asigna funciones y bloquea los canales que quieras excluir de la mezcla automática.

![Mezclador](images/mixer.png)

| Módulo | Funciones y rangos |
| --- | --- |
| **Mezclador** | 321 ajustes × 13 cadenas + 16 controles globales = **4.189 valores por escena**. Fader de −48 a +12 dB, ganancia de entrada ±18 dB. |
| **EQ dinámica** | **24 bandas por cadena**. 24 Hz–20 kHz, Q 0,2–14, ganancia ±15 dB en pasos de 0,1 dB, rango dinámico ±12 dB. |
| **Rutas de EQ** | Estéreo, centro, lados, izquierda o derecha. 8 fuentes de detección. Ataque 0,2–160 ms, recupe&shy;ración 10–1.800 ms. |
| **Compresor** | Relación 1:1–20:1, ataque 0,1–250 ms, recupe&shy;ración 8–2.400 ms. Cadena lateral, compresión paralela, puerta de ruido y transi&shy;torios. |
| **Multibanda** | 3 compresores indepen&shy;dientes. Cruces 45–650 Hz y 900 Hz–14,5 kHz. Hasta 12:1 por banda. |
| **De-esser** | 2,5–14 kHz, atenuación máxima de 18 dB. Escucha aislada de la banda de detección. |
| **Imagen estéreo** | Anchura 0–200 %, mezcla cruzada 0–80 %, graves mono 0–450 Hz, rotación ±45°. |
| **Retardos** | 5 retardos indepen&shy;dientes para graves, medios, agudos, izquierda y derecha. **0–40 ms en pasos de 0,05 ms**. |
| **Reverb y eco** | Prerretardo 0–160 ms, ajuste RT60 0,15–9 s, eco 10–1.500 ms. |
| **Dos micros** | 16 timbres vocales. Corrección indepen&shy;diente 0–100 %, trans&shy;posición ±5 semitonos, ajuste fino ±50 cents. La voz atenúa una banda concreta del acompa&shy;ñamiento. |
| **Limitador** | Techo de −18 a 0 dB, recupe&shy;ración 10–1.000 ms. |
| **Mezcla auto** | 26 estilos y 80 presets de efectos. Cambiar de estilo sustituye la mezcla automática anterior y conserva los ajustes manuales. |
| **Entrada y salida** | Reproductor, interfaz de audio o retorno del sistema. WASAPI compartido o exclusivo. Procesa&shy;miento en coma flotante a 48 kHz, sobre&shy;muestreo opcional hasta 384 kHz / 32 bits en equipos compatibles. |
| **Exportar** | WAV PCM de 24 bits, WAV flotante de 32 bits, FLAC de 24 bits, ALAC, MP3 320 kbps, AAC 256 kbps u Opus 192 kbps. Conserva el original. |

[Mezclador](images/mixer.png) · [EQ dinámica](images/dynamic-eq.png) · [Plan de ajustes](images/plan.png) · [Micrófonos](images/vocals.png)

## Control local por voz y texto

Selecciona un micrófono de comandos o escribe tu petición. El plan muestra el destino, los valores anterior y nuevo y el motivo del ajuste. Puedes deshacer cambios y comparar A/B.

`más graves` · `amplía la escena sonora` · `acerca la voz`

11 idiomas de interfaz y 10 de reconocimiento de voz. Ambas variantes de chino usan mandarín. Los modelos incluidos se ejecutan en el equipo. [Ejemplos de comandos](VOICE.md)

<details>
<summary><strong>Instalación y privacidad</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 y Microsoft Visual C++ x64. El instalador usa el idioma de Windows o el inglés si no está disponible.

Para actualizar desde 1.1.9 o anterior, cierra la aplicación y utiliza el instalador completo. Guarda el archivo 20xinaudio.exe descargado fuera de la carpeta de instalación. Extrae todo el ZIP para usar la versión portátil.

El instalador no tiene firma Windows Authenticode. Compara el SHA-256 con SHA256SUMS.txt. La aplicación consulta actualizaciones y anuncios en línea. Las estadísticas y los informes de fallos son opcionales.

</details>

[Entorno de ejecución](https://learn.microsoft.com/es-es/cpp/windows/latest-supported-vc-redist) · [Privacidad](PRIVACY.md) · [Licencias](LICENSES.md) · [Informar de un error](https://github.com/20xin/20xin/issues) · [Apoyar](https://www.2j8.com/es/support/)
