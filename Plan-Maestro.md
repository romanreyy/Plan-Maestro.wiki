# Videojuego de Estrategia por Turnos basado en T.E.G.

Este proyecto consiste en el desarrollo de un videojuego de estrategia por turnos para PC en Java, inspirado en el clásico juego de mesa T.E.G. Los jugadores deberán conquistar territorios, usar poderes especiales y cumplir objetivos secretos.

---

## Contenido

- [1. Introducción](1_Introduccion.md)
- [2. Descripción de la Propuesta](2_Descripcion_Propuesta.md)
- [3. Temas a Investigar](3_Temas_Investigar.md)
- [4. Aportes](4_Aportes.md)

## 1. Introducción

### 1.1 Objetivo

El objetivo del proyecto es desarrollar un videojuego de estrategia por turnos para PC en Java, inspirado en el clásico juego de mesa T.E.G. El juego consistirá en conquistar territorios en un mapa mundial a través de tácticas de combate, gestión de tropas y uso de poderes especiales. Cada jugador tendrá un objetivo secreto individual, cuya realización determinará la victoria, como ocurre en el juego de mesa original.

El juego se podrá jugar tanto de forma local como en línea. Esto permitirá a los jugadores competir desde diferentes dispositivos en una misma partida.

### ¿Qué es T.E.G.?

T.E.G. (Táctica y Estrategia de la Guerra) es un juego de mesa argentino basado en Risk, donde:

- El mundo está dividido en territorios y continentes.
- Cada jugador recibe un objetivo secreto (como conquistar Asia y América del Sur, eliminar a otro jugador, etc.).
- Las batallas se resuelven por tiradas de dados.
- Por turnos, los jugadores reciben tropas, refuerzan territorios y atacan a sus oponentes para cumplir su objetivo.

Nuestro juego digital conserva esa esencia, pero agrega elementos originales como habilidades de personajes y una tienda de poderes.

Algo asi se vería el juego en la pantalla de partida, con el objetivo abajo que se pueda desplegar, el menú arriba a la izquierda, las tropas abajo a la izquierda para ver cuántas te quedan y más funcionalidades, arriba a la derecha el botón para atacar, y el icono abajo a la derecha con la funcionalidad de ver el perfil de tu jugador con el lore, habilidades, etc.

Algo así se vería el menú principal pero en formato horizontal.

### 1.2 Alcance

#### Alcance Mínimo:

- Juego base de T.E.G. digitalizado: mapa con territorios, batallas por turnos, refuerzos, y ocupación.
- Elección de personajes con lore y habilidades especiales.
- Implementación de objetivos individuales por jugador.
- Interfaz 2D con sprites y controles básicos.
- Modo local multijugador por turnos.
- Modo multijugador online.

#### Alcance Deseable:

- Tienda de poderes (doble turno, refuerzos instantáneos, bloqueo, etc.).
- Sistema de puntos o logros.
- Animaciones simples y efectos de sonido.
- Guardado y carga de partidas.

## 2. Descripción de la Propuesta

### 2.1 Mecánicas

#### Turnos:

1. Refuerzo: tropas según territorios o continentes.
2. Despliegue: distribución de tropas.
3. Ataque: territorios enemigos adyacentes.
4. Uso de poder especial: si está disponible.
5. Fin del turno.

#### Combates:

- Sistema de comparación numérica influenciado por tropas y poderes.

#### Tropas:

- Sin atributos individuales, pero clave su cantidad y colocación.
- Posible sistema de mejoras en el futuro.

### 2.2 Técnicas de trabajo

- Lenguaje: Java SE 17
- Framework: LibGDX
- Control de versiones con Git
- Arquitectura cliente-servidor
- Desarrollo iterativo: motor base → personajes → red → tienda → pulido

### 2.2 Gráficos o bocetos ilustrativos

- Mapa del mundo dividido en territorios.
- Sprites para tropas y efectos.
- Menú inicial y selección de personaje.
- Vista top-down del mapa con alfileres de colores.
- Colores diferenciados por jugador.

### 2.3 Controles y jugabilidad

- Interacción con mouse.
- Clic izquierdo para seleccionar, atacar, desplegar.
- Menús contextuales.
- Interfaz clara y adaptada a turnos.
- Indicadores visuales para acciones posibles.

## 3. Temas a Investigar

- LibGDX: arquitectura y renderizado 2D.
- Sprites y animaciones.
- Integración de sonido.
- Uso de Git en trabajo colaborativo.

## 4. Aportes

- Versión digital moderna de T.E.G.
- Personajes con habilidades y lore.
- Objetivos secretos como mecánica central.
- Tienda de poderes para profundidad estratégica.
- Estilo 2D con animaciones y sonidos.

### 🧠 Decisiones de Diseño

#### Elección del motor y lenguaje
Se eligió **Java SE 17** con **LibGDX** por los siguientes motivos:

- LibGDX permite trabajar en 2D fácilmente, ofrece soporte para audio, entrada/salida y es ideal para un juego por turnos.

#### Inspiración en T.E.G.
Se buscó recrear la esencia del juego de mesa **T.E.G.**, agregando elementos diferenciadores:

- Habilidades únicas por personaje.  
- Lore narrativo individual por jugador.

#### Diseño de interfaz
- Se optó por una vista **top-down** para facilitar la estrategia.
- Se usaron colores brillantes y contraste para identificar zonas controladas.
- La interfaz está orientada al mouse, pensando en la accesibilidad para nuevos jugadores.

#### Tematización nacional
Se decidió utilizar **temas relacionados con Argentina** en personajes, territorios y ambientación para generar una mayor **inmersión del usuario en el contexto local**.

#### Diseño de objetivos desplegables
Se implementaron **objetivos desplegables** dentro del mapa de juego para mejorar la visibilidad y el acceso a la información del objetivo en cualquier momento de la partida.

---

### ⚙️ Mecánicas Implementadas

#### Menús y pantallas
- **Menú principal**: funcional y adaptado a pantalla completa.
- **Menú de ajustes**: permite gestionar sonido e interfaz (*próximamente*).
- **Menú de selección de personajes**: con cartas de personajes y su lore.
- **Mapa de juego**: con la zona del objetivo desplegable y el identificador del personaje elegido.

---

