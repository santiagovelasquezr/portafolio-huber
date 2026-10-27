---
layout: default
title: Pruebas del prototipo
nav_order: 5
---

# Pruebas del prototipo

Tres etapas de validación del sistema de sensado y aviso. Cada una corrigió un problema de la anterior.

**Hardware:** ESP32-C3 · Sensirion SEN55 (PM1, PM2.5, PM4, PM10, índice COV, índice NOx, temperatura, humedad) · MICS-5524 (gases reductores) · barras NeoPixel de 8 LED.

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

**Problema nuevo detectado:** a pleno sol los LED **casi no se distinguen** con el brillo actual. Queda pendiente resolver la visibilidad diurna, que es la condición real de uso.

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

**Barra de gases — riesgo agudo**
- Responde en segundos a compuestos orgánicos volátiles y gases reductores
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

---

## Limitaciones reconocidas

- [ ] Los índices COV y NOx de Sensirion son **relativos a una línea base móvil**, no concentraciones. No pueden compararse con una norma ni integrarse como dosis.
- [ ] El MICS-5524 **no está calibrado a ppm**; entrega un delta de voltaje respecto a su propia base.
- [ ] El presupuesto de dosis se apoya en una **guía de salud pública ambiental**, no en un límite ocupacional legal.
- [ ] No se mide **ozono**, contaminante dominante en las contingencias del Valle de México.
- [ ] Falta validar el canal de **NOx** con una fuente real y hacer pruebas de control negativo.
- [ ] Falta resolver la **visibilidad de los LED a la luz del día**.
