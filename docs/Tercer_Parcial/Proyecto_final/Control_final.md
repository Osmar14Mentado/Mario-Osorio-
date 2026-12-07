# Proyecto final — Qr

## Qué debía lograr hoy

- ⁠[✅] Conectar un control de Xbox al ESP32 por Bluetooth
- ⁠[✅] Mover el carrito con el joystick izquierdo
- [✅] Cambiar la velocidad con los botones
- [✅] Detener el carrito si se pierde la conexión

## Qué usé

- ESP32 con Bluetooth integrado
- Driver de motores TB6612 (puente H) con dos motorreductores TT
- Portapilas 4AA con interruptor para los motores y power bank de 5 V para el ESP32
- qr arUCO 889

## Qué hice y qué pasó (evidencia)


![889](../../imgs/qr%20889.jpeg)
En la parte superior de la carcasa del carrito colocamos un marcador ArUco del diccionario 6×6, con el identificador 899, centrado sobre el eje de las ruedas. Este código funciona como una "huella" que permite identificar al carrito y conocer en todo momento su posición y su orientación dentro de la cancha.

Para aprovecharlo, conectamos una cámara colocada sobre la cancha. Con ella, el sistema detecta el marcador ArUco y también la pelota, que se reconoce por su color. Programamos esta lógica en Python con la librería OpenCV, en Visual Studio Code. El programa analiza cada imagen de la cámara, calcula la distancia y el ángulo entre el frente del carrito y la pelota, y convierte esa información en velocidades para cada rueda.

Esas velocidades se envían por Bluetooth al ESP32 del carrito, que controla los motores mediante el driver TB6612FNG. Así logramos que el carrito se moviera de forma automática: se orienta hacia la pelota, la controla con el hueco frontal y la lleva al punto que se selecciona en la pantalla, sin salir de los límites de la cancha de 336 × 245 cm.

## Qué falló y cómo lo resolví

- ⁠*Síntoma:* El qr no se detectaba
- ⁠*Cómo lo encontré:* La camara no marcaba nada
- ⁠*Solución:* Mejoramos la calidad de la impreción del qr para mejor detención


## Qué aprendí
Aprendí cómo utilizar una cámara para identificar la posición y orientación de un carrito mediante marcadores ArUco. También comprendí cómo funciona el controlador PID para corregir su movimiento y cómo enviar instrucciones al ESP32 mediante Bluetooth para lograr que el carrito llegue a un objetivo.

## Siguiente paso
Ganar la competencia