# Proyecto-PCB
Funcionamiento de la parte encargada del control ambiental dentro de la maquina

## Hardware

* 1x  ESP32 
* 1x Servomotor 
* 1x Sensor AHT10
* 2x Botones
* 3x LEDs
* 4x Resistencias de 220Ω
* Foco Cernamico
* 2 borneras
* 1 bateria 9v
* Motor DC
* Sensor AHTX0
  
## Dependencias y Librerías
1.  **Gestor de Tarjetas ESP32** por Espressif Systems (v2.0.14 o superior).
2.  **ESP32Servo** por Kevin Harrington, John K. Bennett (v3.0.5 o superior).
3.  **Adafruit AHTX0** por Adafruit (v2.0.5 o superior).
4.  **Adafruit Unified Sensor** por Adafruit (v1.1.14 o superior) - *Requerida por el AHT10*.

## Compilación y Ejecución

### 1. Preparación del Entorno
1. Abre Visual Studio Code y crea un nuevo proyecto
2. Selecciona el modelo de ESP32.
3. Selecciona el puerto COM correspondiente a la placa.

### 2. Instalación de Librerías
1. Ve a `Programa` > `Incluir Librería` > `Administrar Librerías...`.
2. Busca e instala las librerías mencionadas en la sección de dependencias.

### 3. Carga del Código
1. Haz clic en el botón de **Subir**
2. Observa la consola en la parte inferior. Cuando aparezca el mensaje `Connecting........_____.....`:
   * Mantén presionado el botón **BOOT** en la placa ESP32 física de ser necesario.
   * Suelta el botón BOOT cuando comience a mostrar el porcentaje de subida (10%, 20%...).
3. Si el código no inicia automáticamente tras llegar al 100%, presiona una vez el botón **EN** (Reset) en la placa.

### 4. Monitoreo
1. Abre el **Monitor Serie** 
2. Deberás ver las lecturas del sensor cada 2 segundos y los eventos de los botones registrados en tiempo real.
