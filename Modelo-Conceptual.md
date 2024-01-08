# MODELO CONCEPTUAL
![DIAGRAMA CONCEPTUAL](https://github.com/RaudulentoUCA/IW-2024-CADIZMOVIL-G2-7/blob/main/conceptual-class.jpeg)

Debido a la granularidad, nuestra base de datos no tendrá exactamente las mismas tablas que se encuentran en el modelo, sin embargo, las entidades en su esencia son las mismas:

## Entidad Usuario y derivadas
En esta entidad se guarda los atributos básicos que se almacenarán sobre los distintos usuarios que hay en nuestro sistema, como es el caso de nombre, apellidos, dni, etc... De esta clase, se derivan las entidades Trabajador y Cliente, las cuales, son necesarias para diferenciar los dos actores que vamos a tener en el sistema.

## Entidades Respuesta y Consulta
Nos van a servir para implementar el sistema de atención y consultas por parte del cliente y el empleado del departamento de atención al cliente.

## Entidad Tarifa
Se almacenarán los atributos necesarios para crear las distintas tarifas que oferte nuestra empresa

## Entidad Simcard
Cada cliente tendrá su propia simcard que estará asociada a una tarifa, que será la que haya contratado el cliente.

## Entidad Contrato
Para establecer la relación entre el cliente la tarifa que este haya contratado.