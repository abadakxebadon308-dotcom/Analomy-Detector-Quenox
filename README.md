# Analomy-Detector.
In simple terms, an Anomaly Detector is like a super alert digital security guard. Unlike a regular antivirus (which only looks for known viruses already on a 'blacklist'), an anomaly detector learns how your system behaves on a normal day and sends an immediate alert as soon as something out of the ordinary happens.
  -Hardware tools.
An arduino UNO R3.
An buzzer.
An led.
Six jumpers.
Four replacement cables.
An ultrasonic sensor.
An protoboard.
  -Software Tools.
Visual code Studios.<img width="425" height="581" alt="Screenshot 2026-07-19 173733" src="https://github.com/user-attachments/assets/f51c27ea-02f5-4d9d-a887-afe49cb64258" />

Python.
Arduino IDE.
C/C++, C/C++ Devtools, C/C++ Extension packs, C/C++ themes.
  -Comands.
  Ctrl+Alt+U.
  pip install pyserial.
  -Codes- .py
# Start of the project.
import serial
import time

puerto_arduino = 'COM7'
baudios = 9600

try:
    arduino = serial.Serial(puerto_arduino, baudios, timeout=2)
    print("¡CONEXIÓN EXITOSA! El puente entre software y hardware está activo.")
except Exception as e:
    print(f"Error al conectar: {e}")
    print("Asegúrate de que el monitor serie del Arduino IDE esté CERRADO para que no sature el puerto.")
    exit()

lecturas_historicas = []
limite_calibracion = 10  

print("\n--- INICIANDO FASE DE CALIBRACIÓN ---")
print("Por favor, no muevas el sensor ni pases objetos cerca...")
time.sleep(2) 

while True:
    try:
        linea = arduino.readline().decode('utf-8').strip()
        
        if linea:
            try:
                distancia_actual = float(linea)
            except ValueError:
                continue # Salta lecturas corruptas de inicio
            
            # FASE 1: Calibración automática
            if len(lecturas_historicas) < limite_calibracion:
                lecturas_historicas.append(distancia_actual)
                print(f"Estableciendo línea base perimetral... ({len(lecturas_historicas)}/{limite_calibracion})")
                continue

            # FASE 2: Promedio móvil estadístico
            promedio_normal = sum(lecturas_historicas) / len(lecturas_historicas)

            # FASE 3: Algoritmo de detección por desviación analítica
            desviacion_permitida = promedio_normal * 0.25 # Margen del 25%
            diferencia_real = abs(distancia_actual - promedio_normal)

            if diferencia_real > desviacion_permitida:
                print(f"⚠️ ¡ANOMALÍA EN EL SISTEMA! Lectura inusual detectada.")
                print(f"   -> Esperado: {promedio_normal:.2f} cm | Recibido: {distancia_actual:.2f} cm")
                
                # ENVIAR ORDEN AL ARDUINO PARA ACTIVAR HARDWARE
                arduino.write(b'A') 
            else:
                # Si todo está normal, actualizamos el modelo con la nueva lectura
                print(f"Estado de red: NORMAL | Distancia: {distancia_actual:.1f} cm")
                lecturas_historicas.pop(0)
                lecturas_historicas.append(distancia_actual)

        time.sleep(0.1)

    except KeyboardInterrupt:
        print("\nDesconectando sistema defensivo Aeothan...")
        arduino.close()
        break
  -Code- .ino
  // Definición de pines
const int trigPin = 9;
const int echoPin = 10;
const int buzzerPin = 11;
const int ledPin = 13;

long duracion;
int distancia;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600); // Canal de comunicación bidireccional
}

void loop() {
  // 1. Medir la distancia con el sensor ultrasónico
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  duracion = pulseIn(echoPin, HIGH, 30000); // Espera máximo 30 milisegundos
  distancia = duracion * 0.034 / 2;
  
  // 2. Enviar la distancia a Python para que la analice
  Serial.println(distancia);
  
  // 3. ESCUCHAR A PYTHON: Ver si Python envió una orden de alerta
  if (Serial.available() > 0) {
    char orden = Serial.read();
    
    if (orden == 'A') { // 'A' de Alerta (Anomalía detectada)
      digitalWrite(ledPin, HIGH);   
      digitalWrite(buzzerPin, HIGH); 
      delay(300); // Un pitido más largo para denotar anomalía
      digitalWrite(buzzerPin, LOW);
      digitalWrite(ledPin, LOW);
    }
  }
  
  delay(200); // Pausa entre lecturas..
VIDEO:https://youtu.be/c8PkYiKpdaE.
