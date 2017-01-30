# Historial del desarrollo

## Introducción
En esta página se encuentra el historial/anecdotario del desarrollo. A modo de dejar documentada mi experiencia como desarrollador de un sistema. La idea es tener una especie de diario íntimo del proyecto donde se irán documentando, no sólo cuestiones específicas y técnicas del Hardware, Firmware y/o Software (HFS), sino también experiencias personales a modo de blog personal.

## Historial
### Primer commit con código (7 ene 2017)
En el día de la fecha, luego de 2 semanas (*o algo así*) de estar ~~codeando~~ escribiendo código, por fin llegó el día en que los repositorios tienen algo compilable. La API del Hardware está terminada y se empezó con el desarrollo de la implementación de IMOS. Falta mucho por delante y poco tiempo. Pero tengo la esperanza de que el código, al estar escrito en alto nivel (C++), haga que la segunda parte del firmware se escriba rápido y esté en funcionamiento para entes de la última semana de enero.

### Pseudo-Scheduler funcional (9 ene 2017)
El proyecto cuenta con 2 ó 3 features que están relacionadas con mediciones de tiempos o revoluciones, que además poseen un gran rango de variación. Esto hacía que se complique un poco el tema de las mediciones. Entonces se me ocurrio la ~~loca~~ idea de crear un pequeño cuasi-scheduler que tenga una lista de procesos y los ejecute cada cierto intervalo de tiempo y que se pueda cambiar ese intervalo de tiempo fácilemente. Entonces nacio la primer clase de IMOS `SystemClock` (nombre sujeto a cambios). 

Este módulo en particular es importante, ya que es transversal a los demás módulos que son individuales. Ya que el "Velocimetro" y el "Tacometro" seguro que utilizarán esta clase. Todavía falta decidir si la calse que se ocupará de la comunicación será transversal también o se utilizará un patron `MVC`, con *"V"* entre comillas, ya que no hay una *Vista* propiamente dicha. Entonce, si se decide encarar por es camino, habría una clase IMOS, que sería el controlador y el que haga la mayor capa de abstracción, el que haga el punto de enlace del back (firmware) con el front (la apk).

### Pruebas con el Hardware y Tacómetro (30 ene 2017)
Hasta el momento se hicieron pruebas sobre el hardware, corriendolo en la moto y haciendo mediciones de RPM y enlace bluetooth. Por medio del enlace bluetooth el Firmware nos daba su medición de RPM, satisfactoriamente, ya que podrían haberse ocurrido varios contratiempos. En especial, el ruido producido por el motor no logró hacer que se reseteara el µC ni se tuvo ningún problema con las funcionalidades probadas.
El proyecto avanza con un poco de demora, pero se está en condiciones de empezar a diagramar la aplicación para Android.

