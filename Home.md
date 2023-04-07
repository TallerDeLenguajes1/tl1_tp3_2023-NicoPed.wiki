Welcome to the tl1_tp3_2023-NicoPed wiki! (mg el Título)

Una wiki es una Documentación extra acerca del Proyecto, en donde podemos explayarnos más que en el README. Podemos agregar características extras, como lo creaste, cual quieres que sea la finalidad del proyecto, etc.
Es una herramienta muy útil para que otros Usuarios se enteren de tu proyecto y puedan ayudar.



Diferencias entre memoria dinámica y estática:
Una de las mayores diferencias es como se comporta cada una en tiempo de ejecución, la memoria dinámica puede modificarse durante la ejecución adaptándose a lo que se vaya requiriendo en el programa, no así la estática, en la cual la memoria que se usa es fija y por lo tanto no modificable.
Otra diferencia es en donde se almacena cada una, la memoria dinámica en la HEAP y la estática en el Stack. Con la rapidez de acceso es mucho más rapida la estática, ya que esta fija, en cambio en la dinámica los espacios de memoria se ubican aleatoriamente por toda la HEAP.

A la memoria dinámica se la debe usar cuando sabemos que se va a usar algo pero no sabes con exactitud el tamaño de ese algo, por ende se realiza la asignación dinámica de memoria recordando siempre liberarla. Y a la Estática en los casos contrarios, donde ya sabemos de ante mano el tamaño que tendremos. Obviamente se pueden usar las dos juntas en un programa.