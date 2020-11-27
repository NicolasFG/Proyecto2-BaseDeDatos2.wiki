<h1 id="Recuperación de Documentos de Texto">Proyecto 2:Recuperación de Documentos de Texto</h1>
<p><strong>Curso</strong>: Base de datos II<br>
<strong>Fecha</strong>: 26 de noviembre del 2020<br>
<strong>Integrantes</strong>:</p>
<ul>
<li>Caballero Falcón, Cristian Andrés (201810431)</li>
<li>Figueroa Gómez, Nicolas Jorge (201810294)</li>
</ul>
<h2 id="índice">Índice</h2>
<ol>
<li><strong>Introducción</strong><br>
1.1 Objetivo<br>
1.2 Descripción de datos<br>
<li><strong>Técnicas</strong><br>
2.1 Indice invertido<br>
<li><strong>Conclusiones</strong></li>
</ol>
<h2 id="introducción">1. Introducción</h2>
<p>En este informe presentaremos cómo aplicar los algoritmos de búsqueda y recuperación de la información basado en el texto. Para ello, aplicamos la técnica del índice invertido, el cual cumple la función de estructurar la información que va a ser recuperada por un motor de búsqueda. Explicaremos la lógica que aplicamos y los métodos que hemos creado.</p>
<p><strong>1.1 Objetivos</strong><br>
El objetivo de este proyecto es implementar la técnica de índice invertido para el almacenamiento y posterior consulta de texto de una colección grande de documentos. También haremos un testeo para medir qué tan acertados son los resultados a partir de ciertas búsquedas. 
</p>
<p><strong>1.2 Descripción de datos</strong><br>
Los datos que hemos utilizado en esta ocasión son una serie de tweets realizados entre el 7 de agosto del 2018 y el 7 de setiembre del 2018 con respecto a temas y personajes de la política peruana.
</p> 
<h2 id="técnicas">2. Técnicas</h2>
<p><strong>2.1 Índice invertido</strong><br>
Esta técnica se utiliza para relacionar las palabras de una colección de documentos con los propios documentos. Esto se hace para posteriormente, al hacer una consulta con estas palabras se pueda obtener una lista de los documentos más relevantes para esa consulta. Para ello se utiliza el peso tf-idf que se calcula para cada relación entre palabra y documento. Es por esto que creamos también un diccionario que relaciona cada documento por su id con una lista de tuplas que contienen cada una de las palabras del documento junto a la frecuencia de esta palabra en ese documento. Esta frecuencia posteriormente es operada junto al idf que se cuenta al final para lograr almacenar el tf-idf en este diccionario. 
Este diccionario, al igual que el índice invertido se guardan en disco una vez que han sido construidos para que en una segunda vez que se quiera operar sobre la colección, ya no se tenga que realizar toda la construcción de los índices sino que simplemente se leen los archivos json y se realiza la búsqueda sobre ellos.
Para la búsqueda utilizamos como score el "cosine", hicimos el cálculo del score de cada query con cada uno de los documentos luego de que tanto la query como el documento pasaran por su proceso de normalización. Estos scores se guardan en una lista de resultados y nos quedamos con los 10 más relevantes. Estos 10 son mostrados en nuestro front end.
</p>
<h3 id="técnicas">3. Conclusiones</h3>
<p>
En el video hicimos un par de demostraciones con algunas consultas y se pudo apreciar cómo es que el contenido de un tweet puede afectar en el score y su relevancia en nuestro algoritmo. También se pudo apreciar que a pesar de ser una colección muy grande de información, nuestro programa devuelve de forma rápida los tweets más relevantes, además de hacerlo de forma precisa. Se pudo observar que al hacer la consulta todos los tweets devueltos contenían la palabra que había sido buscada. El único problema es que a la hora de ser construido el índice, se ocupa mucha memoria RAM y este uso aumentaría más conforme la colección se haga más grande.
</p>