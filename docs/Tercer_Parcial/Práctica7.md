---
titulo: "Sesión 8 — QR y ArUco"
fecha: 2026-11-06
autor: "María Fernanda Muñoz Muñiz"
equipo: "Fernanda Muñoz y Mario Osorio"
estado: borrador #borrador | completa 
---

# Sesión 8 — QR y ArUco

## Qué debía lograr hoy
- [✅] Identificar la posición y orientación del qr mediante una cámara y marcadores ArUco.
- [✅] Utilizar OpenCV para detectar y seguir el movimiento del qr.
- [✅] Calcular la diferencia entre la posición actual y la posición deseada.
- [✅] Aplicar un controlador PID para corregir el movimiento del carro.
- [✅] Enviar instrucciones al ESP32 mediante Bluetooth para controlar sus motores.
- [✅] Comprender cómo funciona un sistema de control de lazo cerrado.

## Qué usé

- Python
- Qr de arUCO 6x6

## Qué hice y qué pasó (evidencia)
Realizamos algunos codigos que problenian de simplemente detectar un qr

![Cuadrícula de marcadores ArUco con sus identificadores](../recursos/imgs/10_aruco_cuadricula_ids.jpg)
*Cuadrícula de marcadores ArUco e identificadores.*

![Marcador ArUco 42 de cerca](../recursos/imgs/11_aruco_42_cerca.jpg)
*Detalle del marcador ArUco 42.*

![Error al centrar el marcador ArUco 42](../recursos/imgs/12_aruco_42_error_al_centro.jpg)
*Prueba para centrar el marcador en la imagen.*

![Detector ArUco sin marcador visible](../recursos/imgs/13_aruco_detector_sin_marcador.jpg)
*El detector cuando no encuentra un marcador.*

![Detector ArUco abierto en Visual Studio Code](../recursos/imgs/14_aruco_detector_en_vscode.jpg)
*Código del detector ArUco en Visual Studio Code.*

Este codigo detecta el qr, dice su numero, lo enmarca y señala una esquina
```python

import cv2

# Initialize detectors
qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_4X4_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

# Open webcam
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.astype(int).reshape(-1, 1, 2)
        cv2.polylines(frame, [pts], True, (0, 255, 255), 2)

        if data:
            cv2.putText(frame, data, tuple(pts[0, 0]),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.7,
                        (0, 255, 0), 2)

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id in ids.flatten():
            print("ArUco ID:", marker_id)

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()

```
![qr](../../imgs/qr.png)


Este codigo uncluye aparte sus cordenadas en el plano y le da un centro
```python

import cv2
import numpy as np

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_4X4_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.reshape(4, 2)
        cx, cy = np.mean(pts, axis=0).astype(int)## points[x][y]

        cv2.polylines(frame, [pts.astype(int)], True,
                      (0, 255, 0), 2)

        cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)##punto central del qr

        cv2.putText(frame, f"QR: ({cx}, {cy})",##texto
                    (cx + 10, cy - 10),##donde quiero que este el texto
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, ##fuente,tamaño de letra
                    (0, 255, 0), 2)

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id, corner in zip(ids.flatten(), corners):
            pts = corner.reshape(4, 2)

            cx, cy = np.mean(pts, axis=0).astype(int)

            cv2.circle(frame, (cx, cy), 5,
                       (0, 0, 255), -1)

            cv2.putText(frame, f"ID {marker_id}: ({cx}, {cy})",
                        (cx + 10, cy + 20),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5,
                        (255, 0, 0), 2)

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()


```
![qr2](../../imgs/qr2.png)

Este codigo detecta un centro en la camara y el centro de qr, generando una linea la cual es nuestro error
```python

import cv2
import numpy as np

#formula error
'''
Error = meta - donde estoy
'''
mx=540
my=340
error_x=0
error_y=0
Kp=2
Vx=0

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_6X6_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.reshape(4, 2)
        cx, cy = np.mean(pts, axis=0).astype(int)## points[x][y]

        error_x=mx-cx
        error_y=my-cy
        Vx=error_x*Kp
        Vy=error_y*Kp
        cv2.circle(frame, (cx,cy), 5, (0,0,255), -1)


        cv2.polylines(frame, [pts.astype(int)], True,
                      (0, 255, 0), 2)

        cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)##punto central del qr

        cv2.putText(frame, f"QR: ({cx}, {cy})",##texto
                    (cx + 10, cy - 10),##donde quiero que este el texto
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, ##fuente,tamaño de letra
                    (0, 255, 0), 2)

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)


    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id, corner in zip(ids.flatten(), corners):
            pts = corner.reshape(4, 2)

            cx, cy = np.mean(pts, axis=0).astype(int)

            cv2.circle(frame, (mx, my), 5,
                       (255, 0, 0), -1)

        cv2.putText(frame, f"ID {marker_id}: ({cx}, {cy})",
            (cx + 10, cy + 20),
            cv2.FONT_HERSHEY_SIMPLEX, 0.5,
            (255, 0, 0), 2)
            
        cv2.line(frame, (mx,my),(cx,cy), color=(255, 255, 0), thickness=2, lineType=cv2.LINE_AA) 

    cv2.putText(frame,f"E_x: {error_x}, E_y: {error_y}", (10, 30),
                cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 255, 255), 2)

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()

```
![qr4](../../imgs/qr4.png)


Y epor ultimo este se encargo de sacar el angulo de error tomando en cuenta la linea de error, para despues calcular la velocidad de giro y el error angular
```python

#ERROR A PARTIR DEL CENTRO


import cv2
import numpy as np
import time
import math
import serial

ser= serial.Serial('COM3', 115200, timeout=0.1)
ser.write(b'112,0\n')
print(ser.readline().decode().strip())
ser.close()

# Formula Error
'''
Error = meta-donde estoy
'''
mx=320
my=240
error_x=0
error_y=0
error_x_ant=0
error_y_ant=0
Kp=2
Kd=1
Ki=0.5
anterior=time.time()
integral_x=0
integral_y=0

Kp_thetha = 1
L=8 #ahay que cambiarlo a pixeles por que si
r=3

PORT="COM3" #puede cambiar dependiendo del puerto al que este conectado el arduino

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_6X6_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    bt=serial.Serial(PORT,115200, timeout=0.1, write_timeout=0.1, )
    if not ret:
        if bt is not None:
            bt.close()
        break



    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.reshape(4, 2)
        cx, cy = np.mean(pts, axis=0).astype(int)

        cv2.polylines(frame, [pts.astype(int)], True,
                      (0, 255, 0), 2)

        cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)

        cv2.putText(frame, f"QR: ({cx}, {cy})",
                    (cx + 10, cy - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6,
                    (0, 255, 0), 2)

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id, corner in zip(ids.flatten(), corners):
            pts = corner.reshape(4, 2)

            #CENTRO DE MI ARUCO
            cx, cy = np.mean(pts, axis=0).astype(int)


            #calculo del angulo del carro
            frente_X, frente_y= (pts[0] + pts[1])/2
            thetha_actual = math.atan2((cy-frente_y),(cx-frente_X))
            thetha_deg = np.rad2deg(thetha_actual)
            cv2.line(frame, (int(frente_X),int(frente_y)),(cx,cy), (0,127,0),  thickness=2, lineType=cv2.LINE_AA)
            cv2.putText(frame, f"Thetha: ({thetha_deg})",
                        (0, 80),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5,
                        (255, 0, 0), 2)
            
            #ERROR CON RESPECTO AL CENTRO DE MI PANTALLA (MX,MY)
            error_x=mx-cx
            error_y=my-cy

            

            #Saca el tiempo transcurrido entre que calcule el error
            actual=time.time()
            dif_tiempo = actual - anterior
            anterior=actual
            
            #Calcula la derivada del error
            derivada_x = (error_x - error_x_ant)/dif_tiempo
            derivada_y = (error_y - error_y_ant)/dif_tiempo
            error_y_ant = error_y

            #calcula la integral del error
            integral_x = integral_x + error_x * dif_tiempo
            integral_y = integral_y + error_y * dif_tiempo

            #calculo la velocidad LINEAL para moverme
            Vx=error_x*Kp + Kd * derivada_x + Ki * integral_x
            Vy=error_x*Kp + Kd * derivada_y + Ki * integral_y

            print(f"Vx: {Vx}, Vy: {Vy}")
            cv2.circle(frame, (cx, cy), 5,
                       (0, 0, 255), -1)

            cv2.line(frame, (mx,my),(cx,cy), (127,127,127),  thickness=2, lineType=cv2.LINE_AA)

            cv2.putText(frame, f"ID {marker_id}: ({cx}, {cy})",
                        (cx + 10, cy + 20),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5,
                        (255, 0, 0), 2)

            #combertir a velocidad robot
            thetha_desea = math.atan2(Vy,Vx)
            dif_thetha = thetha_desea - thetha_actual
            #pasar por un P
            w=Kp_thetha*dif_thetha
            V = math.hypot(Vx, Vy) #unidades pixeles por segundo


            wheel_left=(V-L*w)/r
            wheel_right=(V+L*w)/r

            if bt is not None:
                #Crear mensaje
                mensaje=f"{wheel_left},{wheel_right}\n"
                bt.write(mensaje.encode("ascii"))

        

    cv2.circle(frame, (mx, my), 5,
                       (255, 255, 0), -1)

    
    

    cv2.putText(frame, f"E_x: {error_x}, E_y: {error_y}",
                (0,15), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (255, 255, 0), 2)

    cv2.imshow("QR + ArUco Detector", frame)##MUESTRO PANTALLA

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
bt.close()
cv2.destroyAllWindows()

```

## Qué falló y cómo lo resolví

- **Síntoma:** No se pudo descargar la version de python que permitia acceder a la camara
- **Cómo lo encontré:** No me cargaba la camara
- **Solución:** Descarque algo extra ya que mi computadora mac necesitava otros codigos diferentes

## Qué aprendí
Aprendí cómo utilizar una cámara para identificar la posición y orientación de un carrito mediante marcadores ArUco. También comprendí cómo funciona el controlador PID para corregir su movimiento y cómo enviar instrucciones al ESP32 mediante Bluetooth para lograr que el carrito llegue a un objetivo.

## Siguiente paso
Aplicar todo lo aprendido al carrito, haciendo que detecte la pelota y la porteria, para despues realizar los calculos de error