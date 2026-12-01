# Comparativa de rendimiento: pack comercial de Selltly (Grok Bot frente a Codex)

El 1 de diciembre de 2026 se generó el mismo pack comercial de Selltly en un portátil, de dos formas: Grok Bot armando los parámetros y ejecutando este repositorio, y un modelo (Codex gpt-6-luna, en Orca) manejando el repositorio de forma directa. Este documento resume tiempos por etapa, uso de recursos, tamaño de los MP4 y las limitaciones de la medición.

Hay un [hilo público con el resumen](https://x.com/drapie_dev/status/2127890602477900080). Las cifras de las tablas salen de los CSV de métricas de esa corrida (tiempos por etapa y muestreo de CPU, RAM y GPU) y, para tamaño y bitrate, de ffprobe sobre los MP4 finales.

## Objetivo

Medir, en el mismo hardware y con el mismo pack, cuánto tarda y qué recursos usa el pipeline cuando lo conduce Grok Bot frente a cuando lo conduce Codex, y dejar constancia de lo que no se midió.

El pack son 8 piezas, cada una con voz y sin voz (16 MP4 en total), a 1080p y 30 fps, con audio AAC 48 kHz (~192 kb/s). Las duraciones, comprobadas con ffprobe, son exactas: 3 s, 5 s, 8 s, 7,5 s, 75 s, 75 s, 30 s y 15 s.

| Pieza | Formato | Duración | Motor |
| --- | --- | --- | --- |
| Intro A | 9:16 (1080×1920) | 3 s | Bumper |
| Intro B | 9:16 | 5 s | Bumper |
| Outro A | 9:16 | 8 s | GSAP |
| Outro B | 9:16 | 7,5 s | GSAP |
| Demo 16:9 | 16:9 (1920×1080) | 75 s | Canvas |
| Demo 9:16 | 9:16 | 75 s | DOM |
| Spot 30 s | 9:16 | 30 s | DOM |
| Corte 15 s | 9:16 | 15 s | DOM |

## Entorno

- Fecha: 1 de diciembre de 2026. Las horas de este documento están en la zona America/Caracas (UTC-4).
- Hardware: un portátil Windows con CPU Intel Core i7-12700H, 32 GB de RAM y GPU NVIDIA GeForce RTX 3050 Ti. Había otras aplicaciones abiertas en las dos corridas. La RAM usada se calcula como 32 GB menos la memoria disponible; la línea base del equipo, con esas aplicaciones, rondaba los 26 GB, así que el render casi no mueve esa cifra.
- Código: la corrida se hizo sobre la rama `fix/canvas-mux-timestamps` (PR #5), que incluye la corrección del mux del renderer canvas.
- Entradas compartidas: Codex reutilizó las capturas y los MP3 de voz de la corrida de Grok Bot. No volvió a llamar a ElevenLabs.

No se publican rutas locales de la máquina, credenciales, contenido de `.env`, números de teléfono ni datos de tiendas reales.

## Método

1. Grok Bot preparó los planes, generó la voz, capturó las pantallas, pasó el QA, renderizó y muxeó las 8 piezas (con y sin voz). El muestreo de recursos de esa corrida cubre de 1:42 p.m. a 2:52 p.m. (3 546 muestras, aproximadamente cada 1 s a 5 s): CPU (%), memoria disponible, GPU total y GPU 3D.
2. Codex (gpt-6-luna, en Orca) partió de esas capturas y de esa voz, escribió o ajustó sus planes, pasó QA, renderizó y muxeó el mismo pack. El muestreo equivalente cubre de 2:54 p.m. a 3:54 p.m. (3 334 muestras). El QA de Codex empezó a las 3:05 p.m.; el render, a las 3:07 p.m.; el mux terminó a las 3:50 p.m.
3. Los tiempos por etapa salen de un CSV con inicio, fin, segundos y código de salida. El uso de CPU, RAM y GPU de cada etapa se obtiene al cruzar ese intervalo con las muestras. En Grok Bot también hubo un CSV ya agregado por etapa; las cifras de render coinciden con ese cruce.
4. El tamaño y el bitrate de cada MP4 se leyeron con ffprobe sobre el archivo final con voz. No forman parte de los CSV de etapas.

La RAM, la CPU y la GPU que se reportan en las tablas de render son promedio / pico durante esa etapa, no del proceso aislado del renderer.

## Resultados

### Tiempos de render por pieza

"Render" es la etapa de imagen (en Grok Bot, el bumper de Intro A más el compose de Intro A e Intro B). El QA y el mux van aparte. Intro B, en Grok Bot, reutiliza el bumper ya renderizado de Intro A, así que su tiempo no es comparable cara a cara con un render completo.

| Pieza | Render Grok Bot (s) | Render Codex (s) | Relación Codex / Grok Bot |
| --- | --- | --- | --- |
| Intro A (3 s) | 39,6 + 1,0 de compose | 49,4 | 1,2× |
| Intro B (5 s) | 1,2 (solo compose; reutiliza bumper) | 101,2 | no comparable |
| Outro A (8 s) | 40,3 | 149,4 | 3,7× |
| Outro B (7,5 s) | 38,9 | 143,2 | 3,7× |
| Demo 16:9 canvas (75 s) | 35,6 | 29,1 | 0,82× (Codex más rápido) |
| Demo 9:16 DOM (75 s) | 626,7 | 1 216,2 | 1,9× |
| Spot 30 s | 231,8 | 517,7 | 2,2× |
| Corte 15 s | 106,5 | 308,2 | 2,9× |
| **Suma de etapas de render** | **1 121,6 s (18,7 min)** | **2 514,4 s (41,9 min)** | **2,2×** |

La demo 16:9 (canvas) es el único caso en el que Codex renderizó más rápido. En el resto, Grok Bot fue más rápido; la diferencia más grande en una pieza comparable está en los outros (~3,7×) y en el corte de 15 s (~2,9×). El cuello de botella de las dos corridas es el render DOM 9:16: la demo vertical de 75 s tardó 10,4 min con Grok Bot y 20,3 min con Codex, frente a 36 s y 29 s de la misma duración en canvas 16:9.

### Otras etapas

| Etapa | Grok Bot | Codex |
| --- | --- | --- |
| Capturas (Playwright, una sola vez para el pack) | 343,9 s acumulados, con reintentos; el set final quedó en torno a 100 s | Reutilizó el set de Grok Bot (0 s de captura) |
| Voz (síntesis ElevenLabs, más pruebas de pronunciación y padding) | 69,9 s en total (60,5 s de generación y padding, 9,4 s de pruebas) | 0 s (reutilizó los MP3) |
| QA (`--qa-only`, suma de rondas) | 60,7 s. Algunas piezas llevaron 1 o 2 rondas extra por texto desbordado, luego corregido | 33,6 s. Entre 2 s y 6 s por pieza en casi todos los casos; la demo 16:9 sumó 8,4 s (una ronda fallida y una correcta) |
| Mux | 5,8 s (0,2 s a 1,7 s por pieza) | 6,2 s (0,3 s a 1,9 s por pieza) |

De reloj de pared, la corrida de Grok Bot (voz, capturas, QA, render y mux) fue de 1:42 p.m. a 2:49 p.m. Codex, lanzado hacia las 2:55 p.m., dejó los 16 MP4 a las 3:50 p.m. (unos 55 min), incluyendo planes y QA.

### Uso de recursos durante el render

CPU en %, RAM usada en GB (32 GB menos la disponible), GPU 3D en %. Promedio / pico. El muestreo no aisló el proceso del renderer del resto del equipo.

**Grok Bot**

| Pieza | CPU | RAM (GB) | GPU 3D | Muestras |
| --- | --- | --- | --- | --- |
| Intro A (bumper) | 22,5 / 83,1 | 27,1 / 28,2 | 27,4 / 32,2 | 34 |
| Outro A | 30,0 / 89,4 | 26,9 / 27,6 | 23,3 / 30,6 | 34 |
| Outro B | 32,0 / 84,9 | 26,8 / 27,6 | 21,6 / 32,5 | 33 |
| Demo 16:9 | 32,2 / 63,8 | 27,1 / 27,7 | 21,0 / 32,2 | 29 |
| Demo 9:16 | 25,8 / 93,6 | 26,9 / 27,6 | 21,6 / 37,3 | 516 |
| Spot 30 s | 26,0 / 96,0 | 27,0 / 27,6 | 20,6 / 32,2 | 192 |
| Corte 15 s | 27,2 / 98,7 | 26,9 / 27,5 | 21,7 / 31,6 | 88 |

En los compose de Intro A e Intro B solo hubo una muestra por pieza (intervalos de ~1 s), así que no se reportan como perfil de recurso.

**Codex**

| Pieza | CPU | RAM (GB) | GPU 3D | Muestras |
| --- | --- | --- | --- | --- |
| Intro A | 32 / 100 | 28,1 / 28,8 | 18 / 32 | 46 |
| Intro B | 32 / 100 | 27,5 / 28,2 | 17 / 32 | 93 |
| Outro A | 31 / 100 | 27,5 / 28,3 | 17 / 32 | 137 |
| Outro B | 33 / 100 | 27,5 / 28,3 | 17 / 33 | 131 |
| Demo 16:9 | 52 / 82 | 27,6 / 28,2 | 21 / 33 | 26 |
| Demo 9:16 | 29 / 100 | 27,7 / 28,4 | 17 / 39 | 1 114 |
| Spot 30 s | 29 / 100 | 27,9 / 29,3 | 16 / 33 | 471 |
| Corte 15 s | 37 / 100 | 28,6 / 29,7 | 6 / 29 | 279 |

En el conjunto de las etapas de render, Grok Bot promedió 26,5 % de CPU (pico 98,7 %), 27,0 GB de RAM (pico 28,2) y 21,7 % de GPU 3D (pico 37,3). Codex promedió 30,8 % de CPU (pico 100 %), 27,8 GB de RAM (pico 29,7) y 15,4 % de GPU 3D (pico 39,1). El consumo de GPU es del mismo orden. Codex alcanza el 100 % de CPU en las piezas DOM y en los bumpers; Grok Bot se queda en picos de 83 % a 99 %. En todas las muestras, el contador de encoder de video de la GPU quedó en 0 %. Eso no prueba por sí solo que no hubiera codificación por hardware: el contador puede no haber captado el encoder usado.

### Tamaño y bitrate (MP4 final con voz)

| Pieza | Grok Bot | Codex |
| --- | --- | --- |
| Intro A | 0,65 MB / 1,74 Mb/s | 6,2 MB / 16,6 Mb/s |
| Intro B | 0,79 MB / 1,27 Mb/s | 10,2 MB / 16,3 Mb/s |
| Outro A | 1,27 MB / 1,27 Mb/s | 14,4 MB / 14,5 Mb/s |
| Outro B | 1,15 MB / 1,23 Mb/s | 13,7 MB / 14,6 Mb/s |
| Demo 16:9 | 29,4 MB / 3,14 Mb/s | 18,5 MB / 2,0 Mb/s |
| Demo 9:16 | 26,5 MB / 2,82 Mb/s | 130,3 MB / 13,9 Mb/s |
| Spot 30 s | 10,9 MB / 2,90 Mb/s | 56,2 MB / 15,0 Mb/s |
| Corte 15 s | 4,6 MB / 2,45 Mb/s | 27,7 MB / 14,8 Mb/s |

Fuera de la demo canvas 16:9, los archivos de Codex pesan entre 5× y 10× más, con bitrates de unos 14 Mb/s a 17 Mb/s. Eso encaja con una codificación de más calidad o de menos compresión, pero no se verificó en la configuración que usó Codex. Para redes, el peso de la demo 9:16 de Codex (130 MB) queda muy por encima de lo práctico. En Grok Bot, el join del canvas re-codifica con CRF 18 (3,1 Mb/s en 1080p con bastante texto).

### Voz y cuota de ElevenLabs

Solo Grok Bot llamó a ElevenLabs: modelo `eleven_multilingual_v2`, salida MP3 a 44,1 kHz / 128 kb/s (el plan Starter rechaza 192 kb/s). Hubo como máximo una regeneración (ronda r1) por línea, dentro del tope de dos. Codex no sumó caracteres.

Las cifras de ElevenLabs son una estimación a partir del texto, no una lectura puntual del contador de cuota (ese contador va con retraso). La cuenta es ~1 780 caracteres en la tanda inicial (r0) + 390 en reintentos (r1: Intro A, Intro B, Outro A y corte 15 s) + unas 40 de pruebas de pronunciación, unos **2 200 caracteres** en total.

## Conclusiones

- En la suma de etapas de render, Grok Bot tardó 18,7 min y Codex 41,9 min (2,2× más). La comparación no es perfectamente simétrica: Codex renderizó mientras su agente seguía activo en el mismo portátil (ver limitaciones).
- Canvas 16:9 es un orden de magnitud más rápido que DOM 9:16 para la misma duración de 75 s, en las dos corridas. Si te importa el tiempo de iteración, ese es el cuello que más pesa.
- Codex solo ganó en la demo canvas 16:9 (29,1 s frente a 35,6 s) y, en esa pieza, además entregó un archivo más liviano.
- En intros, outros, spot y corte, Grok Bot fue más rápido y dejó archivos mucho más livianos. En Intro B la ventaja de tiempo de Grok Bot se explica en buena parte porque reutilizó el bumper.
- CPU, RAM y GPU se mueven en el mismo rango en las dos corridas. No hay una diferencia práctica de consumo de GPU. Los picos de CPU al 100 % son más frecuentes en Codex.
- El costo de voz del pack quedó en la corrida de Grok Bot (~2 200 caracteres). Codex no añadió llamadas a ElevenLabs.

Una revisión visual puntual de hojas de contacto de Codex (demo 16:9, spot 30 s e intro B) vio diferencias de encuadre y de estilo frente a Grok Bot; no se revisaron fotograma a fotograma el resto de las piezas de Codex. Esa revisión no forma parte de la medición de rendimiento.

## Limitaciones

- Codex renderizó mientras su agente seguía activo en el mismo portátil, así que sus tiempos pueden estar inflados.
- No se corrió QHD. Todas las piezas de esta comparativa son 1080p a 30 fps.
- No se midieron tokens. Al cierre de la corrida, Codex aún no había dejado un reporte de uso, así que no hay cifra de tokens del modelo.
- Las cifras de ElevenLabs salen del texto (~2 200 caracteres), no de una lectura puntual del contador de cuota.
- Las dos corridas compartieron el portátil con otras aplicaciones abiertas. La RAM reportada incluye esa línea base (~26 GB de 32 GB).
- Intro B en Grok Bot no es un render completo: reutiliza el bumper de Intro A.
- Varias rondas de QA de Grok Bot fallaron por texto desbordado y se corrigieron antes del render final. Los tiempos de QA incluyen esas rondas.
- El bitrate y el peso mayores de Codex no se contrastaron con su configuración de encoders; la hipótesis de "más calidad" quedó sin verificar en el código que usó esa corrida.
- La voz es locución sintética de borrador interno (`bun run voice`), no la locución final grabada por una persona. En este pack se muxeó a pedido, aunque las reglas habituales del repositorio tratan esa pista como borrador.
- Las pantallas de chat que aparecen en las demos son recreaciones; no se envió ningún pedido. Las capturas se hicieron en solo lectura.
