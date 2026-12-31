# Compilación del firmware — CV02

Se compiló la revisión `4c441efc5636b64b7c6e678dfbce4f36536d967f` en Windows con STM32CubeIDE **2.1.1** y el toolchain GNU para STM32 **14.3.rel1** incluido en la instalación. Se usó el modo headless, en un espacio de trabajo temporal. El contenido de los tres proyectos se verificó contra los blobs del commit antes de compilar.

| Proyecto STM32CubeIDE | Debug | Release |
| --- | --- | --- |
| `maestro_final` | Correcta | Correcta |
| `tanque_final` | Correcta | Correcta |
| `Cinta_final` | Correcta | Correcta |

Las seis configuraciones terminaron con 0 errores y 0 advertencias. La comprobación cubrió compilación y enlace. Las pruebas físicas de programación y funcionamiento no formaron parte de la ejecución.

En el esquema de cinta, los sentidos se cotejaron con USART3 y el GPIO RS-485 del firmware. PB10 (TX) acciona DI, RO alimenta PB11 (RX) y PB1 acciona DE y /RE.
