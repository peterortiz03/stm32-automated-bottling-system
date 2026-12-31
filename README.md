# Sistema automatizado de llenado, pesaje y clasificación de botellas

**Ingeniería Mecatrónica · UNCUYO · 2026**

Prototipo físico de una línea automatizada de embotellado, controlada por tres microcontroladores STM32F103C8T6 que intercambian comandos y eventos mediante RS-485. Integra dosificación de líquidos, transporte, pesaje y clasificación por peso.

> **English summary:** Distributed embedded control system for automated bottle filling, weighing and sorting. Three STM32 microcontrollers communicate over RS-485. My main contributions were the communications subsystem, tank-level and dosing firmware, and system integration.

<p align="center">
  <img src="images/STM32_prototipo_transporte_y_dosificacion.gif" alt="Demostración real del transporte de botellas y la dosificación de líquidos" width="700">
</p>
<p align="center"><em>Prototipo físico: transporte y dosificación.</em></p>

**3 nodos STM32 · RS-485 · 6/6 compilaciones verificadas**

[Fotografía del montaje](images/montaje_completo_1.jpg) · [Video del proceso](https://drive.google.com/file/d/16ziQj0htBEQHr0au6mLrFx2Uhjh90Q3G/view?usp=sharing) · [Informe técnico](Informe%20Proyecto%20MyEP%20-%20Caprioli%2C%20Ortiz.docx) · [Registro de compilación](docs/COMPILACION_CV02.md)

## Objetivo

Coordinar las operaciones de una línea de llenado y clasificación mediante una arquitectura distribuida: cada nodo controla su etapa física y el maestro sincroniza el ciclo, supervisa eventos y comunica el estado a una PC.

## Mi contribución — Pedro Ortiz

- Desarrollo principal de la comunicación RS-485 entre los nodos.
- Desarrollo del nodo tanque: medición y control de nivel, dosificación y coordinación con el maestro.
- Integración y coordinación del sistema distribuido.
- Participación en el armado, construcción y pruebas del prototipo físico.

**Código representativo:** [firmware del tanque](Proyectos/tanque_final/Core/Src/main.c) · [comunicación RS-485 del tanque](Proyectos/tanque_final/Core/Src/rs485.c) · [definición del protocolo](Proyectos/maestro_final/Core/Inc/protocolo_rs485.h).

## Tecnologías

| Área | Tecnologías y recursos |
| --- | --- |
| Sistemas embebidos | STM32F103C8T6 (Blue Pill), C, STM32 HAL, STM32CubeIDE |
| Comunicaciones | RS-485, UART/USART, protocolo de tramas con CRC-8 |
| Sensado | HC-SR04, caudalímetro, celda de carga y HX711 |
| Actuación y control | Bombas, motor de cinta, servomotores, coordinación de eventos |

## Arquitectura y funcionamiento

![Diagrama de arquitectura distribuida](images/arquitectura-rs485.svg)

| Nodo | Responsabilidad | Esquema electrónico |
| --- | --- | --- |
| [Maestro](Proyectos/maestro_final/Core/Src/main.c) | Interpreta comandos de PC, consulta eventos y supervisa alarmas y tiempos de respuesta. | [Esquema](images/Esquema_nodo_maestro.png) |
| [Tanque](Proyectos/tanque_final/Core/Src/main.c) | Mide el nivel mediante HC-SR04 y cuenta pulsos del caudalímetro para dosificar el volumen solicitado. | [Esquema](images/Esquema_nodo_tanque.png) |
| [Cinta](Proyectos/Cinta_final/Core/Src/main.c) | Controla el motor, lee la celda de carga mediante HX711 y acciona tres servomotores. | [Esquema](images/Esquema_nodo_cinta.png) |

La cinta detecta una botella en posición; el maestro solicita la dosificación al tanque y, al recibir el evento de fin de llenado, habilita el pesaje. La cinta compara el peso con rangos configurados y utiliza colas FIFO para accionar los clasificadores.

El [protocolo RS-485](Proyectos/maestro_final/Core/Src/rs485.c) emplea tramas de 8 bytes: inicio, destino, origen, comando, dos bytes de parámetros, CRC-8 y fin. El maestro utiliza USART3 para el bus y USART1 para comunicarse con la PC.

## Resultados y limitaciones

- Se construyó un prototipo físico y se documentó su funcionamiento mediante videos, fotografías y esquemas.
- Se implementaron las secuencias de transporte, llenado, pesaje y clasificación, con supervisión de alarmas.
- La prueba básica de comunicación permite comprobar la respuesta de ambos nodos esclavos.

Se trata de un prototipo académico, no de una instalación industrial certificada. No se afirman métricas de rendimiento industrial, precisión de dosificación ni disponibilidad que no estén respaldadas por los ensayos documentados. El ciclo requiere calibrar la balanza y verificar la dosificación sobre el montaje físico.

## Compilación y verificación

Se compilaron los tres nodos en Debug y Release con STM32CubeIDE 2.1.1: **6 compilaciones, 0 errores y 0 advertencias**. La verificación cubrió compilación y enlace; no incluyó nuevos ensayos sobre las placas. Consultar el [registro de las seis compilaciones](docs/COMPILACION_CV02.md).

1. Abrir STM32CubeIDE e importar los tres proyectos desde [Proyectos/](Proyectos/) mediante **File → Import → General → Existing Projects into Workspace**.
2. Compilar individualmente cada firmware con **Build Project** y grabar la placa correspondiente mediante ST-LINK y SWD.
3. Verificar conexiones según los esquemas. Para la prueba inicial, mantener desconectada la alimentación de potencia de motores y bombas.
4. Conectar un adaptador USB-UART de 3,3 V a USART1 del maestro: 115200 baudios, 8N1, terminación CR o LF. Enviar un comando por vez.

| Comando | Respuesta esperada |
| --- | --- |
| `:MN` | Estado del maestro, p. ej. `MAESTRO: INACTIVO` |
| `:TP` | `RX <- TANQUE: PONG CORRECTO` |
| `:CP` | `RX <- CINTA: PONG CORRECTO` |

Estos comandos prueban la comunicación, no sustituyen la validación del ciclo completo.

## Documentación y créditos

- [Informe técnico original](Informe%20Proyecto%20MyEP%20-%20Caprioli%2C%20Ortiz.docx).
- [Repositorio grupal original](https://github.com/fcaprioli2004/proyecto_micro).
- [Firmware y configuración de los tres nodos](Proyectos/).

**Autores del proyecto:** Fausto Caprioli y Pedro Ortiz — Ingeniería Mecatrónica, Universidad Nacional de Cuyo.

Fausto desarrolló la línea de pesaje y clasificación, participó en la integración de la dosificadora y en la implementación de la comunicación RS-485, según su documentación original. La sección de contribuciones de este README describe específicamente el aporte de Pedro.

Este repositorio es un fork de presentación personal que conserva el historial del proyecto grupal. Se mantienen los avisos y condiciones de los componentes originales y de terceros; no se otorga una licencia nueva sobre el trabajo compartido.
