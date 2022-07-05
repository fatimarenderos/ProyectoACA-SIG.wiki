<br> <p align="center">
    <span>
            <a href="#" target="blank"><img src="https://github.com/fatimarenderos/ProyectoACA-SIG/blob/main/ImgManual/2022-07-04_13-36-20.png" width="700" alt="E-TRACKER" /></a>
    </span>
    <br/> 
</p>

## Índice

1. Obejtivos 




2. Alcances

3. Base de Datos

# 1. Objetivos
Crear un sistema el cual podrá llevar un registro de eventos medioambientales, como reforestación, campañas de reciclaje, limpiezas de áreas naturales, etc. colocando el lugar exacto donde se llevará a cabo, quien lo organiza, descripción general del evento, meta a alcanzar en este, etc. representado estos en un mapa haciendo uso de GIS.


El objetivo de este tipo de algoritmo es encontrar un hiperplano en un espacio n-dimensional que clasifique claramente los puntos de datos. Los puntos de datos a ambos lados del hiperplano que están más cerca del mismo se denominan _vectores de soporte_, e influyen directamente en la posición y orientación del hiperplano.

# 2. Alcances

Llegar a poder ser un sistema utilizado en cualquier parte del mundo para fomentar la participación de las personas en resolver o combatir problemas medioambientales.

# 3. Base de datos

Para el desarrollo del proyecto se optó por hacer uso de MySQL, ya que dicho sistema se desarrolló haciendo uso del lenguaje de programación PHP y Javascript.
La información que se necesita el sistema no es compleja, se hizo uso de dos tablas sencillas, la tabla ‘locations’ la cual es la encargada de almacenar la información de los eventos, los campos de dicha tabla son: id, latitud y longitud de la ubicación seleccionada por el usuario, nombre del organizador, fecha del evento, meta, link de información, descripción, estatus del evento y nombre del evento.

<p align="center">
    <img src="https://github.com/fatimarenderos/ProyectoACA-SIG/blob/main/ImgManual/2022-06-30_22-23-55.png"  alt="Selector" width="auto" height="auto" >
</p>

Además se utilizó una segunda tabla la cual almacena la información de los usuarios, esta tabla se compone por el id, user id, nombre del usuario, contraseña y fecha de creación. 

<p align="center">
    <img src="https://github.com/fatimarenderos/ProyectoACA-SIG/blob/main/ImgManual/2022-06-30_22-25-58.png"  alt="Selector" width="auto" height="auto" >
</p>

