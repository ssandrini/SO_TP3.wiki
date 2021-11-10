<h1 align="center"> Informe Trabajo Práctico №3:  <h1/>


<h2 align="center"> Sockets  <h2/>

### Sistemas Operativos - Segundo Cuatrimestre 2021


### Docentes
* Aquili, Alejo Ezequiel
* Godio, Ariel
* Merovich, Horacio Victor
* Mogni, Guido Matías



### Grupo 2
* Chao, Florencia - Legajo 60054 
* Konfederak, Sol - Legajo 60255 
* Sandrini, Santiago - Legajo 61447 

***

<h2 align="center"> DESAFÍOS <h2/>
**Primer desafío:** Averiguar cómo comunicarse con el servidor. <br>
**Primera pregunta:** ¿Cómo descubrieron el protocolo, la dirección y el puerto para conectarse? <br><br>

En la clase de presentación nos dieron una pista de dónde buscar información, se explicó que los sockets son un mecanismo de comunicación entre procesos y además vimos en el comando man que al hacer la syscall socket podíamos crear un extremo pero necesitábamos averiguar el protocolo usado, la dirección IP y el puerto. Usamos el siguiente comando para hacerlo: _lsof -i -P -n_  <br>



