# Dosificadora automática a granel

Sistema de dosificación automática de productos a granel mediante control por peso. El proyecto utiliza una celda de carga conectada a un módulo HX711 para medir la cantidad dispensada y un servomotor para accionar el mecanismo de salida del producto. El control se realiza con Arduino y puede complementarse con una interfaz web desarrollada en Python para supervisar el peso y enviar comandos al sistema.

Este repositorio reúne el código del microcontrolador, la interfaz de supervisión, herramientas de calibración y análisis de señales, además de documentación y archivos de diseño del proyecto.

## Objetivo

Desarrollar un sistema capaz de dispensar una cantidad de producto establecida por el usuario, medir el peso durante el proceso y detener la salida al alcanzar el umbral configurado.

## Funcionamiento general

1. **Configuración de la cantidad:** el usuario establece el peso objetivo desde los botones físicos o desde la interfaz web. En el firmware actual, el umbral inicial es de 100 g, se ajusta en pasos de 50 g y admite valores entre 100 g y 5000 g.
2. **Inicio:** el usuario inicia la dispensación mediante el botón `START` o el botón de la interfaz web.
3. **Medición y control:** la celda de carga envía las lecturas al Arduino a través del HX711. El Arduino compara el peso medido con el umbral y mantiene abierto el servomotor mientras continúa el proceso.
4. **Finalización:** al alcanzar el umbral de control, el Arduino cierra el mecanismo, muestra el resultado en la pantalla LCD, emite una señal sonora y realiza una tara para preparar la siguiente operación.
5. **Supervisión:** la interfaz web recibe información por comunicación serial y presenta el estado de conexión, el peso, el umbral y un apartado de historial.

El firmware comprueba el umbral con un margen de 10 g (`peso_umbral - 10`). La respuesta real del mecanismo depende de la calibración de la balanza y de las características físicas del dispensador.

## Arquitectura del sistema

El proyecto está organizado en los siguientes módulos:

- **Control embebido (Arduino):** lectura de peso, control del servomotor, lectura de botones, visualización LCD, avisos sonoros y comunicación serial.
- **Interfaz web (Python/FastAPI):** supervisión del estado y envío de comandos al Arduino a través del puerto serie.
- **Calibración de la balanza:** sketch independiente para obtener el factor de calibración de la celda de carga y el módulo HX711.
- **Análisis de señales:** script Python para visualizar la señal de peso durante la dispensación, aplicar un filtro Butterworth y observar su contenido frecuencial mediante FFT.
- **Documentación y diseño:** diagramas del sistema, plano de la estructura, lista de materiales y archivos del diseño electrónico de la PCB.

## Componentes principales

Los siguientes elementos aparecen en el firmware y la documentación del repositorio:

| Componente | Función |
|---|---|
| Arduino | Unidad de control del dispensador. |
| Celda de carga y módulo HX711 | Medición del peso del producto. |
| Servomotor | Accionamiento de la compuerta o mecanismo de salida. |
| Pantalla LCD I2C 16×2 | Visualización del peso, el umbral y mensajes del sistema. |
| Botones `UP`, `DOWN` y `START` | Ajuste del peso e inicio del proceso; `START` también permite realizar la tara mediante una pulsación prolongada. |
| Buzzer | Avisos sonoros de inicio y finalización. |

### Asignación de pines del firmware

| Señal | Pin Arduino |
|---|---:|
| HX711 `DOUT` | 2 |
| HX711 `CLK` | 3 |
| Botón `UP` | 4 |
| Botón `DOWN` | 5 |
| Botón `START` | 6 |
| Servomotor | 9 |
| Buzzer | 10 |

La pantalla LCD utiliza comunicación I2C. Verifica las conexiones y la dirección I2C configurada en el código antes de poner en marcha el hardware.

## Estructura del repositorio

```text
Dosificadora_Automatica_Agranel/
├── Programacion_Superior/
│   ├── Codigos/
│   │   ├── Arduino/
│   │   │   ├── Código_Fuente/
│   │   │   │   ├── main.ino
│   │   │   │   ├── funciones.cpp
│   │   │   │   └── funciones.h
│   │   │   ├── calibrador_balanza/
│   │   │   │   ├── calibrador.ino
│   │   │   │   └── README.MD
│   │   │   └── README.md
│   │   ├── Entorno/
│   │   │   └── Dosificadora.yml
│   │   └── Interfaz/
│   │       ├── server.py
│   │       └── README.md
│   └── Docs/
│       ├── Diagrams/img/
│       ├── Estructura_Física_Del_Proyecto/
│       ├── Materiales_Y_Componentes/
│       ├── arbol/
│       └── placa_pcb/
│           ├── imagenesPcb/
│           ├── placapcbbalanza/
│           └── README.md
└── Señales_y_Sistemas/
    └── análisisDeSeñales.py
```

### Documentación específica

- [Código y funcionamiento del sistema Arduino](Programacion_Superior/Codigos/Arduino/README.md)
- [Calibración de la balanza con HX711](Programacion_Superior/Codigos/Arduino/calibrador_balanza/README.MD)
- [Interfaz web de supervisión](Programacion_Superior/Codigos/Interfaz/README.md)
- [Diseño y fabricación de la PCB](Programacion_Superior/Docs/placa_pcb/README.md)

### Diagramas y archivos de diseño

Los diagramas disponibles se encuentran en `Programacion_Superior/Docs/Diagrams/img/`:

- [Diagrama de clases](Programacion_Superior/Docs/Diagrams/img/DiagramaClases.jpeg)
- [Diagrama de estados](Programacion_Superior/Docs/Diagrams/img/DiagramaEstados.jpeg)
- [Diagrama de estructura](Programacion_Superior/Docs/Diagrams/img/DiagramaEstructura.jpeg)
- [Diagrama de secuencia](Programacion_Superior/Docs/Diagrams/img/DiagramaSecuencia.jpeg)

El plano de la estructura física se encuentra en `Programacion_Superior/Docs/Estructura_Física_Del_Proyecto/` y la lista de materiales en `Programacion_Superior/Docs/Materiales_Y_Componentes/`.

## Software y librerías

### Firmware Arduino

El código utiliza las siguientes librerías:

- `LiquidCrystal_I2C`: control de la pantalla LCD I2C.
- `HX711`: lectura de la celda de carga.
- `Servo`: control del servomotor.

El firmware establece la comunicación serial a **115200 baudios**.

### Interfaz web

La interfaz está desarrollada en Python y utiliza:

- Python 3.11 (versión indicada por el entorno incluido).
- FastAPI.
- Uvicorn.
- PySerial.

El entorno Conda se describe en `Programacion_Superior/Codigos/Entorno/Dosificadora.yml`.

### Análisis de señales

El script `Señales_y_Sistemas/análisisDeSeñales.py` utiliza `pyserial`, `matplotlib`, `numpy` y `scipy` para capturar y representar las lecturas durante la dispensación. El código aplica un filtro digital Butterworth pasabajos y calcula la FFT de las muestras recientes.

## Preparación y ejecución

### 1. Preparar el Arduino

1. Instala el entorno Arduino IDE y las librerías `LiquidCrystal_I2C`, `HX711` y `Servo`.
2. Conecta la celda de carga al módulo HX711 y este al Arduino según la asignación de pines indicada.
3. Conecta el servomotor, los botones, el buzzer y la pantalla LCD.
4. Verifica el factor de calibración de la balanza. El firmware contiene actualmente el valor `410.459991`, pero debe comprobarse para cada montaje.
5. Abre el sketch principal ubicado en `Programacion_Superior/Codigos/Arduino/Código_Fuente/` y selecciona la placa y el puerto correspondientes.
6. Carga el programa en el Arduino.

**Importante:** en la copia del repositorio analizada, `main.ino` y `funciones.cpp` incluyen `Dispensador.h`, pero el archivo presente se llama `funciones.h`. Antes de compilar, unifica esos nombres; por ejemplo, cambia ambos `#include "Dispensador.h"` por `#include "funciones.h"`, o renombra el encabezado de forma consistente.

### 2. Calibrar la balanza

El sketch independiente está en `Programacion_Superior/Codigos/Arduino/calibrador_balanza/`. Cárgalo en el Arduino, abre el monitor serial a **9600 baudios**, realiza la tara sin carga y luego coloca un peso conocido. Introduce su valor en gramos cuando el programa lo solicite. El sketch calcula un factor que debe verificarse y trasladarse a la constante `FACTOR_CALIBRACION` del firmware principal.

### 3. Ejecutar la interfaz web

1. Crea y activa el entorno Conda descrito en `Programacion_Superior/Codigos/Entorno/Dosificadora.yml`, o instala en un entorno Python las dependencias `fastapi`, `uvicorn` y `pyserial`.
2. Conecta el Arduino por USB.
3. Abre `Programacion_Superior/Codigos/Interfaz/server.py` y ajusta la variable `PORT` al puerto serial que corresponda a tu equipo. En el archivo incluido aparece `/dev/ttyUSB0` como valor predeterminado; en Windows normalmente se utiliza un puerto `COM`.
4. Desde la carpeta `Programacion_Superior/Codigos/Interfaz/`, ejecuta:

   ```bash
   uvicorn server:app --host 127.0.0.1 --port 8000
   ```

5. Abre `http://127.0.0.1:8000` en el navegador.

La interfaz permite enviar las acciones de iniciar dispensación, cambiar el umbral y realizar tara. También incluye una opción para reiniciar los datos de inventario que maneja la propia interfaz.

### 4. Ejecutar el análisis de señales (opcional)

Instala las dependencias adicionales que utiliza el script:

```bash
pip install pyserial matplotlib numpy scipy
```

Ajusta el puerto serial definido en `Señales_y_Sistemas/análisisDeSeñales.py` (en el archivo actual aparece `COM3`) y ejecuta el script con Python. Este módulo escucha los mensajes `PROGRESO:` emitidos durante la dispensación.

## Comunicación serial

El firmware principal y la interfaz utilizan una comunicación serial a **115200 baudios**. Los comandos que el Arduino reconoce son:

| Comando enviado al Arduino | Acción |
|---|---|
| `START` | Inicia la dispensación. |
| `SET:<gramos>` | Cambia el umbral si está dentro del rango de 100 a 5000 g. |
| `TARE` | Realiza la tara de la balanza. |

Entre los mensajes que el firmware envía se encuentran:

| Mensaje | Información |
|---|---|
| `PESO:<valor>` | Lectura periódica del peso. |
| `UMBRAL:<valor>` | Umbral configurado. |
| `PROGRESO:<valor>` | Peso leído durante el proceso de dispensación. |
| `FINAL:<valor>` | Peso leído al finalizar. |
| `TARE:OK` | Confirmación de una tara solicitada por comunicación serial. |

## Consideraciones conocidas

- El factor de calibración depende de la celda de carga, el montaje y el módulo HX711 utilizados; no debe asumirse que el valor incluido será adecuado para cualquier equipo.
- El puerto serial debe coincidir con el asignado por el sistema operativo. Además, el Arduino, la interfaz web y el script de análisis no deben intentar utilizar simultáneamente el mismo puerto serial.
- El servidor web contempla el mensaje `DISPENSADO:` para registrar automáticamente una operación en el historial y descontarla del total restante. Sin embargo, el firmware Arduino incluido no emite actualmente ese mensaje: transmite `FINAL:` al terminar. Por ello, el registro automático y el cálculo del total restante requieren completar esa integración.
- El archivo `Dosificadora.yml` incluye las dependencias del servidor, pero no declara `matplotlib`, `numpy` ni `scipy`, requeridas por el script de análisis de señales.
- Los archivos de diseño, diagramas y documentos sirven como referencia del desarrollo; verifica sus versiones y correspondencia con el montaje físico antes de fabricar o modificar componentes.

## Integrantes

- Susann Baldiviezo
- Florencia Frigerio
- Jesús Ibarra
- Giovanna Tarifa
