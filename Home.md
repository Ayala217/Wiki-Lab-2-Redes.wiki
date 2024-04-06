# Configuración y simulación de una red LAN

## Objetivos

* Crear una red LAN a partir de una simulación de una sala de redes con su respectivo cableado estructurado.
* Configurar las VLAN en los dispositivos como switches y routers para simular una oficina.
* Implementar el protocolo STP con el fin de evitar bucles en la transmisión de mensajes entre los nodos terminales.

## Primera parte, configuración inicial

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

## Segunda parte, creación de las VLANs

Una vez acabada la configuración básica y las asignaciones de IPs a los dispositivos de la red, el siguiente paso fue crear las VLANs, las cuales se definen como "[...]una red lógica separada dentro de una red física. Los dispositivos que están en la misma VLAN pueden comunicarse entre sí como si estuvieran conectados a una red física separada."(REDESINFORMATICAS). De este modo, es posible separar el tráfico de red sin necesidad de utilizar un switch para cada sección que se desea, ahora bien, el grupo del laboratorio siguió las siguientes instrucciones para la configuración y creación de las VLANs:
![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/ec627e9c-11f3-4a19-aacd-8bcc552c81ad)

#####fig5. Instrucciones proporcionadas en la clase de Redes y Comunicación de Datos.

En resumen, el procedimiento realizado comenzó con la asignación de los puertos _FastEthernet0/6-24_ como puertos de acceso, pues fueron estos los puertos que conectaban los dispostivos terminales con los switches, siendo esa su función. Los enlaces troncales fueron los siguientes por asignar, siendo estos asignados a los puertos _FastEthernet0/1-5_, cumpliendo así la función de transportar el tráfico a los demás switches de la red, en siguiente lugar, se crearon las VLAN y se les asignaron sus respectivos nombres, para así poder designar los puertos de _FastEthernet_ a la VLAN correspondiente según las instrucciones dadas, finalmente, a la -VLAN99_, se le asignó la dirección IP y la máscara de subred dadas por las instrucciones, obteniendo así el siguiente resultado:

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/2252b1c6-221d-4dcb-b792-412d732fc8e9)
##### fig6. Captura del terminal del PC1

En el cual se puede observar como cada VLAN tiene asignados sus puertos del switch, por ejemplo, para el caso de la VLAN nombrada "Tesorería" observamos que abarca los puertos _FastEthernet0/13-24_, tal como se solicitaba en las instrucciones.

## Verificación de la configuración VLAN

Con el fin de comprobar que las VLAN creadas estuvieran correctamente configuradas y asignadas, el grupo del laboratorio utilizó el comando _Ping_ desde un computador a otro con la misma VLAN asignada, la funcion de dicho comando consiste en veriricar la conectividad entre dos dispositivos, obteniendo así el siguiente resultado para la conexión entre el computador número 1 y 4:

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/1559d8dc-cffd-4b34-b2a8-9b5e592dc20f)

##### fig.7 Captura del command prompt del PC1.

Tal como se puede observar en la _fig7_, los 4 paquetes enviados desde el computador 1 fueron exitosamente recibidos por el computador 4, lo cual indica que existe conectividad entre ambos dispositivos y por ende, que las VLAN fueron correctamente asignadas. Sin embargo, hay que tener en cuenta que dos computadores con diferentes VLAN, no poseen conexión entre si debido a que "Estas redes virtuales se crean mediante la segmentación de los dispositivos de red en grupos lógicos y, por lo tanto, permiten que diferentes grupos de dispositivos se comuniquen entre sí como si estuvieran conectados a diferentes redes."(REDESINFORMATICAS), es decir que cada VLAN que se creó en el presente laboratorio, se comporta como una red distinta, causando así que dispositivos fuera de esa "red", no tengan conexión. Por otra parte, también se comprobó la conexión de los dispostivos terminales (computadores) con su puerta de enlace o _Default Gateway_ mediante el uso del comando _Ping_, obteniendo así una conexión exitosa.

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/20a49223-a6c8-4fc1-b5b9-d0e280e31c27)

##### fig.8 Captura del command prompt del PC3.

La _fig8_ demuestra una conexión exitosa entre el computador 3 con su puerta de enlace, esto se debe a que en el dispositivo router también se ha segmentado las direcciones de puerta de enlace para cada VLAN, es decir, que un computador no puede conectarse con una puerta de enlace correspondiente a una VLAN que no sea la suya.

## Tercera parte, configuración del protocolo STP y análisis del tráfico

El protocolo STP (Spanning Tree Protocol) "es un protocolo de red que se utiliza para evitar los bucles de red que pueden ser creados por “enlaces redundantes” en una red de computadoras."(Mauro Escalante), de esta forma, se evitaría la pérdida de datos y el exceso de tráfico en una red, si bien el software de _Cisco Packet tracer_ trae activado el protocolo STP por defecto, el grupo del laboratorio consideró usar el RSTP, debido a que este "[...]  trae consigo varias mejoras respecto a STP, principalmente en lo que tiene que ver a los tiempos de convergencia."(Marcelo), ahora bien, para asignar este modo del protocolo STP fue necesario utilizar los comandos: 

* "Spanning-tree mode rapid-pvst", para acceder al modo RSTP.
* "Spannning-tree vlan 99 root primary", para asignar un switch como puente raíz.
* "Spanning-tree vlan 99 root secondary", para asignar un switch como puente secundario o de menor prioridad.

El switch designado para ser el puente raíz fue el _Switch2_ debido a que este está ubicado de forma central en la topología de red, teniendo así conexión directa con los demás switches, por lo que al asignarse el anterior switch como raíz, se minimizan las conexiones redundantes.

En siguiente lugar, el grupo del laboratorio procedió con el análisis del tráfico de red mediante la observación del modo de simulación de _Packet tracer_, obteniendo así el comportamiento del tráfico entre un computador y otro con la misma VLAN.

 
![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/b75342c6-a18f-4426-8918-6e1752b0420f)

##### fig9. Captura del modo simulación de Packet Tracer.

En la imagen de la _fig9_ se observa el recorrido de un mensaje transmitido desde el computador 2 al 5, el cual empezó por el _PatchPanel B_, el cual es un dispositivo utilizado en el cableado estructurado de la sala de redes, y es el primer dispositivo al que se conecta el computador antes de llegar al Switch 1, desde el cual el mensaje toma dos rutas distintas, el Switch 2 y 3, llegando así al router por medio del segundo switch, y al Switch 2 nuevamente, sin embargo, se observa que el mensaje no se dirige a otro dispositivo después de los dos últimos dos dispositivos a los que llegó, esto remarca la correcta funcionalidad del protocolo RSTP, pues este evita que dichos mensajes se dirijan nuevamente a otros dispositivos para crear un bucle, por otra parte, desde que el mensaje llegó al switch 3, este tomó otra ruta al PatchPanel B, y finalmente llegó a su destino deseado, el computador 5. Teniendo en cuenta lo anterior, se podría decir que el mensaje toma algunos caminos redundantes y más complejos en vez de tomar la ruta más sencilla, sin embargo, cabe recalcar que el protocolo STP no trata de tomar la ruta más sencilla o ágil, sino que busca evitar los bucles de tráfico tomando las rutas más seguras.

En siguiente lugar, el grupo del laboratorio analizó el comportamiento del tráfico desde el computador 1 al 5, esta vez con VLAN distintas, obteniendo el siguiente resultado:

![image](https://github.com/Ayala217/Wiki-Lab-2-Redes/assets/140421850/aabce865-8b23-4f8d-96c9-4d6d8075ad60)

##### fig10. Captura del modo simulación de Packet Tracer.

Con la orden de que el mensaje partiera desde el computador 1 y llegara al computador 5, se evidencia un comportamiento similar al tráfico realizado anteriormente por los computadores 1 y 4, sin embargo, se observa que aunque se haya dado la orden de que el mensaje llegara al computador 5, este nunca llegó a dicho destino y en vez de eso, el mensaje llegó al computador 4, esto se debe a que al tener asignadas diferentes redes de área local virtuales (VLAN), el mensaje no logra encontrar el destino ordenado a causa de que ambos dispositivos terminales pertenecen a diferentes "redes", por otra parte, se destaca nuevamente la función del protocolo RSTP, puesto que no se presentaron bucles en el tráfico.

## Retos presentados durante el desarrollo

1. La conexión entre los dispositivos terminales con su respectiva puerta de enlace presentó dificultades para el grupo del laboratorio, puesto que incluso después de haber configurado las direcciones IP, no se conectaban dichos dispositivos, teniendo así que revisar nuevamente las configuraciones IP de cada dispositivo, lo cual fue la solución, puesto que el problema se debía a una incorrecta asignación de las direcciones IP.

2. La configuración del RSTP presentó dificultades para el grupo del laboratorio, puesto que en dicho momento de la configuración, los comandos no funcionaban correctamente para asignar el modo de RSTP, el grupo se dió cuenta que la VLAN99, la cual corresponde a la VLAN de los enlaces troncales, estaba mal asignada, puesto que en vez de estar asignada a la VLAN99, estaba configurada con la VLAN1, teniendo así que realizar nuevamente parte del laboratorio para solucionar el problema y evitar confusiones con la mala asignación de la VLAN.

## Conclusiones

En el presente laboratorio, se ha podido observar el funcionamiento de una red VLAN aplicada a un ejemplo de un entorno real, como lo es el de una oficina o empresa, puesto que uno de los objetivos era segmentar la red en distintas secciones como "Tesorería", "Marketing" y "Tecnología", dando a entender que se estaba tomando el ejemplo de un entorno laboral. Por otra parte, se ha podido observar la importancia de la aplicación del protocolo STP, o RSTP en este caso con el fin de evitar el bucle del tráfico de datos en la red, para ejemplificar y exponer la funcionalidad de dicho protocolo, se tiene el caso dentro de la misma práctica del laboratorio, pues sin la configuración del protocolo, era imposible realizar la conexión de los computadores con sus respectivas puertas de enlace.

## Grupo

Juan Diego Campo Conde
Juan Sebastián Ayala Silva

## Referencias

REDESINFORMÁTICAS: https://redesinformaticas.org/red-vlan/

CCNA desde Cero, 11 de Junio de 2020, Marcelo: https://ccnadesdecero.com/curso/rstp/

abc xperts, 30 de Mayo de 2023, Mauro Escalante: https://abcxperts.com/que-es-el-spanning-tree-protocol-stp/











