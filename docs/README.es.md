# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**Sobremuestreo HIFI, suavizado 4× y 28 amplificadores clásicos de válvulas. Alterna entre A y B durante la reproducción.**

Windows 10 / 11 x64 · [Instalador](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_setup_Windows_1.2.3.exe) · [ZIP portátil](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_Windows_x64.zip) · [Versiones](https://github.com/20xin/20xin/releases/latest) · [Web oficial](https://www.20xin.com/es/)

[Intel macOS 13.4+ · Prueba para Mac sin notarización de Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip) · [HIFI](https://www.20xin.com/es/#hifi) · [SHA-256](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt)

La app tiene una firma ad hoc y carece de notarización de Apple. macOS puede bloquear el primer inicio. Compara el SHA-256 con el de nuestra web. Si se bloquea, conserva el aviso y detente. Mantén activada la protección del sistema.

## 1.2.3 · Un pasaje conocido, dos formas de escucharlo

### Sobremuestreo HIFI · SoXR

Selecciona HIFI en Enrutamiento y reproduce una pista local a 1,0×. Empieza sin filtros, armónicos ni compensación de ganancia. Compara al mismo volumen. Si coinciden las frecuencias de origen y salida, se omite el remuestreo. Windows admite salida compartida o exclusiva. Mac usa Core Audio compartido. Si el dispositivo lo admite, puedes subir la frecuencia hasta 384 kHz. Esto no recupera información ausente en la grabación.

El ajuste automático combina tasa y bits hasta 384 kHz. A velocidad normal y con tasas iguales omite el remuestreo. Para subir la tasa usa SoXR de alta precisión. Se elige una frecuencia alta, con preferencia por 24 bits o más, y se activa el muestreo suave. Se conservan el volumen, el silencio y el dispositivo predeterminado.

![Sobremuestreo HIFI](images/hifi-es.webp)

### Muestreo suave   4×

Se calculan tres puntos entre cada par de muestras. Se reconstruye la onda a 4×, se filtra fuera de banda y se emite a la frecuencia seleccionada.

![Muestreo suave](images/interpolate-es.webp)

### Simulación de válvulas · Amplis clásicos

Elige entre 79 entradas para previo, excitador, potencia y rectificador. Puedes omitir cada etapa o desactivar las válvulas para escuchar el original.

NHA-300B　·　JJ 6SN7 → JJ 6SL7 → Western Electric 300B

28 amplis con graves, medios y agudos propios. El realce viene activo, se cambia al escuchar y se guarda por salida. Se mantienen la excitación al 100 % y la protección de pico real. El realce destaca el timbre. Los modelos aproximan los equipos mediante mediciones, especificaciones y estimaciones.

![Amplis clásicos](images/ampmodels-es.webp)

[Simulación de válvulas](images/tube-es.webp) · [Elige tu timbre](images/hifi-es.webp)

### Comparación A/B

También en HIFI, A y B guardan entradas, salidas, micros, volumen y calidad. Copiar duplica el grupo activo. Al cambiar dispositivo o formato se reanuda en el mismo punto. Se mantiene el silencio global.

Configura A y copia sus ajustes a B. Iguala el volumen y cambia solo el filtro o el ampli. Al cambiar de dispositivo o formato hay una pausa breve y la música sigue desde el mismo punto.

![A/B](images/ab123-es.webp)

### macOS · Intel · Prueba para Mac sin notarización de Apple

[Intel macOS 13.4+ · Prueba para Mac sin notarización de Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip)

La app tiene una firma ad hoc y carece de notarización de Apple. macOS puede bloquear el primer inicio. Compara el SHA-256 con el de nuestra web. Si se bloquea, conserva el aviso y detente. Mantén activada la protección del sistema.

Descomprime el ZIP y arrastra 20xinaudio.app completo a Aplicaciones. Baja el volumen, añade una canción local, elige la salida y los canales izquierdo y derecho en Enrutamiento e inicia la reproducción.

El canto y el control por voz requieren permiso de micrófono. La salida es compartida mediante Core Audio. Para emitir, captura el audio de la app o usa un retorno existente. El controlador de cable virtual de Windows no se instala en Mac. Los ajustes se guardan en el Mac. Descarga en nuestra web la actualización para tu chip.

![macOS · Core Audio](images/mac123-es.webp)

### Voces · Seguir voz

Cada micro puede seguir la voz original o corregirse según la escala. El timbre y los efectos son independientes. Seguir voz bloquea la intensidad y al desactivarlo vuelve el valor manual. Corrección suave o efecto rápido. Más abre el mezclador del micro elegido. Cada micro puede seguir la voz o evitar efectos. Ajusta la voz original, la reverberación y el eco.

### Windows · Emite con el cable 20xin

La instalación y las actualizaciones de Windows incluyen un controlador de audio firmado por Microsoft. Conecta 20xin output en el envío de audio y elige 20xin input como micrófono en tu programa de emisión. Conserva el dispositivo predeterminado y evita devolver esa señal a la entrada de música. Detén la reproducción antes de cambiar de dispositivo. Usa auriculares, apaga la monitorización duplicada y comprueba los acoples.

Revisa el aviso del controlador si Windows pide permiso. También tienes una edición portátil.

<details>
<summary><strong>1.2.3 · HIFI / Correcciones / Reproducción y rutas</strong></summary>

### HIFI

- **Comparación A/B**　También en HIFI, A y B guardan entradas, salidas, micros, volumen y calidad. Copiar duplica el grupo activo. Al cambiar dispositivo o formato se reanuda en el mismo punto. Se mantiene el silencio global.
- **Modo HIFI**　HIFI omite mezcla, separación y micrófonos. Baja primero el amplificador y compara a 1,0× con el mismo volumen.
- **HIFI · Tasa y bits**　El ajuste automático combina tasa y bits hasta 384 kHz. A velocidad normal y con tasas iguales omite el remuestreo. Para subir la tasa usa SoXR de alta precisión.
- **Optimizar**　Se elige una frecuencia alta, con preferencia por 24 bits o más, y se activa el muestreo suave. Se conservan el volumen, el silencio y el dispositivo predeterminado.
- **HIFI · Suavizado 4×**　Calcula tres muestras intermedias por intervalo. Reconstruye a densidad cuádruple, limita la banda y entrega a la frecuencia elegida.
- **Formato de salida**　4× es la densidad interna. Con salida a 48 kHz se reconstruye a 192 kHz. Los bits fijan la precisión y el sobremuestreo no recupera detalles perdidos.
- **Dispositivo y formato**　Compartida sigue el mezclador del sistema. Exclusiva automática prioriza la frecuencia de origen. En manual eliges frecuencia y bits compatibles.

### Filtros y armónicos

- **HIFI · Ajuste en vivo**　Ajusta filtros, H2 y H3 durante la reproducción. En HIFI local de una sola fuente, el decodificador realiza el cálculo y suaviza las transiciones sin reabrir la salida.
- **Filtro digital**　Ocho filtros con fase lineal, mínima o paso alto a 18 Hz. Pulsa la ayuda para comparar la respuesta y el corte.
- **Referencia del filtro**　Origen conserva el corte al subir la tasa. Salida sigue al dispositivo. El paso alto de 18 Hz es fijo. Sin filtro, ninguna opción cambia el sonido.
- **H2 / H3**　H2 y H3 añaden −35, −30 y −25 dBc. Cuanto más cerca de 0, más fuerte. Referencia de tono a escala completa. El efecto depende del nivel musical.
- **Modo armónico**　28 amplis con graves, medios y agudos propios. El realce viene activo, se cambia al escuchar y se guarda por salida. Se mantienen la excitación al 100 % y la protección de pico real.
- **Dither automático**　Al reducir a enteros de 16 o 24 bits, un leve ruido triangular dispersa la distorsión de cuantización. No se añade al silencio, las muestras exactas ni al subir la profundidad.
- **Margen de nivel**　Baja ambos canales para dejar margen a los picos generados por filtros y armónicos. Prueba primero con −1 dB.

### Correcciones

- **Silenciar**　Se corrigió el silencio persistente tras una desconexión. Solo un clic activa el silencio general. F12 y el control de acoples detienen la reproducción sin cambiarlo.
- **Salida de escucha**　En reproducción local con una sola ruta, se intenta reanudar una vez en el mismo dispositivo y posición. Si falla o cambia el equipo, se detiene sin pasar a otros altavoces.
- **Repetir pista**　Corregida la repetición con el panel de calidad abierto. HIFI a velocidad normal reutiliza el flujo de una sola ruta. Parar actualiza el estado de inmediato.
- **Búfer de audio**　Corregida la espera con búferes grandes a 384 kHz. Al volver a compartida se eliminan formatos forzados incompatibles. Si se rechaza el formato se prueba el anterior.
- **Filtros y armónicos**　El nivel de armónicos reserva margen para los picos. Cambia tasa y bits juntos para continuar sin paradas repetidas.
- **Presets**　Corregida la lectura de etiquetas de formato como enteros en ajustes antiguos. Se conservan A/B y ajustes. La voz distingue mejor mezcla y pista.
- **Comentarios**　Los errores indican el paso y el código. El borrador queda en el equipo. Si reintentas sin editar, se usa el mismo identificador para evitar duplicados.

### Estéreo y pistas IA

- **Estéreo**　Perfiles por dispositivo, ajuste exclusivo, protección de picos y armónicos opcionales. Mejora de la dinámica en estéreo, separación por IA y reproducción a velocidad normal.
- **Separación IA**　Mezcla flotante a 48 kHz, protección de picos y orden fijo. La transcripción separa voces e instrumentos, agrupa el vibrato y conserva silencios.
- **Mezclador**　Análisis separado de voz principal, armonías e instrumentos. Se respetan los silencios del solo. Guitarra usa un pentagrama, teclado admite dos y las notas de un acorde pueden durar distinto.
- **Instrumento principal**　Se unen los fragmentos del vibrato. La partitura completa aparece primero y luego se afina por partes. Menos notas falsas en pasajes rápidos y silencios en solos tanto en automático como con el instrumento principal.
- **Anticlip**　La protección de pico real estima los picos entre muestras y atenúa los dos canales antes de la sobrecarga. También afecta a las exportaciones.

### Voces

- **Afinación**　Cada micro puede seguir la voz original o corregirse según la escala. El timbre y los efectos son independientes.
- **Seguir voz**　Seguir voz bloquea la intensidad y al desactivarlo vuelve el valor manual. Corrección suave o efecto rápido. Más abre el mezclador del micro elegido.
- **Sin efectos**　Cada micro puede seguir la voz o evitar efectos. Ajusta la voz original, la reverberación y el eco.
- **Envío en vivo**　La instalación y las actualizaciones incluyen un controlador firmado por Microsoft. 20xin output y 20xin input aparecen al activar el cable.
- **20xin input**　Aplica e inicia la reproducción. En la app de emisión elige 20xin input como micrófono y desactiva el monitoreo duplicado.
- **Control de acoples**　El envío en vivo empareja los retornos de grabación y bloquea conexiones erróneas. Se añadió una prueba de acoples y se simplificaron las rutas y los temas.

### Reproducción y rutas

- **Añadir carpeta**　Al añadir o arrastrar una carpeta se incluyen todas las subcarpetas. Las rutas distinguen títulos iguales. F5 añade canciones sin cambiar el orden existente.
- **Rutas**　Entrada musical y salida de escucha con opción predeterminada del sistema. Rutas múltiples, control de duplicados y bucles, y guía inicial de conexiones.
- **Calidad de audio**　El dither automático viene desactivado. Aplica frecuencia y bits a la vez para continuar tras una pausa breve. Consulta los gráficos desde Monitor o la salida de escucha.
- **Lista de reproducción**　Búsqueda, salto por inicial, navegación por forma de onda, menú de velocidad y tema de Año Nuevo lunar. El actualizador reanuda y comprueba archivos grandes por partes.
- **Ajuste por voz**　Modelo vocal integrado, solos mejorados y orden fijo del mezclador. Gráfico de afinación en vivo. Correcciones al cargar ajustes antiguos y reconocer canales por voz.
- **UI**　Oscuro clásico · Tinta lunar · Año Nuevo lunar · Albaricoque · Luz polar · Obsidiana y oro
- **www.20xin.com**　Ajustes de diagnóstico y estadísticas revisados. Los términos de mezcla solo se envían si eliges compartirlos. Web oficial www.20xin.com.

</details>

## Transcripción por partes

Se analizan por separado la voz, las armonías y los instrumentos. Se agrupan las notas del vibrato, se respetan los silencios del solo y se elige el pentagrama según el instrumento. Contrasta los pasajes rápidos y superpuestos con el original.

**EQ dinámica de 24 bandas · 5 retardos independientes · 29 canales de mezcla · 80 presets de efectos**

### Repite los compases que quieras practicar

Pulsa A al inicio del pasaje y B al final. El reproductor vuelve al inicio y repite el fragmento. La onda y la partitura muestran la misma selección.

Arrastra sobre la partitura o selecciona «Elegir bucle» y pulsa el primer y el último tiempo. Ambos se incluyen.

El reproductor y la partitura comparten A y B. Puedes cambiar la notación, la velocidad o el sentido sin perder la selección. Al desactivar el bucle se conservan los puntos. Pulsa «Borrar» o cambia de pista para quitarlos.

La música empieza primero. El equipo calcula el ritmo, los acordes y la melodía en segundo plano. A la izquierda puedes leer números o el pentagrama y a la derecha elegir canciones.

**60%–200%** · Pulsa la partitura para ampliarla. Usa la rueda o +/− para el zoom, haz clic en un tiempo para saltar y pulsa Esc para volver.

Busca por título, archivo o iniciales pinyin con Ctrl+F. Arrastra la barra de la lista. Abajo, elige de 0,3× a 3,0× o salta en la onda.

- Modelo vocal opcional en la partitura completa. Consulta tono y corrección al cantar. Pistas en orden fijo, búsqueda y navegación por la forma de onda inferior.
- Cada pulso tiene una casilla. Si un acorde dura cuatro pulsos, aparece cuatro veces. El rojo marca el pulso actual, la línea indica su avance y el verde señala el próximo cambio. La cuenta atrás en segundos se ajusta a la velocidad y al sentido de reproducción.
- El reproductor estima los BPM, el compás, la tonalidad y los acordes en tu equipo. Pulsa el compás antes de la tonalidad para reagrupar los pulsos o marcar el inicio del compás. La corrección se aplica solo a esta pista durante la sesión. El tempo libre y los arreglos complejos pueden afectar a la precisión. Los silencios y pulsos inciertos quedan en blanco.
- **Avisos de actualización.** Al iniciar la aplicación se buscan actualizaciones. Si hay una versión nueva, tú decides cuándo instalarla. La primera vez que la abras tras actualizar verás las novedades en el idioma de la interfaz. Hay 11 idiomas disponibles. Vuelve a consultarlas en **Actualizar → Novedades**. Las notas de la versión tienen menos espacio entre párrafos y se adaptan al texto.

![Melodía en notación numérica, acordes y forma de onda en el reproductor](images/player-es.png)

![Ver partitura](images/score-es.png)

En la partitura completa, elige Grabación solista para un instrumento, o la melodía y las partes para conjuntos. Incluye el modelo vocal. Las canciones se analizan en tu equipo. La melodía en conjuntos densos, los silencios y los deslizamientos rápidos pueden fallar. Compara la partitura con la grabación al practicar.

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

**29 cadenas independientes** para 24 canales de música, 2 micrófonos, un bus de acompañamiento, un bus vocal y el máster. La separación estima hasta 24 pistas a partir de un archivo estéreo. Escucha cada pista en solo, comprueba las filtraciones, asigna funciones y bloquea los canales que quieras excluir de la mezcla automática.

Observa tono, desviación y corrección al cantar. Las pistas mantienen su orden. Ajusta cada instrumento, canal o la imagen global. El archivo de revisión recupera solo valores aplicados.

HTDemucs separa voz, batería, bajo, guitarra, piano y otros sonidos. YAMNet y las características del audio permiten afinar la separación. Hay hasta 24 canales. Los sonidos dudosos quedan en Otros.

![Mezclador](images/mixer-es.png) · [Separación IA](images/route-es.png)

| Módulo | Funciones y rangos |
| --- | --- |
| **Mezclador** | 321 ajustes × 29 cadenas + 16 controles globales = **9.325 valores por escena**. Fader de −48 a +12 dB, ganancia de entrada ±18 dB. |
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
| **Entrada y salida** | Elige las salidas predeterminadas o hasta cuatro pares de entrada y cuatro de salida. Para transmitir, añade la salida del cable virtual y usa su extremo de grabación como micrófono. Se comprueban duplicados y bucles. WASAPI · 32–384 kHz |
| **Exportar** | WAV PCM de 24 bits, WAV flotante de 32 bits, FLAC de 24 bits, ALAC, MP3 320 kbps, AAC 256 kbps u Opus 192 kbps. Conserva el original. |

[Mezclador](images/mixer-es.png) · [EQ dinámica](images/dynamic-eq.png) · [Plan de ajustes](images/plan.png) · [Micrófonos](images/vocals-es.png)

## Control local por voz y texto

Selecciona un micrófono de comandos o escribe tu petición. El plan muestra el destino, los valores anterior y nuevo y el motivo del ajuste. Puedes deshacer cambios y comparar A/B.

`más graves` · `amplía la escena sonora` · `acerca la voz`

11 idiomas de interfaz y 10 de reconocimiento de voz. Ambas variantes de chino usan mandarín. Los modelos incluidos se ejecutan en el equipo. [Ejemplos de comandos](VOICE.md)

<details>
<summary><strong>Instalación y privacidad</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 y Microsoft Visual C++ x64. El instalador usa el idioma de Windows o el inglés si no está disponible.

En Windows 1.1.18, actualiza desde la app o extrae el ZIP de actualización fuera de la carpeta de instalación. Cierra la app, ejecuta updata/update.exe y selecciona el 20xinaudio.exe instalado. Para versiones anteriores, usa el instalador completo.

20xinaudio_setup_Windows_1.2.3.exe · [ZIP de actualización · 1.1.18 → 1.2.3](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_update.zip) · [Código y compilación](https://github.com/20xin/20xin/releases/download/v1.2.3/FFmpeg-source-and-build.zip)

El instalador no tiene firma Windows Authenticode. Compara el SHA-256 con [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt). La aplicación consulta actualizaciones y anuncios en línea. Las estadísticas y los informes de fallos son opcionales.

El uso y los fallos se comparten a voluntad. Desactiva el recuento de anuncios en Diagnóstico. Contar IP requiere permiso aparte. Cada frase se confirma y se guarda 90 días sin audio.

</details>

[Entorno de ejecución](https://learn.microsoft.com/es-es/cpp/windows/latest-supported-vc-redist) · [Privacidad](PRIVACY.md) · [Licencias](LICENSES.md) · [Informar de un error](https://github.com/20xin/20xin/issues) · [Apoyar](https://www.20xin.com/es/support/)
