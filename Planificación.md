# Planificación del desarrollo

## Firmware
El Firmware está planificado para estar listo a fines de enero 2017, contemplando las pruebas funcionales en una moto. Para ello, se ha separado el desarrollo en dos partes, la **API del Hardware** y la **Implementación de IMOS**.

* **API del Hardware:** consta casi completamente de código escrito en lenguaje C. Tiene la intención de abstraer las funcionalidades de forma genérica del microcontrolador `ATmeaga328P` que se utiliza en el proyecto. Esta API, al abstraer de forma genérica algunas funcionalidades del micro, puede ser fácilmente adaptable a otros proyectos. Si bien, algunas funcionalidades fueron *"restringidas"* a cuestiones específicas del proyecto IMOS, esto no impide que puedan ser *recicladas* para otros proyectos.

* **Implementación de IMOS:** escrita en C++, describe y rejunta la implementación propiamente dicha de IMOS. En primer lugar tiene una clase `HardwareAPI` que es un wrapper de la API escrita en C. Así las diversas clases que controlan funciones específicas del proyecto, pueden tener acceso a ella en puro C++. Aprovechando las potencialidades de un lenguaje orientado a objetos. Lo cual supone, también, mayor velocidad en el desarrollo.

Aquí se deja una pequeño concepto gráfico del Firmware:

[![IMOS Firmware concept](https://s30.postimg.org/xg4kcdigt/IMOS_Firmware_concept.png)](https://s30.postimg.org/6v21gtg3l/IMOS_Firmware_concept.png)

**NOTA:** El Firmware tiene un **deadline** para la última semana de enero 2017. De no ser así, el proyecto se verá en un retraso.

## Software
El Software será una aplicación de Android (apk), y ésta también tendrá 2 etapas principales y tiene la siguiente agenda:

1. **Backend/funcionalidades:** Esta primer etapa está planificada para empezar la última semana de enero 2017 y constará de los siguientes items:
  1. Comunicación bluetooth.
  2. Lectura en RAW de paquetes.
  3. Implementar funcionalidades y calculo de estadísticas.
  4. Hacer testeos funcionales.
2. **Frontend:** Esta etapa está prevista para la primera/segunda semana de febrero.
  1. Montar una interfaz gráfica con framework libgdx.
  2. Generar los menús y desplegar las funcionalidades.
  3. Hacer todos los testeos posibles y recopilar experiencias de usuario.

## Presentación
A fines de febrero 2017 se presentará el proyecto bajo tribunal en marco de "Proyecto final" para la carrera de Técnico Superior en Informática Aplicada en [UTN-INSPT](http://inspt.utn.edu.ar/)

## Futuro del proyecto
No se le dará mucho mantenimiento al HFS luego de la presentación del proyecto final. Por ello, como proyecto de Sotfware/Firmware/Hardware Libre, invito a todo aquel que quiera a hacer un fork o contribuir a continuar con este proyeto u aportar durante su desarrollo.
