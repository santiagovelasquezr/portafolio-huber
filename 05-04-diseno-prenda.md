---
layout: default
title: Diseño de la prenda y carcasas
nav_order: 4
---

# Diseño de la prenda — prototipo, bocetos y patrón

Tercera actualización de la página web. Responsable: **Paola Morales**.

---

## 1. Prenda final

![Chaleco terminado, vista de frente y espalda](assets/img/chaleco-final-percha.jpeg)

Chaleco de sarga de algodón en olivo, la variante elegida de las tres propuestas de color. Lo que quedó resuelto respecto al prototipo en manta:

| Elemento | Solución final |
|---|---|
| Cierre del frente | Cremallera metálica de extremo a extremo |
| Bolsas | De parche con tapa y broche, al frente y en la espalda |
| Ajuste | Cintas de refuerzo en hombros y costados |
| Módulo sensor | Bolsa dedicada al pecho, con tapa abatible y **panel de malla** |
| Módulo de baterías | Bolsa grande en la espalda, perfil plano |

### El panel de malla resuelve dos problemas a la vez

La bolsa del pecho no es una bolsa cerrada: lleva un **panel de malla** en el costado.

- ☑ **El SEN55 respira.** El sensor aspira aire con ventilador propio; la malla deja pasar el flujo sin que la tela cubra la entrada
- ☑ **Los LED se ven.** La luz atraviesa la malla sin necesidad de una ventana rígida que pudiera romperse o engancharse

Era el conflicto central del diseño —ventilación contra protección, visibilidad contra integración— y se resolvió con un solo elemento de la prenda, no con una pieza más de electrónica.

![El chaleco en uso: los LED verdes indican aire aceptable](assets/img/chaleco-final-usuario.jpeg)

En uso, el indicador queda a la altura del pecho: **visible para el propio trabajador al bajar la vista, y visible para un compañero o un supervisor de frente**. Es la traducción literal del insight **I2**.

---

## 2. Prototipo en tela cruda

![Prototipo del chaleco, bocetos y patrones](assets/img/Web.wearables.png)

- Chaleco de escote en V y frente abierto, montado en manta para **validar volumen y caída antes de cortar la tela definitiva**.
- Las **marcas amarillas** señalan la ubicación prevista de los módulos electrónicos sobre el cuerpo.
- Probado sobre un usuario real para verificar holgura y libertad de movimiento de brazos.

---

## 3. Ficha técnica

Vistas de frente y espalda con:

- Bolsas de parche integradas al cuerpo de la prenda
- Alojamientos señalados para el módulo de sensado, la batería y el indicador
- Referencias de posición sobre la figura, no sobre la prenda ya cosida

---

## 4. Patrón

Piezas de delantero y espalda trazadas en papel.

Lo relevante: **los alojamientos están dibujados dentro del patrón**, no agregados sobre una prenda terminada. La electrónica forma parte de la construcción de la prenda desde el corte.

---

## 5. Propuestas de color

Tres variantes sobre la misma base —olivo, camel y café oscuro— con la posición del monitor señalada en cada una. La paleta se eligió dentro del rango cromático de la ropa de trabajo.

**Elegida: olivo.**

---

## 6. Decisiones de diseño y su origen

| Decisión | Insight que la sustenta |
|---|---|
| Formato chaleco, no dispositivo colgante o de muñeca | **I4** — el trabajador adopta lo que se funde con su equipo |
| Indicador al frente, visible para el usuario y para terceros | **I2** — solo se protegen cuando ven el riesgo |
| Alojamientos trazados en el patrón, sin elementos que cuelguen | **I4** — lo que estorba o se engancha se abandona |
| Paleta dentro del rango de la ropa de trabajo | **I4** — integrarse al equipo, no destacar como un aparato |
| Panel de malla en vez de ventana rígida | **I4** — sin piezas que se rompan o enganchen en campo |

---

## 7. Carcasas de los módulos

Responsable: **Alex Bustillos**.

![Carcasa impresa en 3D con las dos barras NeoPixel montadas](assets/img/carcasa-final-neopixel.jpeg)

Carcasa final impresa en 3D en negro, con las **dos barras NeoPixel de 8 LED montadas lado a lado** en una sola ventana longitudinal. El puente rojo que las une es la alimentación en estrella: ambas barras se alimentan desde el mismo punto y se encadenan solo por la línea de datos.

Así quedan las 16 direcciones en un único hilo desde el GPIO10:

| LED | Función |
|---|---|
| 0 – 7 | Barra **AMBIENTE** — lo que hay en el aire ahora |
| 8 – 15 | Barra **DOSIS** — cuánto turno llevas consumido |

![Carcasas del chaleco: módulo sensor y módulo de baterías](assets/img/carcasas-chaleco.jpg)

El sistema se reparte en **dos cajas unidas por un cable plano**, centrado en ambas y con salida por la parte superior.

### Caja 1 — Módulo sensor · 110 × 65 × 35 mm

| Elemento | Función |
|---|---|
| Entrada de aire superior | Admisión del SEN55 |
| Rejilla lateral | Salida de aire |
| Ventana longitudinal | Dos barras NeoPixel |
| Botón frontal | Encendido / WiFi |

El SEN55 aspira aire con ventilador propio, así que **entrada y salida deben quedar libres**: ninguna de las dos puede quedar cubierta por la tela ni por el cuerpo del usuario. El panel de malla de la bolsa del pecho es lo que lo garantiza.

### Caja 2 — Módulo de baterías · 105 × 75 × 18 mm

Perfil delgado para apoyarse plano contra la espalda, con **tapa de acceso** a la batería para carga y reemplazo sin desmontar la prenda.

### Resuelto en esta versión

- ☑ La ventana aloja las **dos barras NeoPixel**, no una
- ☑ La visibilidad diurna se resolvió por firmware con **brillo adaptativo**: el verde late tenue (8–60 de 255) y el rojo sube a 255. Más autonomía y más visibilidad al mismo tiempo

---

## 8. Líneas de continuación

El prototipo entregado resuelve el ciclo completo de sensado, aviso y autonomía. Llevarlo a producción abre cuatro frentes:

- **Módulos desmontables** para permitir el lavado de la prenda sin retirar la electrónica pieza por pieza
- **Ergonomía del perfil de 35 mm** de la Caja 1 bajo esfuerzo sostenido: agacharse, cargar, apoyarse
- **Resistencia de la tela** al uso prolongado en exterior, con exposición a sol y lluvia
- **Escalado de tallas** a partir del patrón único actual

---

## Siguiente sección
[Pruebas del prototipo](05-05-pruebas.md)
