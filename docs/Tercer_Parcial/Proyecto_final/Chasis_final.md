# Proyecto final - Chasis

## Qué debía lograr hoy

- [✅] Mejorar el diseño y la base del carrito
- [✅] Imprimir qr para detección
- [✅] Organizar el interior del carrito
Qué usé

## Qué usé
- Impresora 3D y filamento PLA (verde para la base y para los soportes)
- Pintura naranja
- Software de diseño 3D (Onshape)
- Software laminador (BambuLab)
- 2 motorreductores amarillos tipo TT
- 2 llantas de goma
- 1 rueda loca de apoyo (rueda circular móvil)
- Portapilas 4AA con interruptor de 3 posiciones
- Power bank de 5 V y cable USB
- ESP32 en protoboard
- Módulo controlador de motores (puente H)
- Cables jumper
- Tornillos y tuercas
- Cinta doble cara y cinta aislante
- Celular

## Qué hice y qué pasó (evidencia)


- 1. Diseño e impresión 3D del chasis**

Para el chasis trabajamos en Onshape, dentro del documento "Carro final", y lo dividimos en tres piezas: los soportes de los motores, la base y la carcasa. Después laminamos las piezas en BambuLab y las imprimimos en PLA: verde para la base y para los soportes de los motores.

Para sujetar los motorreductores TT descargamos un modelo 3D ya hecho, que importamos a Onshape y adaptamos a nuestras medidas. Así no tuvimos que diseñar desde cero la geometría de los soportes, que necesita ajustes precisos.

La base la diseñamos nosotros. Es una placa plana con esquinas achaflanadas y recortes laterales para alojar las llantas. Tiene perforaciones para fijar los soportes de los motores, tiene la rueda de apoyo con tornillos y tuercas, y en la sesquinas tiene unos resaltes los cuales permiten encajar la base junto con la carcasa.

Por último, diseñamos la carcasa que cubre y protege la electrónica. Incluye el compartimento del portapilas y el lugar fijo del interruptor en la parte trasera. Se tuvo que pintar de color naranja debido a que la pelota que ocuparemos es de color verde y el que fueran del mismo color pudo haber causado errores al momento de utilizarlo.

![Chasis del carrito](../../imgs/Chasis%20final.jpeg)

- 2. Alimentación de los motores

Para los motores usamos un portapilas 4AA, que entrega más corriente que una sola pila y ayuda a que el carrito se mueva con más rapidez y fuerza.

El encendido y apagado se hace con un interruptor simple. Está montado en un lugar fijo en la parte trasera de la carcasa en la superficie, en un espacio tomado en cuenta en el diseño 3D del chasis, por lo que queda firme y accesible.

![Intestinos del carrito](../../imgs/Intestinos%20de%20carrito.jpeg)

- 3. Alimentación y conexiones del control

El ESP32 se alimenta con una power bank de 5 V mediante un cable USB, independiente de los motores. Así los arranques de los motores no afectan al microcontrolador. El ESP32 está montado en una protoboard junto con el módulo controlador de motores, y se conectan con cables jumper.


- 4. Integración y distribución de componentes

Finalmente integramos todo en el chasis. Los motorreductores quedan en sus soportes verdes a ambos lados, con las llantas hacia afuera. La protoboard con el ESP32 se fijó con cinta doble cara al frente de la base, y el portapilas va detrás. La parte trasera elevada del chasis aloja el portapilas y el interruptor, de modo que el peso queda atrás y cerca de la rueda de apoyo

![Foto cute](../../imgs/Foto%20cute%20carrito.jpeg)

![Equipo descansando con el robot](../../recursos/imgs/15_equipo_descanso_con_robot.jpg)
*El equipo junto al robot terminado.*

![Robot con la pelota en detalle](../../recursos/imgs/06_robot_con_pelota_detalle.jpg)
*Detalle del frente del robot con la pelota.*

### Componentes del carrito
| Pieza | Material | Cantidad | Función |
|:---:|:---:|:---:|---|
| Base | PLA verde | 1 | Soporta toda la electrónica, los motores y la rueda de apoyo |
| Carcasa | PLA verde | 1 | Cubre la electronica, aloja las portapilas y fija el interruptor |
| Soporte de motor | PLA verde | 2 | Fija cada motorreductor a la base |
| Motorreductor TT | — | 2 | Tracción |
| Llanta 65 mm | Goma / plástico | 2 | Contacto con el piso |
| Rueda loca de apoyo | Metal | 1 | Apoyo trasero y giro sobre su eje |
| Portapilas 4AA con interruptor | - | 1 | Alimenta los motores |
| Power bank 5 V | - | 1 | Alimenta el ESP32 |
| ESP32 con protoboard | - | 1 | Control del carrito |
| Módulo controlador de motores | - | 1 | Maneja los motores desde el ESP32 |

## Qué falló y cómo lo resolví

No huvo ningun error en el armado de este chasis debido a que ya tuvimos la experiencia del primer proyecto, y por aparte pudimos mejorar vastante muestro nuevo diseño

## Qué aprendí
Siempre se puede mejorar un chasis.

## Siguiente paso
Realizar la programación para que el carro pueda moverse por su cuenta
