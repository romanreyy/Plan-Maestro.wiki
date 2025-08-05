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

