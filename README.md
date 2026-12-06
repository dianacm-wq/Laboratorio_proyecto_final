# Prototipo de Cama Antisísmica (Zybo Z7)

**Asignatura:** Electrónica Digital II — Laboratorio (2026-2)  
**Universidad Nacional de Colombia**  

### Integrantes
* Ana Lucía Molina López
* Nicolás Ramírez González
* Diana Margarita Castillo

### Video de Demostración
> 🔗 **[Ver video de funcionamiento del sistema aquí](ENLACE_A_YOUTUBE_O_DRIVE)**

---

## Tabla de Contenido
1. [Descripción del Problema y Objetivos](#1-descripción-del-problema-y-objetivos)
2. [Marco Teórico y Fundamentos de Hardware](#2-marco-teórico-y-fundamentos-de-hardware)
3. [Arquitectura General del Sistema](#3-arquitectura-general-del-sistema)
4. [Hardware y Periféricos (PL - Vivado)](#4-hardware-y-periféricos-pl---vivado)
5. [Software Embebido (PS - ARM / Vitis)](#5-software-embebido-ps---arm--vitis)
6. [Pruebas y Resultados](#6-pruebas-y-resultados)
7. [Conclusiones](#7-conclusiones)
8. [Referencias](#8-referencias)

---

## 1. Descripción del Problema y Objetivos

### Contexto y Motivación
Durante eventos sísmicos nocturnos en edificaciones de gran altura, el tiempo de reacción de los ocupantes se reduce drásticamente y la evacuación rápida resulta inviable o peligrosa frente a la caída de mampostería y colapsos parciales. Este proyecto propone un sistema de **refugio *en sitio* automatizado** que detecta aceleraciones sísmicas en el plano horizontal y despliega de forma inmediata una cubierta protectora.

### Objetivo General
Diseñar, implementar e integrar el prototipo a escala de una cama antisísmica de cierre activo sobre la tarjeta **Digilent Zybo Z7** para verificar su funcionamiento mediante una plataforma de simulación vibratoria.

### Objetivos Específicos
* **Detección sísmica:** Adquirir y procesar datos de aceleración horizontal mediante el sensor triaxial **MPU6050** (interfaz I2C) discriminando umbrales de intensidad sísmica frente a vibraciones cotidianas.
* **Control híbrido (PS + PL):** Integrar al menos un núcleo **ARM Cortex-A9** (Zynq-7000) ejecutando software en **AMD Vitis** junto con lógica programable (**PL**) en **Vivado**.
* **Actuación y alerta:** Accionar el mecanismo de cierre rápido (servomotores / motores DC) y activar alertas visuales y sonoras (display de 7 segmentos **TM1637**, LEDs y buzzer) al superar el umbral crítico.
* **Validación experimental:** Verificar el comportamiento del sistema bajo distintos niveles de perturbación generados por una mesa vibratoria controlada.

---

## 2. Marco Teórico y Fundamentos de Hardware

Para facilitar la replicación de este prototipo, a continuación se detallan los principios de operación, protocolos de comunicación y consideraciones eléctricas de los módulos que integran el sistema.

### 2.1 Plataforma de Procesamiento: Digilent Zybo Z7 (Zynq-7000)
La tarjeta **Zybo Z7** se basa en el SoC (*System-on-Chip*) **Xilinx Zynq-7000**, el cual integra en un mismo encapsulado dos dominios complementarios:

1. **Processing System (PS — Procesador ARM Cortex-A9):**
   Es un procesador de arquitectura ARM capaz de ejecutar código secuencial en C/C++ (programado mediante **AMD Vitis**). Se encarga de las tareas de alto nivel: gestión de protocolos complejos (como I2C), procesamiento matemático (cálculo de magnitud de aceleración, calibración de peso) y toma de decisiones lógicas.
2. **Programmable Logic (PL — FPGA Artix-7):**
   Es una matriz de bloques lógicos configurables mediante lenguajes de descripción de hardware (**Verilog/VHDL** en **Vivado**). A diferencia del procesador, la FPGA ejecuta procesos en **paralelo real** con determinismo temporal estricto, ideal para generar señales PWM simultáneas, medir pulsos de microsegundos y controlar displays multiplexados sin sobrecargar la CPU.
3. **XADC (Xilinx Analog-to-Digital Converter):**
   Es un bloque analógico-digital dual de **12 bits** y hasta **1 MSPS** (*Mega Samples Per Second*) integrado dentro del silicio del Zynq. Permite leer señales analógicas externas a través del puerto **JXADC** de la Zybo Z7 y transferirlas directamente al procesador ARM o a la FPGA mediante buses internos.
   > ⚠️ **Nota de replicación (Niveles de voltaje):** Los pines digitales (Pmod) de la Zybo Z7 operan a **3.3 V** y no toleran 5 V directos. Por su parte, las entradas analógicas del puerto **JXADC** miden en un rango diferencial de **0 V a 1.0 V**; aplicar voltajes superiores satura la lectura o puede dañar el conversor.

### 2.2 Sensores y Acondicionamiento de Señal

#### A. Acelerómetro y Giroscopio Triaxial — MPU6050
* **Principio de funcionamiento:** Es una unidad de medición inercial (**IMU**) de 6 grados de libertad fabricada con tecnología **MEMS** (*Micro-Electro-Mechanical Systems*). Internamente posee estructuras capacitivas microscópicas que se desplazan ante una aceleración lineal, variando su capacitancia y generando una lectura digital proporcional en los ejes $X, Y, Z$ (expresada en unidades de gravedad, $g \approx 9.81\text{ m/s}^2$).
* **Comunicación:** Utiliza el bus serial síncrono **I2C** (líneas `SDA` y `SCL`) a 3.3 V, con dirección base `0x68` (cuando el pin `AD0` está a tierra). Entrega datos de 16 bits en complemento a dos por cada eje.

#### B. Sensor Ultrasónico de Distancia — HC-SR04
* **Principio de funcionamiento:** Opera por Tiempo de Vuelo (*Time-of-Flight*, ToF) acústico. Al recibir un pulso de disparo (por el pin Trig) de al menos 10 microsegundos, emite una ráfaga de 8 pulsos ultrasónicos a 40 kHz y pone en alto el pin Echo hasta recibir el rebote de la onda sonora.
* **Cálculo de distancia:** Sabiendo que la velocidad del sonido en el aire es aproximadamente 343 m/s, la distancia al objeto (presencia del usuario) se obtiene midiendo el ancho de pulso del pin echo en la FPGA.
* **Nota de replicación:** El HC-SR04 se alimenta a 5 V, por lo que su pin `ECHO` entrega 5 V. Es obligatorio usar un divisor de tensión o un *level shifter* antes de conectarlo a un pin de la Zybo Z7 (3.3 V).

#### C. Celda de Carga + Amplificador de Instrumentación AD620
* **Principio de la celda de carga:** Es un transductor electromecánico basado en **galgas extensiométricas** (*strain gauges*) dispuestas en configuración de **Puente de Wheatstone**. Cuando se aplica masa sobre la estructura de la cama, la deformación mecánica altera la resistencia eléctrica de las galgas, produciendo una diferencia de potencial muy pequeña (del orden de unos pocos **milivoltios**).
* **Acondicionamiento con AD620:** Debido a que el XADC no puede resolver variaciones de microvoltios directamente con buena relación señal-ruido, se utiliza el amplificador de instrumentación **AD620**, caracterizado por su alta impedancia de entrada y alto rechazo en modo común (**CMRR**). Su ganancia G se ajusta mediante una única resistencia externa (Rg) entre los pines 1 y 8 según la ecuación del fabricante: G = 1 + (49400/Rg).
* **Integración:** La señal amplificada (acondicionada al rango de 0V - 1V) ingresa al XADC de la Zybo Z7, permitiendo determinar si existen escombros en la cubierta de la cama luego de un terremoto.

### 2.3 Actuadores y Visualización

#### A. Servomotor — SG90
* **Principio de funcionamiento:** Es un actuador rotativo de posición con lazo de control interno (motor DC + caja reductora + potenciómetro de realimentación).
* **Control PWM:** Se controla mediante una señal de Modulación por Ancho de Pulso (**PWM**) con una frecuencia fija de **50 Hz** (período de $T = 20\text{ ms}$). El ángulo del eje ($0^\circ$ a $180^\circ$) depende del tiempo en alto ($t_{\text{on}}$) del pulso:
  * $t_{\text{on}} \approx 1.0\text{ ms}$ $\rightarrow$ Posición inicial ($0^\circ$ / cubierta abierta).
  * $t_{\text{on}} \approx 1.5\text{ ms}$ $\rightarrow$ Posición central ($90^\circ$).
  * $t_{\text{on}} \approx 2.0\text{ ms}$ $\rightarrow$ Posición final ($180^\circ$ / cubierta cerrada).
* **Nota de replicación:** Aunque la señal PWM de 3.3 V de la FPGA activa el control del servo sin problemas, la potencia (`VCC` 5 V) debe provenir de una fuente externa (regulador **LM2596**) compartiendo tierra común (`GND`) con la Zybo Z7.

#### B. Display de 7 Segmentos de 4 Dígitos — Módulo TM1637
* **Principio de funcionamiento:** Integra cuatro displays de 7 segmentos multiplexados junto con el circuito integrado controlador **TM1637**, que gestiona el barrido de dígitos y el control de brillo mediante PWM interno, ahorrando pines en la FPGA.
* **Protocolo de comunicación:** Emplea una interfaz serial síncrona de 2 hilos (`CLK` y `DIO`) similar a I2C pero **sin dirección de esclavo** y con transmisión de bits en orden **LSB-first** (bit menos significativo primero). Desde la PL (FPGA) se implementa una máquina de estados finitos (FSM) que genera las condiciones de *Start*, envío de comandos de configuración/datos, lectura de bit de reconocimiento (`ACK`) y *Stop*.

---

## 3. Arquitectura General del Sistema

El sistema se basa en una arquitectura híbrida (Hardware/Software) aprovechando las capacidades del SoC Zynq-7000.
*   **Processing System (PS):** El procesador ARM se encarga de la lógica de control, la comunicación I2C con el MPU6050, el procesamiento matemático (filtros y umbrales) y la gestión de la máquina de estados del sistema (abrir, cerrar, bloqueo). Se programa en C usando Vitis.
*   **Programmable Logic (PL):** La FPGA se encarga de las tareas de tiempo estricto y paralelismo. Genera las señales PWM para los servomotores (usando AXI Timers), gestiona el protocolo del display TM1637 y procesa el eco del sensor ultrasónico (usando módulos RTL personalizados).
*   **Comunicación PS-PL:** Se realiza a través del **AXI Interconnect**, mapeando los periféricos de la FPGA a direcciones de memoria específicas que el procesador ARM puede leer y escribir como si fueran registros.

---

## 4. Hardware y Periféricos (PL - Vivado)

El diseño en Vivado se estructuró mediante un *Block Design* (Diagrama de Bloques) donde se instancian los IPs de Xilinx y los módulos HDL personalizados, interconectados a través del bus AXI.

<!-- INSERTAR IMAGEN DEL DIAGRAMA DE BLOQUES DE VIVADO AQUÍ -->

### 4.1 Mapa de Direcciones (Address Editor)
El procesador ARM se comunica con la FPGA mediante direcciones de memoria asignadas en el *Address Editor*:

| Periférico | Dirección Base | Rango | Función en el Sistema |
| :--- | :--- | :--- | :--- |
| `axi_gpio_0` | `0x4120_0000` | 64K | Canal 1: 4 LEDs. Canal 2: 3 botones externos (Pmod JC). |
| `axi_gpio_1` | `0x4121_0000` | 64K | Canal 1: Motores DC (4 bits al puente H). |
| `axi_gpio_2` | `0x4122_0000` | 64K | Interfaz para el sensor MPU6050 (SCL/SDA por bit-banging). |
| `axi_gpio_3` | `0x4123_0000` | 64K | Canal 1: Datos para el display TM1637. Canal 2: Sensor ultrasónico. |
| `axi_timer_0` | `0x4280_0000` | 64K | Generación de PWM para Servo 1 (Pmod JE1). |
| `axi_timer_1` | `0x4281_0000` | 64K | Generación de PWM para Servo 2 (Pmod JE2). |
| `xadc_wiz_0` | `0x43C0_0000` | 64K | Lectura analógica de la galga (VAUX14). |

### 4.2 Módulos IP y RTL Personalizados
*   **ZYNQ7 Processing System:** Configurado para habilitar `M_AXI_GP0`, UART (para debug), y los puertos I2C emulados por GPIO.
*   **AXI GPIOs:** Utilizados para encapsular señales simples. Por ejemplo, el `axi_gpio_3` recibe un byte desde C y lo transmite al módulo RTL `display_tm1637_4d_0`, que se encarga de la máquina de estados del protocolo serial del display.
*   **AXI Timers:** Configurados en modo PWM. En el código C se configuran con un período de 20ms (50Hz) y un ancho de pulso variable entre 500us y 2500us.
*   **RTL `us_1_0`:** Módulo HDL encargado de generar el pulso de trigger y medir el ancho del pulso de eco del HC-SR04.
*   **RTL `display_tm1637_4d_0`:** Controlador que gestiona los tiempos de start/stop, ACKs y multiplexación del TM1637.

### 4.3 Top-Level Wrapper (`intento1_wrapper.v`)
El wrapper generado por Vivado conecta los puertos físicos de la Zybo Z7 con el Block Design. En el código Verilog se destacan las siguientes conexiones:
*   **Señales del PS:** Se exponen los puertos de memoria DDR (`DDR_*`), relojes y MIO (`FIXED_IO_*`).
*   **Señales del PL:** Se mapean los periféricos externos a los Pmods:
    *   `leds_4bits_tri_o` / `btns_4bits_tri_i`: Conectados a los LEDs y botones de la placa y Pmod.
    *   `motors_4bits_tri_o_tri_o`: Conexión al puente H para los motores.
    *   `servo1_pwm` / `servo2_pwm`: Salidas de los AXI Timers hacia los servos.
    *   `MPU6050_tri_io`: Pines bidireccionales (con buffers `IOBUF` instanciados) para emular el bus I2C.
    *   `tm_clk` / `tm_dio`: Salidas hacia el display TM1637.
    *   `Vaux14_0_v_p` / `v_n`: Entradas diferenciales del XADC para la galga.

---

## 5. Software Embebido (PS - ARM / Vitis)

El firmware desarrollado en C implementa un lazo de control principal (polling) con una base de tiempo de 1 ms (`usleep(1000)`), lo que permite manejar de forma no bloqueante los actuadores, los tiempos de espera y la lectura de sensores.

### 5.1 Estructura y Máquina de Estados
El sistema define cuatro estados principales para la cama: `ABIERTO`, `CERRANDO`, `CERRADO` y `ABRIENDO`. 
*   **Cierre (Sismo):** Se dispara cuando el acelerómetro detecta un nivel ≥ 3 (NIVEL_ALERTA) y el sensor ultrasónico detecta a una persona. Los servos van a 180° y los motores giran durante un tiempo calibrado (`T_CUPULA_MS`).
*   **Apertura:** Manual mediante el botón `BTN_ABRIR` (JC1) o tras un ciclo automático de prueba (`BTN_PRUEBA` en JC2).

### 5.2 Gestión de Sensores y Protección (Galga)
*   **Acelerómetro (MPU6050):** Se lee cada 50 ms. Se toma el pico de 10 lecturas (ventana de 0.5 s) para calcular la aceleración en cm/s² y asignar un nivel del 1 al 5.
*   **Ultrasonido:** Determina la presencia de personas. Si hay una persona, se "arma" el sistema para cerrar ante un sismo y además se hace parpadear los LEDs.
*   **Galga (XADC):** Actúa como un mecanismo de seguridad crítico. Si la cama está cerrada (o cerrándose) y detecta peso, establece una bandera de `bloqueado`. Esta bandera impide que los botones de ABRIR o PRUEBA funcionen, evitando que la cúpula aplaste a alguien. El bloqueo solo se libera presionando `BTN_RESET` cuando ya no hay peso.

### 5.3 Control de Actuadores
*   **Servomotores:** Se controlan escribiendo en los registros `TLR1` de los AXI Timers. Se implementó una función `servos_paso()` que mueve los servos gradualmente (de a 6 grados cada 10 ms) para evitar picos de corriente en la fuente.
*   **Motores DC (Cúpula):** Se controlan mediante `MOTOR_REG` (GPIO1). Se aplica una lógica de movimiento (`CUPULA_CERRAR` = 0x5, `CUPULA_ABRIR` = 0xA) y un frenado activo (`CUPULA_FRENO` = 0xF) para detener la inercia.
*   **Display TM1637:** Se envía un entero de 16 bits al GPIO3 (4 bits por dígito). El formato de visualización es `[nivel][aceleración]`. Si está bloqueado, muestra `----` parpadeando.

**Lógica de seguridad implementada en C:**
```c
// Fragmento representativo de la lógica de seguridad del sistema
if (peso && estado != ABIERTO && !bloqueado) {
    bloqueado = 1;
    prueba    = 0; // Cancela prueba automática
    xil_printf("BLOQUEADO: la galga detecta peso\r\n");
}
if ((pulsados & BTN_ABRIR) && (estado == CERRADO || estado == CERRANDO)) {
    if (bloqueado || peso) {
        xil_printf("ABRIR ignorado: bloqueado por la galga\r\n");
    } else {
        abrir(); // Solo abre si no hay peso
    }
}
