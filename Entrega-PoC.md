# PRUEBA DE CONCEPTO

## Alcance y funcionalidades

Para la prueba de concepto se nos solicitó cargar mediante script 5 platos y 3 mesas. Ingresan por URL con un código de mesa y visualizar los 5 platos previamente cargados. Poder hacer click en cada plato (imagen externa) y eso tiene que armar una comanda: cantidad + plato (y botón sumar y restar puede ser opcional). 
Además un botón confirmar tiene que almacenar la información de la comanda en la base.

## Casos de uso
![Casos de uso](https://github.com/Grupo5-TIP/documentacion/tree/main/images/cu/poc.png)
![Casos de uso](https://imgur.com/iNUE7s9)


- Como Usuario quiero poder visualizar el menú para poder elegir entre los platos disponibles.

> El usuario ingresa por URL al menú virtual, se cargan los platos disponibles y podrá desplazarse y visualizar los platos que tenga dicho local gastronómico.


-Como Usuario quiero poder seleccionar/deseleccionar del menú los platos elegidos.

> El usuario podrá seleccionar haciendo click o tap los productos tantas veces quiera. Además podrá borrarlo de la lista de la orden en caso de haberse confundido o cambiar de parecer.


- Como Usuario quiero poder ver mi orden.

> El usuario podrá visualizar la orden realizada en caso de necesitarlo para poder constatar que su pedido está ok cuando el mozo le trae los platos.


- Como Usuario quiero poder realizar una orden

> El usuario podrá confirmar su orden habiendo elegido los platos a su gusto.