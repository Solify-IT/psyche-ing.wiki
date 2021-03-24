# Manual de arquitectura


## Introducción

Este manual de arquitectura sera la guía principal para el sistema "PSYCHE-ING" que sera desarrollado durante el semestre Feb-Junio 2021. En el transcurso del semestre se ira actualizando mientras se encuentre más información necesaria o modificaciones en la visión de la arquitectura del sistema. El objetivo del manual es poder resolver dudas acerca del sistema y ser una fuente de información para todas las dudas relacionadas al sistema y su funcionalidad.

El manual tendrá enlaces a otras secciones de la wiki relacionadas a la arquitectura. Ademas, tendrá una explicación de porque cada decisión relacionada con la arquitectura del sistema fue tomada.

## Atributos de calidad

Los atributos de calidad o requisitos no funcionas más importantes que deben ser cumplidos son:

* Security
  * Implementación de acceso basado en roles para que cada usuario del sistema tenga distintos privilegios de acuerdo a sus funciones y proteger la información privada de los pacientes.
* Modifiability
  * Facilidad de hacer cambios sin tener que dedicar mucho tiempo ni esfuerzo y a la vez teniendo una probabilidad muy baja de que estos cambios provocan un defecto.
* Usability
  * Permitir al usuario navegar por el sistema de una forma fácil de comprender, intuitiva y sencilla de recordar. 
* Availability
  * El sistema deberá estar disponible en la gran mayoria del año. Se debera implementar mecanismos que pueda restablecer el servicio en el caso de que el ambiente de produccion llegara a fallar.
  * En el caso de tener una conexion no estable debera poder utilizar datos guardados en cache para seguir operando mientras se restablece la conexion.


## Backend

Para la arquitectura de backend o del lado del servidor de este sistema se utilizara el patron de arquitectura de capas "Clean Architecture" por Robert C. Martin. Se recomienda leer sobre esto en el siguiente articulo: 

[Clean Coder Blog - The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)


La estructura de directories del proyecto seguira la siguiente estructura:

![](https://i.imgur.com/O2zuQAj.png)

Donde las capas represantas por diferentes arriba a abajo son:
* Capa 4: En esta capa estan todos los "detalles" remplazables. Como todo lo correspondiente a la base de datos y el framework que se utilizaria.
* Capa 3: Convierte los datos entre la capa 4 y capa 2 + capa 3 de la forma mas conveniente. Ninguna capa abajo de esta debe conocer nada sobre la base de datos.
* Capa 2: Contiene reglas de negocio especificas de la aplicacion. Encapsula e implementa los casos de uso del sistema. Esta capa no debe ser afectada por la base de datos, el UI, o el framework.
* Capa 1: Contiente reglas de negocio de la empresa. En esta capa, se encontraran entidades que pueden ser objetos o estructuras de datos con funciones. Son los menos probables de cambiar cuando algo externo cambia.



### Controllers y Presenters
En la capa 3, se convertiran los datos de la forma mas conveniente utilizando el siguiente pipe:

![](https://i.imgur.com/cPAJiOT.png)


Para ver esto mas a detalle, se recomienda leer el siguiente articulo de controllers y presenters en Clean Architecture: 

[Implementing Clean Architecture - Of controllers and presenters](http://www.plainionist.net/Implementing-Clean-Architecture-Controller-Presenter/)


## Frontend
### Single Page Application

La estrategia inicial era diseñar el sistema de una manera tradicional, utilizando una "multiple-page application". Esto es una aplicacion que divide el sistema en "paginas" y realiza una peticion completa en cada una.

Sin embargo, se ha hecho una tendencia utilizar "Single Page Applications". Estas son aplicaciones en las que solo se carga una seccion utilizando maneras de comunicacion asincronas como AJAX. De esta forma, en vez de cambiar de "pagina" se cambia de "vista" y no es necesario hacer una peticion completa de nuevo ya que solo se cargaria la seccion que cambia.

En la siguiente imagen se puede ver la comparacion:
![](https://dzone.com/storage/temp/13596577-traditional-and-spa.jpg)

#### Ventajas
* Rapido y responsivo
* Permite guardar datos en cache. Estos datos pueden utilizarse si el usuario no tiene conexion o tiene una conexion lenta. Posteriormente, los datos locales son sincronizados ya que se restablece la conexion
* Puede mejora la experiencia de usuario
* Facilita el desarrollo y debugging

#### Desventajas
* Debido a que solo se utilizaria una url de pagina normalmente es dificil que motores de busqueda como Google encuentran paginas asi. En el caso de PSYCHE-ING, esto no nos afecta ya que su uso sera interno y no publico
* Como solo se guarda una pagina en el historial del navegador, si el usuario le da retroceder al navegador no volveria al "estado" anterior de la aplicacion. Existen formas de solucionar este problema, pero si no se hace puede afectar en la usabilidad y en la experiencia de usuario
* Mas susceptible a Cross-Site Scripting (XSS) attacks
* Requiere de JavaScript activado

#### ¿Cual se usara?
Haciendo esta comparativa y analizando los atributos de calidad necesarios para este sistema, **se ha decidido utilizar Single Page Application** ya que esta cumple con los atributos de Usability y Modifiability. El unico atributo que puede ser afectado por esta decision es Security. Para esto, es sumamente importante tener validaciones desde el lado del servidor.

#### Arquitectura general con SPA

![](https://i.imgur.com/WY4ANKP.png)


## Technology Stack

El stack tecnologico que se utilizara actualmente en detalle se puede encontrar en la siguiente página:

[PSYCHE-ING Technology Stack](https://github.com/Solify-IT/psyche-ing/wiki/Technology-Stack)


# Configuración de ambiente de desarrollo
La guia para la Configuración de ambiente de desarrollo se puede encontrar en la siguiente página:

[Configuración de ambiente de desarrollo](https://github.com/Solify-IT/psyche-ing/wiki/Configuraci%C3%B3n-de-ambiente-de-desarrollo)

## Referencias
[Clean Coder Blog - The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

[A Comparison of Single-Page and Multi-Page Applications](https://dzone.com/articles/the-comparison-of-single-page-and-multi-page-appli)

[Implementing Clean Architecture - Of controllers and presenters](http://www.plainionist.net/Implementing-Clean-Architecture-Controller-Presenter/)
