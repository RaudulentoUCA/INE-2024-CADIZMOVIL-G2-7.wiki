# MODELO CONCEPTUAL
![DIAGRAMA CONCEPTUAL](https://github.com/RaudulentoUCA/IW-2024-CADIZMOVIL-G2-7/blob/main/modelo-conceptual.jpeg)

Debido a la granularidad, nuestra base de datos no tendrá exactamente las mismas tablas que se encuentran en el modelo, sin embargo, las entidades en su esencia son las mismas:

## Entidad Usuario
En esta entidad se guarda los atributos básicos que se almacenarán sobre los distintos usuarios que hay en nuestro sistema, como es el caso de nombre, apellidos, dni, etc... Mediante el atributo Role, de tipo enum, vamos a definir que tipo de usuario es, si es Admin y que tipo es, así, como si es un cliente.

## Entidades Respuesta y Consulta
Nos van a servir para implementar el sistema de atención y consultas por parte del cliente y el empleado del departamento de atención al cliente.

## Entidad Tarifa
Se almacenarán los atributos necesarios para crear las distintas tarifas que oferte nuestra empresa

## Entidad Simcard
Cada cliente tendrá su propia simcard que estará asociada a una tarifa, que será la que haya contratado el cliente.

## Entidad Contrato
Para establecer la relación entre el cliente la tarifa que este haya contratado. Es donde se va a recoger la información si el usuario desea compartir datos así como los números bloqueados.