# Tank Battle Game Design Document

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Visión general

### Concepto

"Tank battle" es un juego de combate/battle royale multijugador mediante tanques futuristas, estilo hovercraft similar a los tanques AAT de Star Wars, en un entorno desertico/lunar con reminiscencias de la superficie marciana.

![node](https://static.wikia.nocookie.net/starwars/images/c/c9/AAT_BF2.png/revision/latest/scale-to-width-down/1000?cb=20170825000512|alt=AAT-Tank)

### Resumen de las mecánicas base

El juego se plantea como un Battle Royale clásico, de 1 a 10 jugadores en una arena generada de forma aleatoria. Cada jugador deberá luchar por eliminar a sus enemigos al y sobrevivir, solo uno puede quedar.

### Plataformas

El juego se puede jugar en cualquier dispositivo que disponga de un navegador Chrome, Firefox, Safari o Microsoft Edge en sus últimas versiones. En unas segunda etapa también distribuiremos versiones para PC Windows y Mac, y más adelante versiones nativas para dispositivos IOS y Android.

| Dispositivo/S.O. | Navegador | Versión testeada* |
| :--- | :--- | :---: |
| MacOS | Safari | 14.1.1 |
| MacOS | Google Chrome | 91.0.44 |
| MacOS | Mozilla Firefox | 88.0.1 |
| iPhone (IOS) | Safari | 14.6 |
| iPhone (IOS) | Chrome | 91.0.44 |
| iPAD (IOS) | Safari | 14.6 |
| iPAD (IOS) | Chrome | 91.0.44 |

> *Esta tabla contiene los dispositivos, navegadores y versiones donde se ha probado el juego, es posible que funcione en versiones ligeramente anteriores pero no se puede  garantizar.

### Influencias

> ***TODO: redactar***

## Modelo de negocio y forma de monetización

> ***TODO: redactar***

## Historia / contexto

> ***TODO: redactar***

## Gameplay

### Armas

* **Arma principal**: los tanques cuentan con un cañón laser, con una tasa de disparo elevada y un daño menor que el de las armas secundarias.

* **Armas secundarias**: se pueden recoger en la arena de juego. En primera fase se dispondrá de dos tipos de armas secundarias:
  * **Misiles**: Misiles guiados por calor. Persiguen al tanque asignado hasta que impactan contra este. No evitan obstáculos.

  * **Bombas de fragmentación**: Bomba de neutrones que se fragmenta en pequeñas bombas que se despliegan en un arco de 365º. Dispone de una mira que permite calibrar la distancia que alcanzarán las bombas fragmentadas.

### Escudos

* **Campo de fuerza**: el primer escudo defensivo del tanque es su campo de fuerza. Se extiende en forma de cúpula alrededor del tanque y lo protege contra todo tipo de amenazas. Una vez que se agota, por los disparos recibidos, no se regenera.

* **Chasis reforzado**: el chasis está reforzado contra impactos de armas. Puede recibir un número de disparos limitado que depende del tipo de arma empleada. Una vez que se destruye, el tanque es vulnerable a cualquier impacto.

### Controles del juego

En dispositivos de escritorio, el juego se controla mediante teclado y ratón. Los controles de juego en este caso son completamente personalizables desde el interfaz de ajustes del juego.

Los controles de juego, por defecto son:

| Acción | Controlador |
| :--- | :---: |
| Avanzar | W |
| Retroceder | S |
| Giro izquierda | A |
| Giro derecha | D |
| Control de la torreta | Ratón |
| Disparo arma principal | Botón izquierdo del ratón |
| Disparo arma secundaria | Botón derecho del ratón |
| Fijar tanque enemigo (misiles) | Tab |
| Ayuda de controles | Ctrl |
| Menú de pausa | Esc |

En dispositivos desktop también existe la posibilidad de controlar el tanque con un Gamepad. En el caso del gamepad, los controles son:

| Acción | Controlador |
| :--- | :---: |
| Movimiento del tanque | Joystick izquierdo |
| Control de la torreta | Joystick derecho |
| Disparo arma principal | Trigger derecho |
| Disparo arma secundaria | Trigger izquierdo |
| Fijar tanque enemigo | Trigger secundario izquierdo |
| Ayuda de controles | Botón sur del gamepad |
| Menú de pausa | Boton norte del gamepad |

En dispositivos móviles y tabletas el juego se controla mediante dos joysticks virtuales,
en la parte izquierda para mover el tanque y en la parte derecha para controlar la torreta. Así mismo hay en la parte derecha del interfaz botones para disparar el arma principal, el arma secundaria y fijar el tanque enemigo. También hay botones en la parte izquierda del interfaz para obtener la ayuda de controles y para acceder al menú de pausa.

![mobile-controls](https://user-images.githubusercontent.com/5584976/123794260-f1733580-d8e2-11eb-942a-254bc4c67447.png)
