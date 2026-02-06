JAVA
Pokemon

Clases Abstractas e Interfaces
Un fanático de Pókemon desea implementar para el modelado de un videojuego los diferentes ataques de cada una de estas criaturas. 
Para ello, cuenta con una clase abstracta llamada Pokemon, la cual posee los atributos: num_pokedex, nombrePokemon, pesoPokemon, sexo, temporadaQueAparece y tipo, 
e implementa métodos para los ataques comunes que suele tener la mayoría, entre ellos se encuentran: atacarPlacaje(), atacarArañazo() y atacarMordisco(). 
Sin embargo, este fanático también desarrolló una serie de interfaces para contemplar los ataques de Pókemons de cierto tipo: 

• IElectrico: con los métodos atacarThunderShock(),atacarThunderPunch(), atacarRayo(), atacarRayoCarga(). 
• IPlanta: con los métodos atacarParalizar(), atacarDrenaje(), atacarHojaAfilada(), atacarLatigoCepa(). 
• IFuego: con los métodos atacarFirePunch(), atacarAscuas(), atacarFlamethrower(). 
• IAgua: con los métodos atacarHidrobomba(), atacarWatherGun(), atacarBubble(), atacarHidropulso(). 

A partir de estas interfaces, el Pokefanático desea crear las clases que manejen a los personajes principales del videojuego, los cuales son los pokemons starters de la primera temporada 
(Charmander, Bulbasaur y Squirtle) y Pikachu; para ello tener en cuenta que: Charmander es de tipo fuego, Bulbasaur es de tipo planta, Squirtle es de tipo agua y Pikachu de tipo eléctrico. 
Una vez implementadas la clase abstracta e interfaces, sobrescribir los métodos correspondientes para adaptarlos a cada Pókemon mostrando un mensaje en pantalla que indique qué pókemon 
es y qué ataque está realizando, por ejemplo: “Charander usó Ascuas” o “Pikachu usó placaje”. 
Luego de realizar lo mencionado, crear las instancias necesarias y llamar a cada uno de los métodos de cada Pokemon. 



- Primero hacemos una clase abstracta, porque los pokemons tienen atributos en comun, o sea nombre, sexo, numero, temporada, etc. Esto sirve para que los pokemons puedan heredar. 
Dentro de la clase colocamos todos sus atributos.

- También nos pide que todos los pokemons tengan 3 ataques. Una clase abstracta también permite tener métodos abstractos, por lo cual abajo hacemos la declaración de los métodos abstractos. 

- Para diferenciar los ataques de los tipos de pokémon (agua, eléctrico, planta, fuego), para eso creamos una interfaz para cada uno de ellos. 
Necesitamos una interfaz en vez de una clase abstracta porque solo priorizamos los ataques de cada pokemon, o sea la característica ya está en la clase abstracta. 
(Cuando hay una especialización y va más al que hace algo, se utilizan interfaces, mientras me interese el que es, se utilizan clases abstractas). CLASE ABSTRACTA: QUE ES. INTERFAZ: QUE HACE.

- Para ello creamos 4 interfaces(una por cada tipo) y le agregamos los ataques.

- Ahora creamos 4 clases para que cada pokémon herede los ataques y tenga sus propios ataques de tipo. Agregamos la palabra clave EXTENDS para que pueda heredar de la clase pokemon e implementamos 
todos los métodos abstractos con @Override y un mensaje

- Implementamos la interfaz de cada pokémon con la palabra clave implements y ponemos el nombre de la interfaz (Agua, fuego, planta, eléctrico) y los complementamos con @Override.

- Ya tenemos los atributos heredados. También métodos que fue implementando de interfaces y de la clase abstracta. Faltaría agregar constructores.

- Agregamos un constructor vacío para cada pokémon. 

- En el main creamos cada uno de los pokémon en forma de objeto. 

- Ahora llamamos cada uno de los métodos de los pokemon (squirtle.atacarTackle()) para poder imprimir por la terminal.
