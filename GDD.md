# Tank Battle Game Design Document

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Visión general](#visi%C3%B3n-general)
  - [Concepto](#concepto)
  - [Resumen de las mecánicas base](#resumen-de-las-mec%C3%A1nicas-base)
  - [Plataformas](#plataformas)
  - [Influencia](#influencia)
- [Modelo de negocio y forma de monetización](#modelo-de-negocio-y-forma-de-monetizaci%C3%B3n)
- [Historia / contexto](#historia--contexto)
- [Gameplay](#gameplay)
  - [Armas](#armas)
  - [Escudos](#escudos)
  - [PowerUps](#powerups)
  - [Controles del juego](#controles-del-juego)
- [Arte visual](#arte-visual)
  - [Nave](#nave)
    - [Armas secundarias: Bomba de átomos](#armas-secundarias-bomba-de-%C3%A1tomos)
    - [Arma secundaria: Lanzamisiles](#arma-secundaria-lanzamisiles)
    - [Power-Up: Regeneración de barrera](#power-up-regeneraci%C3%B3n-de-barrera)
    - [Power-Up: Aumento de velocidad](#power-up-aumento-de-velocidad)
  - [Escenario](#escenario)
- [UX/UI](#uxui)
  - [Pantallas e interfaces de usuario versión escritorio](#pantallas-e-interfaces-de-usuario-versi%C3%B3n-escritorio)
    - [Pantalla Menú Principal](#pantalla-men%C3%BA-principal)
    - [Pantalla de Créditos](#pantalla-de-cr%C3%A9ditos)
    - [Salas Públicas](#salas-p%C3%BAblicas)
    - [Salas Privadas](#salas-privadas)
    - [Pantalla de Configuración](#pantalla-de-configuraci%C3%B3n)
    - [Pantalla de Juego](#pantalla-de-juego)
  - [Pantallas e interfaces de usuario versión móvil](#pantallas-e-interfaces-de-usuario-versi%C3%B3n-m%C3%B3vil)
    - [Pantalla Menú Principal](#pantalla-men%C3%BA-principal-1)
    - [Pantalla de Créditos](#pantalla-de-cr%C3%A9ditos-1)
    - [Salas Públicas](#salas-p%C3%BAblicas-1)
    - [Salas Privadas](#salas-privadas-1)
    - [Pantalla de Configuración](#pantalla-de-configuraci%C3%B3n-1)
    - [Pantalla de Juego](#pantalla-de-juego-1)
- [Postmortem](#postmortem)
  - [David María Arribas](#david-mar%C3%ADa-arribas)
  - [Francisco Manuel González Gómez](#francisco-manuel-gonz%C3%A1lez-g%C3%B3mez)
  - [Daniel Muñoz Serrano](#daniel-mu%C3%B1oz-serrano)
  - [Consenso](#consenso)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Visión general

### Concepto

"Tank battle" es un juego de combate/battle royale multijugador mediante tanques futuristas, estilo hovercraft similar a los tanques AAT de Star Wars, en un entorno desertico/lunar con reminiscencias de la superficie marciana.

<p align="center">
    <img src="https://static.wikia.nocookie.net/starwars/images/c/c9/AAT_BF2.png/revision/latest/scale-to-width-down/1000?cb=20170825000512|alt=AAT-Tank" width="600"/>
</p>

### Resumen de las mecánicas base

<p>El juego se plantea como un Battle Royale clásico, de 2 a 20 jugadores en una arena generada de forma aleatoria. Cada
jugador deberá luchar por eliminar a sus enemigos y sobrevivir, solo puede quedar uno.</p>

 <p>Se lanzan a los jugadores a la aleatoria de forma totalmente esparcida y en igualdad de condiciones, con simplemente un tanque que puede moverse y disparar.
    A lo largo de la arena se distribuirán mejoras que otorgarán ventaja a aquel jugador que la recoja (boost de velocidad, armas secundarias con más daño…). El manejo del tanque junto con la gestión de estos recursos son el factor clave para poder alcanzar la gloria y ser el último con vida. ¿Podrás serlo tú?
</p>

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

### Influencia

* **Star Wars: Battlefront**: Juego de acción basado en el universo Star Wars en el que nos hemos inspirado para el diseño de tanques.
https://store.steampowered.com/agecheck/app/1237950/
* **Fortnite**: Uno de los juegos del género Battle Royale más famosos.
https://www.epicgames.com/fortnite/es-ES/home


## Modelo de negocio y forma de monetización

<p>Buscamos un modelo de negocios que se asemeje al "Freemium" donde se le ofrecería al usuario todo el apartado jugable
de forma totalente gratuita y una multitud de assets: modelos, texturas y sonidos para los tanques y las armas de acceso
premium</p>

<p>El videojuego contará con su propia moneda la cual únicamente se puede conseguir jugando o mediante microtransacciones</p>

<p>El usuario podrá acceder a ese apartado estético de dos formas:</p>

* **Oferta semanal**: Bloque semanal de assets aleatorios accesible únicamente con la moneda del juego

* **SeassonPass**: Al usuario se le ofrece un bloque de assets de manera trimestral a los que solo se puede tener acceso
mediante el pase de temporada. Si no se adquiere el pase de temporada el número de assets a los que se pueden optar se
disminuyen considerablemente.

<p>Otro apartado que tenemos en cuenta para obtener financiación es el Crowfunding, donde se le ofrecerán a todos los
usuarios que nos apoyen la beta anticipada del juego y un conjunto de skins limitadas en función del tamaño de la donación</p>

**Futuras naves**

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124351253-977fb200-dbf9-11eb-8faf-8477a91afe49.png" width="600"/>
</p>

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124351292-cd249b00-dbf9-11eb-9953-4d20d0932e2b.png" width="600"/>
</p>

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124351296-d3b31280-dbf9-11eb-8b0b-5b45baaca77b.png" width="600"/>
</p>

**Modelo de lienzo**

<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124348406-0ead4a00-dbea-11eb-9c91-5743c73377fe.JPG" width="600">
</p>

## Historia / contexto

Año estelar 3216, el universo vive en paz y armonía. Las viejas disputas entre especies por gobernar la galaxia son ya un recuerdo. Todo gracias a **Tank Battle**. Cada 10 años los campeones de cada facción disputan la supremacía de su especie en una batalla a muerte. Solo un superviviente conseguirá el premio.

## Gameplay

### Armas

* **Arma principal**: los tanques cuentan con un cañón laser, con una tasa de disparo elevada y un daño menor que el de las armas secundarias.

* **Armas secundarias**: se pueden recoger en la arena de juego. En primera fase se dispondrá de dos tipos de armas secundarias:
  * **Misiles**: Misiles guiados por calor. Persiguen al tanque asignado hasta que impactan contra este. No evitan obstáculos.

  * **Bombas de átomos**: Bomba de neutrones que se fragmenta en pequeñas bombas que se despliegan en un arco de 365º. Dispone de una mira que permite calibrar la distancia que alcanzarán las bombas fragmentadas.

### Escudos

* **Campo de fuerza**: el primer escudo defensivo del tanque es su campo de fuerza. Se extiende en forma de cúpula alrededor del tanque y lo protege contra todo tipo de amenazas. Una vez que se agota, por los disparos recibidos, no se regenera.

* **Chasis reforzado**: el chasis está reforzado contra impactos de armas. Puede recibir un número de disparos limitado que depende del tipo de arma empleada. Una vez que se destruye, el tanque es vulnerable a cualquier impacto.

### PowerUps

* **Duplicador de Velocidad**: se duplica por dos la velocidad del tanque durante 30 segundos

* **Escudo**: recupera el escudo completo del tanque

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
<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124351010-32778c80-dbf8-11eb-92a5-9a04bb8264c0.JPG" width="600"/>
</p>

## Arte visual

El arte del videojuego tiene una fuerte inspiración en videojuegos con temática de batalla espacial como Star Wars Battlefront. Además, un patrón que se repite en el diseño tanto de la interfaz como en la nave es el fuego. Este fue añadido como seña identificativa del juego para distinguirse de lo metálico/desgastado de juegos del estilo, y de paso, darle un toque más “edgy” al diseño.

### Nave

El jugador controlará un tanque de estilo hovercraft que irá flotando por la superficie. Este consta de un campo de fuerza transparente, un lanzamisiles y un cañón de disparo como armas de ataque y defensa. Se buscaron referencias de tanques espaciales como los de la franquicia de videojuegos de Star Wars. Estos son algunos ejemplos:

Referencia 1            |  Referencia 2
:-------------------------:|:-------------------------:
<img src="https://gyazo.com/c3979d4b9091c1266753690821861a58.png" width="450"/> |  <img src="https://gyazo.com/7001755d252b1fa120d746466c523d68.jpg" width="400"/>

Partiendo de esta base, se empezó abocetando la nave, creando varios diseños diferentes:

<p align="center">
  <img src="https://gyazo.com/7c9fc9c3c209fd8d353d110c77943a8b.png" width="600">
</p>

Después de eso, se eligió uno de los diseños anteriores para ser el definitivo. Una vez escogido, se escogió la paleta de colores y se pintó el diseño para trasladarlo más tarde a Blender para tenerlo como referencia:

<p align="center">
  <img src="https://gyazo.com/80d8bdd6147542e2eca0b64b3e0424e8.jpg" width="600">
</p>

Posteriormente, se empezó el modelado de la nave, siendo el modelo sin texturizado este:

<p align="center">
  <img src="https://gyazo.com/a5d5333b8e53ae0688d6237f0c8d439a.png" width="600">
</p>

Finalmente, se crearon las mallas de UVs y se procedió al texturizado de la nave. El resultado final de la nave es este:

<p align="center">
  <img src="https://gyazo.com/affa11d9fd57275e651ee3e7979c0c08.png" width="600">
</p>

#### Armas secundarias: Bomba de átomos

La primera arma secundaria es la bomba de átomos. Esta bomba es una granada que se fragmenta al explotar y al chocar con una superficie. Esta bomba simula un átomo que explota y sus componentes se esparcen hacia el enemigo:

<p align="center">
  <img src="https://gyazo.com/3344f889967d27be74a9d9543019a437.png" width="600">
</p>

#### Arma secundaria: Lanzamisiles

La segunda arma secundaria es el lanzamisiles. Cuando se tiene en su poder los misiles se pueden lanzar al enemigo si se fija el objetivo:

<p align="center">
       <img src="https://gyazo.com/7960eff9a33576e5bd5d2e572af8d90a.png" width="600">
</p>

#### Power-Up: Regeneración de barrera

El primer power-up que se ha querido añadir es un regenerador de barrera. Visualmente esta mejora es un pequeño modelo del campo de fuerza que tiene cada nave, por lo que es muy reconocible:

<p align="center">
  <img src="https://gyazo.com/9556a5a2271158294ed5c5c29e1a8847.png" width="600">
</p>

#### Power-Up: Aumento de velocidad

El segundo power-up que se ha querido añadir es un aumento de velocidad. Visualmente esta mejora es un velocímetro cuya flecha apunta a la velocidad máxima, indicando que has aumentado la velocidad considerablemente:

<p align="center">
       <img src="https://gyazo.com/b67275b4ed0ed59ec7ec17b6373ac6fd.png">
</p>

### Escenario

Estos son algunos de los escenarios generados aleatoriamente.

<p align="center">
    <img src="https://user-images.githubusercontent.com/5584976/123842726-63fb0a00-d911-11eb-8cc3-8d45a6791d1e.png" width="600">
</p>
<p align="center">
    <img src="https://user-images.githubusercontent.com/5584976/123842732-65c4cd80-d911-11eb-9da8-1f2fd41f586e.png" width="600">
</p>
<p align="center">
    <img src="https://user-images.githubusercontent.com/5584976/123842737-665d6400-d911-11eb-93b4-ae1f82f28fa1.png" width="600">
</p>
<p align="center">
    <img src="https://user-images.githubusercontent.com/5584976/123842738-66f5fa80-d911-11eb-8f57-cb32a2484e85.png" width="600">
</p>

## UX/UI

### Pantallas e interfaces de usuario versión escritorio

#### Pantalla Menú Principal

<p align="center">
  <img src="https://gyazo.com/e5d8eac019f2b515a49ad14a3498d875.png" width="600">
</p>

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124348779-503ef480-dbec-11eb-87c7-144aadb6377c.JPG" width="600"/>
</p>
<p>Se muestran las principales acciones y datos del jugador relacionadas con el juego en línea</p>

<p>El usuario podrá realizar las siguientes acciones:</p>

* Asignarse un nombre con el que los demás jugadores podrán identificarle en las partidas
* Seleccionar la partida (privada o pública)
* Unirse a una partida privada
* Navegar hacia la pantalla de Ajustes o de Créditos



#### Pantalla de Créditos

<p align="center">
  <img src="https://gyazo.com/6a4d5070aa37c71cb888ab7fcbd9455d.png" width="600">
</p>

<p>Se muestran al usuario todos los miembros del equipo y las tareas que han desarrollado en la creación del juego</p>

<p>El usuario podrá navegar hacia la pantalla del Menú Principal o de Créditos</p>

#### Salas Públicas

<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124349189-474f2280-dbee-11eb-9aee-e81beb66a86e.JPG" width="600">
</p>

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124349231-706fb300-dbee-11eb-88c3-b6a73baf8fba.JPG" width="600"/>
</p>

<p>Se muestran en una lista los nombres de todos los jugadores que estén conectados a esa partida que va a comenzar. Cuando en la sala
hay sufiecientes jugadores comenzará una cuenta atrás tras la que empezará la partida </p>

<p>El usuario podrá abandonar la sala para volver al Menú Principal y navegar hacia la pantalla de Créditos o Ajustes</p>

#### Salas Privadas

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124350036-88493600-dbf2-11eb-9ad3-013823d89ed9.JPG" width="600">
</p>

<p>Se muestran en una lista los nombres de todos los jugadores que estén conectados a esa partida que va a comenzar además
 del código de la partida para poder unirse. En el caso de que el usuario sea el host le aparecerán los ajustes de la partida
 (Dummies y Número de Armas) para personalizarlos</p>

<p>El usuario podrá abandonar la sala para volver al Menú Principal, navegar hacia la pantalla de Créditos o Ajustes y
 en el caso de que el usuario sea el Host tendrá activo el botón EMPEZAR para comenzar la partida cuando desee</p>


#### Pantalla de Configuración

<p align="center">
  <img src="https://gyazo.com/5cf3e245bb48969e6c28a27f9411fa66.png" width="600">
</p>

<p>Se muestran los principales ajustes del juego</p>

<p>El usuario podrá configurar el volumen (general, efectos de sonido y música) y personalizar las teclas asignadas para
las diferentes acciones de la partida (Arma Principal, Arma Secundaria, Fijar Enemigo, Abrir Ayuda, Abrir
Pausa, Acelerar, Marcha Atrás, Rotar el Tanque hacia la Derecha y Rotar el Tanque hacia la Izquierda) y navegar
hacia la pantalla de Menú Principal o Créditos</p>

#### Pantalla de Juego

<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124350551-9482c280-dbf5-11eb-982a-0c0f067e707d.JPG" width="600"/>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124350539-83d24c80-dbf5-11eb-95cd-99da18b0ab2f.JPG" width="600"/>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124350501-538aae00-dbf5-11eb-8354-d839723a04f4.JPG" width="600"/>
</p>


<p>Al usuario se le muestra información acerca de los jugadores que quedan vivos en la partida, el estado de salud de su
campo de fuerza y vida al lado de un mini mapa que lo ubica dentro del escenario, balas restantes hasta que se cancele el disparo
 y la salud del campo de fuerza y de la vida de los tanque enemigos que tenga en el campo de visión.</p>

<p>El usuario tiene la opción de abrir la ayuda contextual donde se le recuerdan los diferentes controles y mecánicas
que tiene en la partida</p>

<p>También tiene la opción de abrir el menú de pausa donde podrá abandonar la aprtida sin necesidad de terminarla</p>
<p>En el caso de que el jugador muera pasará al modo espectador donde tendrá acceso a las cámaras de los demás jugadores
que siguen vivos pudiendo alternar entre todas ellas</p>

### Pantallas e interfaces de usuario versión móvil

#### Pantalla Menú Principal

<p align="center">
  <img src="https://gyazo.com/45b424b5f6e0c5c3deb142094bfecba0.png" width="600">
</p>

<p>Se muestran las principales acciones y datos del jugador relacionadas con el juego en línea</p>

<p>El usuario podrá realizar las siguientes acciones:</p>

* Asignarse un nombre con el que los demás jugadores podrán identificarle en las partidas
* Seleccionar la partida (privada o pública)
* Unirse a una partida privada
* Navegar hacia la pantalla de Ajustes o de Créditos

#### Pantalla de Créditos

<p align="center">
  <img src="https://gyazo.com/f65f7b23f0bf2fc5235993f84c6b2c9c.png" width="600">
</p>

<p>Se muestran al usuario todos los miembros del equipo y las tareas que han desarrollado en la creación del juego</p>

<p>El usuario podrá navegar hacia la pantalla del Menú Principal o de Créditos</p>

#### Salas Públicas

<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124350976-fe9c6700-dbf7-11eb-8062-b30109bb5b6c.JPG" width="600">
</p>

<p align="center">
    <img src="https://user-images.githubusercontent.com/43583536/124350982-0b20bf80-dbf8-11eb-9753-980261abae12.JPG" width="600"/>
</p>

<p>Se muestran en una lista los nombres de todos los jugadores que estén conectados a esa partida que va a comenzar. Cuando en la sala
hay sufiecientes jugadores comenzará una cuenta atrás tras la que empezará la partida </p>

<p>El usuario podrá abandonar la sala para volver al Menú Principal y navegar hacia la pantalla de Créditos o Ajustes</p>

#### Salas Privadas

<p align="center">
  <img src=" https://gyazo.com/f645e569e1df5a474c039b972647df19.png" width="600">
</p>

<p>Se muestran en una lista los nombres de todos los jugadores que estén conectados a esa partida que va a comenzar además
    del código de la partida para poder unirse.</p>

<p>El usuario podrá abandonar la sala para volver al Menú Principal, navegar hacia la pantalla de Créditos o Ajustes y
    en el caso de que el usuario sea el Host tendrá activo el botón EMPEZAR para comenzar la partida cuando desee</p>

#### Pantalla de Configuración

<p align="center">
  <img src="https://gyazo.com/e990974374afb1059077dbf3d8eed974.png" width="600">
</p>

<p>Se muestran los principales ajustes del juego</p>

<p>El usuario podrá configurar el volumen (general, efectos de sonido y música), modificar los parámetros de las partidas
  privadas en las que sea el host y navegar hacia la pantalla de Menú Principal o Créditos</p>

#### Pantalla de Juego

<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124351010-32778c80-dbf8-11eb-92a5-9a04bb8264c0.JPG" width="600">
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124351030-4de29780-dbf8-11eb-83bd-a58682df00a0.JPG" width="600">
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/43583536/124351037-62bf2b00-dbf8-11eb-8b3f-78402d91ca0f.JPG" width="600">
</p>

<p>Al usuario se le muestra información acerca de los jugadores que quedan vivos en la partida, el estado de salud de su
campo de fuerza y vida al lado de un mini mapa que lo ubica dentro del escenario, balas restantes hasta que se cancele el disparo
 y la salud del campo de fuerza y de la vida de los tanque enemigos que tenga en el campo de visión.
 También tiene distribuidos a lo largo de la parte baja-media de la pantalla los botones con los que podrá abrir la ayuda
 contextual, la pausa, fijar a un enemigo y disparar las armas.</p>

<p>Para activar el joystick de movimiento el usuario deberá pulsar cualquier parte de la mitad izquierda
de la pantalla, mientras que para activar el de apuntado, debera pulsar la parte derecha.</p>

<p>La ayuda contextual recuerda al usuario los diferentes controles y mecánicas que tiene en la partida</p>

<p>En el menú de pausa podrá abandonar la partida sin necesidad de terminarla.</p>

<p>En el caso de que el jugador muera pasará al modo espectador donde tendrá acceso a las cámaras de los demás jugadores
que siguen vivos pudiendo alternar entre todas ellas</p>

## Postmortem
 
### David María Arribas  
 
- ¿Qué ha ido bien?  
  - El trabajo en equipo ha sido correcto, todos los miembros han respondido adecuadamente.
  - El juego es muy jugable y adictivo.
  - Se han perseguido los objetivos planteados originalmente.
  - Estética cuidada.
 
- ¿Qué se debería mejorar?
  - Algunos detalles del videojuego se podrían haber mejorado, el multi idioma por ejemplo.
  - A veces el stress, la prisa, nos han hecho tener que rehacer algunos elementos.
  - Algo de falta de organización de proyecto.
 
### Francisco Manuel González Gómez
 
- ¿Qué ha ido bien?  
  - Todos hemos trabajado lo suficiente para que al final de proyecto no hubiera imprevistos ni retrasos.
  - Se ha conseguido un juego bastante disfrutable para jugar entre amigos, el objetivo habitual para un juego multijugador
  - Ha sido un acierto optar por una estética más simple y enfocarnos en la jugabilidad.
  - El resultado final del videojuego es bastante parecido a lo que buscábamos, tanto a nivel visual como de jugabilidad.
 
- ¿Qué se debería mejorar?
  - No se han podido explotar al máximo las redes sociales, en parte ocasionado por la falta de interacción con otros grupos de trabajo.
  - Quizás se ha ido dejando un poco de lado el peso del proyecto, sobre todo los primeros meses del segundo cuatrimestre.
  - El uso de Trello para la organización al final ha sido casi inexistente, nos hemos ido guiando nosotros mismos, pero no se ha actualizado esta herramienta de organización.
 
### Daniel Muñoz Serrano
 
- ¿Qué ha ido bien?  
  - La comunicación entre los componentes del grupo ha sido muy buena, siempre que se necesitara ayuda en cualquier aspecto de la práctica había alguien dispuesto a ayudar
  - La idea del juego se dejó zanjada al principio lo que facilitó la hora de desarrollarlo
  - El resultado final se asemeja muchísimo a la propuesta inicial
  - Las fechas límite de los objetivos se han ido cumpliendo a tiempo en su gran mayoría
 
- ¿Qué se debería mejorar?
  - La guía de trello no se ha utilizado apenas, se marcaban los objetivos, pero no ha habido un seguimiento constante.
  - Se comenzó la práctica más tarde de lo deseado ya que los primeros meses del semestre se abandonó un poco el trabajo.
 
### Consenso
 
- ¿Qué ha ido bien?  
  - La comunicación entre los miembros del equipo.
  - El juego resultante es tal y como lo esperábamos.
  - La estética cumple los objetivos iniciales.
 
- ¿Qué se debería mejorar?
  - La organización de proyecto, hay herramientas como Trello que podrían haberse usado mejor.
  - Haber comenzado antes a trabajar en el proyecto.
