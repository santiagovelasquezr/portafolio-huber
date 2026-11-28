---
layout: default
title: Pruebas del prototipo
nav_order: 5
---

# Pruebas del prototipo

Cuatro etapas de validación del sistema de sensado y aviso. Cada una corrigió un problema de la anterior.

**Hardware:** ESP32-C3 · Sensirion SEN55 (PM1, PM2.5, PM4, PM10, índice COV, índice NOx, temperatura, humedad) · MICS-5524 (gases reductores) · 2 barras NeoPixel de 8 LED · medidor de batería MAX17048 · batería LiPo de 4000 mAh con cargador TP4056 · PCB propia de una capa, fresada en laboratorio.

---

## Etapa 1 — Un solo indicador, en el laboratorio

<video controls preload="metadata" width="420" poster="assets/img/poster-prueba-1.jpg">
  <source src="{{ '/assets/videos/prueba-1-laboratorio.mp4' | relative_url }}" type="video/mp4">
</video>

**Qué se ve:** la barra arranca en **amarillo** y pasa a **rojo** al acercar un algodón con alcohol.

**Qué funcionó:** el sensor detecta el evento y la barra responde en segundos.

**Qué falló:** la barra **nunca llegaba a verde**. El PM2.5 del laboratorio ronda los 25–28 µg/m³, por encima de la guía de la OMS de 15 µg/m³, así que el indicador quedaba permanentemente en amarillo.

> Un aviso que siempre está encendido deja de ser un aviso. Esto contradice directamente el insight **I3**.

---

## Etapa 2 — Estabilización en el exterior

<video controls preload="metadata" width="420" poster="assets/img/poster-prueba-2.jpg">
  <source src="{{ '/assets/videos/prueba-2-exterior.mp4' | relative_url }}" type="video/mp4">
</video>

**Qué se ve:** la barra parte de **verde** y el ciclo completo **verde → rojo → verde** con un marcador permanente.

**Qué aprendimos:** el sensor necesita **cerca de 20 minutos** para estabilizarse al cambiar de ambiente. La primera lectura al salir marcó 49 µg/m³ y descendió de forma continua hasta asentarse en ~15. **El valor inicial sobreestimaba el real por un factor de tres.**

**Problema nuevo detectado:** a pleno sol los LED **casi no se distinguen** con el brillo fijo de esta etapa. La visibilidad diurna es la condición real de uso, y se resolvió más adelante con brillo adaptativo (Etapa 4).

---

## Etapa 3 — Dos indicadores separados

<video controls preload="metadata" width="420" poster="assets/img/poster-prueba-3.jpg">
  <source src="{{ '/assets/videos/prueba-3-dos-barras.mp4' | relative_url }}" type="video/mp4">
</video>

**Qué se ve:** dos barras trabajando con lógicas distintas. La de **gases** cambia a ámbar y luego a rojo intermitente; la de **dosis** permanece en **un LED verde, sin moverse**.

Ese contraste es el resultado central del prototipo: **el riesgo agudo pasa, el acumulado no se borra.**

### Por qué se separaron

| Canal | Tiempo de respuesta medido |
|---|---|
| Gases (índice COV) | **36 s** para recuperarse de 250 a 115 |
| Partículas (PM2.5) | **20 min** para estabilizarse |

Dos órdenes de magnitud de diferencia. Un solo indicador tendría que elegir entre ser rápido —y dar falsas alarmas con partículas— o lento, e ignorar un evento de gas.

### Qué muestra cada barra

**Barra de ambiente — riesgo agudo**
- Responde en segundos a compuestos orgánicos volátiles, gases reductores y picos locales de partículas
- El rojo exige **10 segundos sostenidos**, para descartar picos momentáneos
- Estado normal: verde

**Barra de dosis — exposición acumulada**
- Se llena como un indicador de combustible a lo largo del turno
- Presupuesto: **120 µg·h/m³** (guía OMS de 15 µg/m³ × 8 h de jornada)
- Cada LED equivale a 15 µg·h/m³
- **No retrocede.** Solo se reinicia al comenzar el turno

| Ambiente medido | Un LED cada | Presupuesto agotado en |
|---|---|---|
| Patio exterior (15 µg/m³) | 1 hora | **8.0 h** — el turno completo |
| Laboratorio (27.5 µg/m³) | 33 min | **4.4 h** — media jornada |

---

## Etapa 4 — Sistema integrado: PCB, batería y monitoreo remoto

![Interfaz web del chaleco](assets/img/interfaz-web.png)

El prototipo pasó de protoboard a **PCB propia de una sola capa**, diseñada en KiCad y fresada en el laboratorio: 60 × 80 mm, pistas de 0.25 a 0.6 mm, plano de tierra y tres puentes de alambre. Separación mínima verificada por DRC: **0.8 mm**.

### Monitoreo sin infraestructura

El chaleco **crea su propia red WiFi** (`Wearable-Aire`). No necesita router, internet ni aplicación: cualquier teléfono se conecta y abre `http://192.168.4.1`.

| Función | Para qué sirve |
|---|---|
| Lectura cada 2 s | Verificar el estado sin quitarse la prenda |
| Descarga de CSV | Registro de hasta **20 horas**, una muestra por minuto |
| Dosis en memoria flash | **Sobrevive a un apagón**: el turno no se pierde |
| Botón físico de WiFi | Apagarlo ahorra ~90 mA cuando no se necesita |

### Autonomía — medida, no estimada

El MAX17048 permite calcular la autonomía por la **caída real del estado de carga**, no por el dato de placa de la batería.

| Medición | Valor |
|---|---|
| Ritmo de descarga observado | **−9.4 %/h** |
| Autonomía desde 100% | **10.6 h** |
| Consumo en modo verde | 6 mA solo de LED |
| Consumo del sistema completo | ~450 mA |
| Corriente del cargador | **1002 mA** |

El valor del cargador se verificó por **suma independiente**: 450 mA que consume el sistema + 552 mA que entran netos a la batería = 1002 mA, coincidiendo con el ajuste de 1 A del TP4056. Dos mediciones distintas que concuerdan.

> **10.6 horas de autonomía contra un turno de 8.** El requisito del insight **I4** se cumple con margen.

Carga completa estimada en **~4.5 h** con el sistema apagado. Un ciclo entero de descarga no se midió de extremo a extremo; el firmware guarda la curva en memoria flash para poder hacerlo sin supervisión.

### Brillo adaptativo

El problema de visibilidad diurna detectado en la Etapa 2 se resolvió **por firmware, no por hardware**: el brillo se escala por píxel según el nivel de alerta.

| Estado | Brillo (de 255) |
|---|---|
| Verde, latido lento | 8 – 60 |
| Ámbar | 150 |
| Rojo | 255 |

Resuelve el conflicto en las dos direcciones: **más autonomía** cuando no pasa nada y **más visibilidad** cuando sí.

---

## Mediciones de campo

Campaña del 20 de octubre de 2026, campus Santa Fe.

| Métrica | Patio exterior | Laboratorio |
|---|---|---|
| PM2.5 | 15 µg/m³ | 27.5 µg/m³ |
| PM10 | 15.6 µg/m³ | 29 µg/m³ |
| Razón PM2.5/PM10 | 0.96 | 0.95 |
| Índice COV | 5–18 | 48 |
| Índice NOx | 1 | 1 |

**Hallazgos:**

- La razón **PM2.5/PM10 ≈ 0.95** en ambos puntos indica partícula fina de combustión y aerosol secundario, no polvo mecánico.
- El **COV del laboratorio es diez veces el del exterior**, lo que confirma fuentes internas de compuestos volátiles.
- El valor del patio se sitúa en la frontera de la guía de la OMS: **aceptable para la norma mexicana, por encima de la recomendación internacional.**

### Segunda campaña — 24 de noviembre de 2026, 8:45 h

| Punto | PM2.5 | Respecto a la guía OMS |
|---|---|---|
| Interior (salón de moda) | **52 µg/m³** | 3.5× |
| Exterior | **60 µg/m³** | 4.0× |

El mismo campus que en octubre marcaba 15 µg/m³ en el patio amaneció en 60. Noviembre en el Valle de México: inversión térmica y tráfico matutino.

> Con 52 µg/m³ sostenidos, **el presupuesto de ocho horas se agota en dos**. Nadie en el edificio estaba notando nada.

Es la demostración directa de los insights **I1** y **I2**: la exposición no se percibe, y lo que no se ve no se evita.

---

## Limitaciones reconocidas

Lo que el sistema **no** puede afirmar, y por qué:

- Los índices COV y NOx de Sensirion son **relativos a una línea base móvil**, no concentraciones. No pueden compararse con una norma ni integrarse como dosis.
- El MICS-5524 **no está calibrado a ppm**; entrega un delta de voltaje respecto a su propia base.
- El presupuesto de dosis se apoya en una **guía de salud pública ambiental**, no en un límite ocupacional legal.
- No se mide **ozono**, contaminante dominante en las contingencias del Valle de México.
- El canal de **NOx** no se validó con una fuente real ni con pruebas de control negativo.
- El umbral de **pico local de partículas es absoluto**, no relativo. Calibrado contra 15–27 µg/m³, tuvo que subirse cuando el ambiente amaneció en 60. La implementación correcta es una **línea base móvil**, como la que usa Sensirion para su índice de COV.
- La autonomía se obtuvo de la **pendiente de descarga observada**, no de un ciclo completo medido de extremo a extremo.

### Resuelto desde la versión anterior

- ☑ **Visibilidad de los LED a la luz del día** — brillo adaptativo por firmware
- ☑ **Ventana para dos barras NeoPixel** en la carcasa
- ☑ **Ventilación del sensor sin dejarlo expuesto** — panel de malla en la bolsa del pecho

---

## Siguiente sección
[Electrónica y PCB](05-06-electronica.md)
