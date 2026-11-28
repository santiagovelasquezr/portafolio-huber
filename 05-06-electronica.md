---
layout: default
title: Electrónica y PCB
nav_order: 6
---

# Electrónica — esquemático y placa

Responsable: **Santiago Velásquez**.

---

## 1. Diagrama esquemático

![Diagrama esquemático del sistema](assets/img/esquematico.png)

[Descargar el esquemático en PDF](assets/docs/wearable/esquematico.pdf)

> **Nota:** el esquemático indica 4.7 kΩ para R1 y R2. La placa construida monta **5.1 kΩ**, el valor disponible en inventario. Son los pull-ups del bus I2C y la ventana útil va de 1 kΩ a 10 kΩ, así que el cambio no altera el funcionamiento: a 100 kHz el tiempo de subida pasa de ~800 ns a ~860 ns, contra un límite de 1000 ns.

### Componentes

| Ref | Componente | Función |
|---|---|---|
| U1 | ESP32-C3 SuperMini | Procesador, WiFi, regulador interno a 3.3 V |
| U3 | Sensirion SEN55 | PM1 / PM2.5 / PM4 / PM10, índice COV, índice NOx, T, HR |
| U4 | MICS-5524 | Gases reductores (CO), con calefactor |
| U2 | Cargador LiPo + boost + MAX17048 | Carga, elevación a 5 V y medición de batería |
| BT1 | LiPo 1S 3.7 V · 4000 mAh | Alimentación |
| D1, D2 | NeoPixel Stick de 8 LED | Barras indicadoras, encadenadas |
| R1, R2 | 4.7 kΩ (montadas 5.1 kΩ) | Pull-ups de I2C |
| R3, R4, R7 | 10 kΩ | Divisor del MICS-5524 |
| R5, R6 | 330 Ω | Serie de datos NeoPixel y LED de WiFi |
| SW1 | Pulsador | Enciende y apaga el WiFi |
| SW3 | Interruptor | Corta la alimentación general |

---

## 2. Asignación de pines

| GPIO | Señal | Observación |
|---|---|---|
| 1 | `AN_CO` | Única entrada analógica segura con WiFi activo |
| 3 | LED indicador de WiFi | — |
| 4 | `MICS_EN` | Calefactor del MICS: **activo en bajo** |
| 5 | Botón de WiFi | Con pull-up interno |
| 6 | `SDA` | I2C por software |
| 7 | `SCL` | I2C por software |
| 10 | `LED_DATA` | Las 16 direcciones en un solo hilo |

**No utilizados:** GPIO2, 8 y 9 son pines de *strapping* —definen el modo de arranque— y GPIO20 y 21 son la UART. Usarlos puede impedir que la placa arranque o se programe.

### Por qué el divisor de tensión

El MICS-5524 trabaja a 5 V y su salida analógica puede alcanzar ese valor. El ADC del ESP32-C3 admite **3.3 V como máximo**.

El divisor de 10 kΩ / 20 kΩ (R3 contra R4+R7 en serie) baja la señal a dos tercios, y el firmware la multiplica por 1.5 para recuperar el valor original:

```cpp
float leerCO() { return (analogReadMilliVolts(PIN_CO) / 1000.0) * 1.5; }
```

Sin el divisor, una lectura alta de CO aplicaría 5 V sobre una entrada de 3.3 V.

---

## 3. Diseño de la placa

![Vista del ruteado de la PCB](assets/img/pcb-layout.png)

| Parámetro | Valor |
|---|---|
| Dimensiones | 60 × 80 mm |
| Capas | **Una** — cobre en cara inferior |
| Ancho de pista | 0.25 mm señal · 0.6 mm potencia |
| Separación mínima | **0.8 mm**, verificada por DRC |
| Margen de cobre al borde | 0.5 mm |
| Puentes de alambre | 3 |
| Fabricación | Fresado en laboratorio |

### Lo que impone fabricar en fresadora

Una fresadora no graba la placa: **excava un canal alrededor de cada conductor**. Eso cambia el diseño en tres cosas:

- **No hay agujeros metalizados.** Nada puede depender de que una señal pase de una cara a la otra por un via
- **No hay serigrafía.** Las referencias de los componentes existen solo en el plano, no en la placa física
- **La punta de la fresa tiene que caber en el hueco más estrecho.** Por eso la separación mínima se verificó con el propio DRC, subiendo el valor hasta que aparecieron infracciones: el último que pasó limpio fue 0.8 mm

### Plano de tierra y puentes

Todo el cobre libre se rellenó como **plano de tierra**, lo que elimina la mayor parte de las pistas de GND y reduce el recorrido de la fresa.

Donde una señal tenía que cruzar a otra, se resolvió con **tres puentes de alambre** soldados por la cara superior —las líneas rojas del plano— en vez de agregar una segunda capa.

---

## 4. Verificación antes de soldar

- [x] ERC del esquemático sin errores
- [x] DRC de la placa: 0 infracciones, 0 elementos sin conectar, 0 fallos de paridad contra el esquemático
- [x] Gerbers revisados en GerbView antes de enviar a fabricación
- [x] Prueba de continuidad en la placa fresada: entre pistas vecinas no debe haber paso; de una tierra conocida a cada pad de tierra sí

---

## Siguiente sección
[Cronograma y rol de participación](05-03-cronograma.md)
