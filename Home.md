# Configuración y simulación de una red LAN

## Objetivos

* Crear una red LAN a partir de una simulación de una sala de redes con su respectivo cableado estructurado.
* Configurar las VLAN en los dispositivos como switches y routers para simular una oficina.
* Implementar el protocolo STP con el fin de evitar bucles en la transmisión de mensajes entre los nodos terminales.

## Procedimiento realizado

En primer lugar, la sala de redes y su cableado estructurado realizado ha sido la base sobre la que se realizó la presente práctica de laboratorio, teniendo así hasta 18 computadores, 4 dispositivos switch (2960) y 4 routers (2811), aunque para el presente caso sólo se hicieron uso de 6 computadores, 3 switches y un router. Si bien algunos dispositivos ya se encontraban con su configuración básica, el grupo del laboratorio decidió borrar dichas configuraciones y realizarlas de nuevo, de modo que el proceso inicial de la práctica fue el siguiente:

1. Realizar las conexiones solicitadas por las instrucciones dadas.

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/d20beb89-1f43-4a55-8b77-0bb864376a30)
##### fig1. Ilustración que describe las conexiones de puerto solicitadas

2. Realizar las configuraciones básicas de cada dispositivo (Switch y Router).

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/b77d86c2-2003-4ba8-aca9-7fd1aea5f490)
##### fig2. Configuración básica de un switch

3. Asignar las direcciones IP a cada computador (del PC1 hasta el PC6), estas se realizaron teniendo en cuenta las instrucciones del laboratorio.

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/56f973fd-1017-4f56-a1d8-93d54ccf286c)

##### fig3. Ejemplo de la configuración de dirección IP del PC1

4. Validar las direcciones IP asignadas mediante el uso de la aplicación _Command Prompt_ de uno de los computadores.

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/923baa14-ff63-479b-8a7c-4bff73b21d77)
##### fig4. Captura del command prompt del PC1.
Como se puede observar, se hizo uso del comando _ipconfig /all_ para mostrar las direcciones tanto físicas como lógicas del dispositivo, aunque el interés reside en las direcciones lógicas, puesto que se observa que la dirección IPv4 y de Default Gateway coinciden con lo solicitado por las instrucciones de laboratorio.


