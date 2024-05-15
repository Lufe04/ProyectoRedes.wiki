## Presentado por: Juan Pablo Vargas, Santiago Bonilla y Luisa Carpintero

# Introducción
Durante el desarrollo del proyecto final de Redes y comunicación de datos, se llevó a cabo una serie de procesos para establecer y configurar la red de un hospital y una red SOHO (Small office/ Home office). Este trabajo abordo la interconexión de nodos intermedios y terminales, la configuración de interfaces LAN y de internet, así como la configuración e implementación de servicios como DNS y HTTP en servidores internos. Además, se exploraron protocolos de enrutamiento como EIGRP y se resolvieron desafíos relacionados con el direccionamiento de red y la traducción de direcciones de red (NAT). También creamos una página web, en la cual se podía ver información sobre el hospital y sus profesionales además de los servicios ofrecidos; finalmente, se estableció una conexión de cliente TCP desde un dispositivo móvil a un servidor de seguimiento (Tracket Server), generando y transmitiendo datos de temperatura y el estado del paciente a el computador inalámbrico del doctor (Wireless Host_Doctor); esto con la finalidad de hacer un monitoreo y estar al corriente de los cambios.

A lo largo de esta wiki, se detallará el proceso que realizamos, se explicara como se configuraron los servidores esenciales, como se estableció la comunicación entre los dispositivos y se abordaran los diferentes desafíos que llegamos a encontrarnos durante el proyecto.

# Procedimiento
Inicialmente se realizaron las conexiones entre nodos intermedios y nodos terminales, teniendo en cuenta la topología brindada en el laboratorio. Como se observa en la Figura 1.

![image](https://github.com/Lufe04/ProyectoRedes/assets/128490642/fa1dc221-34c5-4691-8f86-c4117c917d19)

Imagen 1.

Posterior a eso se realizó la configuración de la red del hospital, para eso lo primero fue realizar el subneteo a partir de la red 172.18.0.0/16, teniendo en cuenta los estándares de la máscara de subred que debe tener cada VLAN en la red, las id de red de cada VLAN en la red de hospital son las siguientes: para la VLAN 20 172.18.20.0/22, para la VLAN 50 172.18.48.0/22 (debido a la máscara de subred no se podia colocar 172.18.50.0), para la VLAN 55 172.18.55.0/24, para la VLAN 60 172.18.60.0/24 y para la VLAN 99 nativa 172.18.99.0/24. Luego, configuramos el multilayer switch para que haya comunicación entre distintas VLANs, creando las interfaces VLAN y asignándoles su IP y mascara de subred, con el comando IP routing ya asegurábamos que se diera esta comunicación.

Luego empezamos a configurar las redes WLAN con el mismo procedimiento usado en la laboratorio número 3, conectamos el WLC y el access point a la VLAN 99 con direcciones IP únicas y pusimos un pc temporal a esta misma VLAN, desde el navegador colocamos la IP del WLC para crear un usuario y contraseña, luego cerramos y volvemos entrar al navegador con la misma IP para crear las WLAN y crear interfaces de las VLAN 20 y 50 que irán asignadas a sus respectivas WLAN, después de crear las WLAN  y asignarles la seguridad WPA2 para que los usuarios que quieran conectarse a la WLAN tengan que ingresar una contraseña, habilitamos las redes y ya las podemos encontrar desde las laptops que hay en la red de hospital (obviamente antes de esto en la interfaz física tuvimos que ponerle el módulo WPC300N para conectarnos a redes inalámbricas), pero antes de conectar estos dispositivos inalámbricos debíamos configurar el servidor DHCP.

Para configurar el servidor DHCP debimos crear las pool para cada VLAN en la red asignándole desde que dirección IP asignar a los dispositivos en cada VLAN la máscara de subred y el default gateway que es la dirección IP que le asignamos a las VLAN en el multilayer switch, encendimos el servicio y en el MLS le asignamos la dirección IP del servidor DHCP como el IP address helper para cada VLAN que tenga pool DHCP. Luego de esto si conectamos los dispositivos inalámbricos a su respectiva WLAN y activamos el DHCP en los nodos terminales que se conectan de forma alámbrica a la red.

Para el IP phone el proceso fue distinto, pues este dispositivo no tenía una interfaz para configurarle estáticamente o dinámicamente la dirección IP y que se conecte a la VLAN 60, entonces los puertos en los switches asignados a esa VLAN los pusimos en mode voice para que el teléfono se conectara la VLAN 60 VOIP y por último comprobamos la conectividad y ya con esto quedo configurada la red de hospital.

Luego, se realizó la configuración de la red SOHO que se basa en configurar la interfaz LAN del Home Gateway para que los dispositivos conectados por cable y por conexión inalámbrica puedan adquirir su dirección IP por medio de DHCP. También se configura la red Internet, la cual será usada para conectar la red LAN con redes exteriores a la SOHO. Gracias a esta interfaz, no se era necesario hacer uso de NAT en esta red. Ya que en esta interfaz se configura la dirección IP, la máscara de subred, el default Gateway y la dirección IP del servidor DNS.

Para que los nodos terminales de la red SOHO tuviera acceso a la interfaz gráfica de gestión de dispositivos de Internet de las Cosas, en la pestaña de configuraciones de la lampara, ventana y puerta se encendió el bullet point de Home Gateway en la subcategoría de IoT server, para que se realizará la conexión inalámbrica como un objeto perteneciente a la categoría de Internet de las Cosas. Después de esto, se puede acceder desde cualquier dispositivo que pertenezca a LAN a la sección de desktop y IoT Monitor. Se ingresa con el IP del Home Gateway, se pone de usuario y de contraseña admin. Y de esta forma se verificó que todos los dispositivos pudieran acceder a la interfaz.

Después de esto se configuro la LAN de los servidores, activando el servicio DNS en el DNS server y el servicio HTTP en el Web server, en el web server se modificó el index.html y se introdujo el código de la nueva página del hospital y en el DNS se creó la traducción de la dirección IP del Web Server a la página “jsl.net”

Luego de esto se realizó la configuración EIGRP en lo enrutadores del centro. Para esto se entró a la CLI de cada router se inició el EIGRP y se ingresaron los vecinos de cada router con sus respectivas interfaces de conexión y direcciones IP. Después de hacer este proceso con cada router, se verifico la conexión y el envío de paquetes entre ellos.
Después de configurar el EIGRP los computadores de la red SOHO ya tenían acceso a la página web del hospital y también podían enviar paquetes a cualquier router.

En este momento nos dimos cuenta de que necesitábamos usar NAT para que los dispositivos de la red del hospital pudieran tener acceso a la página web y también pudieran recibir paquetes del Tracker Server. Procedimos a configurar el NAT dinámico en el R_HOSP, indicándole a través de la CLI que estábamos creando una Access list, los puertos que pertenecían dentro de la red y lo que pertenecían fuera de la red, para que pudiera hacer la traducción de IP privadas a IP pública. Tuvimos múltiples problemas en esta parte, ya que en varios videos lo hacían de forma diferente, pero lo pudimos solucionar. Después de encontrar la solución probamos el envío de paquetes de la red del hospital hacia fuera y funcionaba. Se termino de confirmar cuando todos los dispositivos de la red del hospital pudieron tener acceso a la página web. [1] [2]

Por último, se realizó el proceso de Tracker, iniciamos creando un proyecto de tipo TCP cliente en Python en el celular conectado inalámbricamente a la red SOHO, donde se determinó la dirección IP del servidor tracker hacia donde iba a viajar los datos generados y el puerto de envío, entrando así al tema de socket. En este mismo archivo se generaron aleatoriamente temperaturas en un rango de 30 C° a 45 C°, y esta fue la información que se envió desde el celular hasta el Tracker Server, en el Tracker Server se hizo también un proyecto Python que recibía las temperaturas del paciente y con un condicional mandaba una alarma tanto al doctor como al paciente si la temperatura estaba por encima de los 40 C°, pero tuvimos un problema durante este desarrollo, no lográbamos que el tracker server enviara los datos al otro cliente del servidor (doctor), este fue un gran problema pero apenas nos percatamos de que en el código Python, se enviaba los datos al mismo cliente que los enviaba (paciente), se nos ocurrió una solución que implementa el uso de listas de Python, al conectarse un cliente al servidor se corre una función en el código que nos indica el estado de su conexión actual para saber si la conexión fue exitosa o no, al ser exitosa dicho cliente se guardaría en una lista de clientes, pero... ¿Y si un cliente se desconecta del servidor?, para esto también tuvimos que implementar una funcionalidad en el código que al momento de detectar una desconexión de un cliente se le notifique al servidor y elimine dicho cliente de la lista, con esto, el servidor siempre estará al tanto de que clientes están conectados actualmente y con un ciclo For enviamos la información de temperatura y la alerta (si es que es generada por una temperatura mayor a 40 C°) y esta información ya seria visible para ambos clientes.

# Desafios

Tuvimos un problema con el multilayer switch, y es que no guarda la configuración de las direcciones ip de sus VLANs, entonces siempre que se abre el archivo toca escribir pegar el siguiente comando en la configuración de terminal del MLS:

interface GigabitEthernet1/0/3
no ip address 172.18.0.2 255.255.0.0
!
interface Vlan20
ip address 172.18.20.3 255.255.252.0
!
interface Vlan50
ip address 172.18.48.3 255.255.252.0
!
interface Vlan55
ip address 172.18.55.3 255.255.255.0
!
interface Vlan60
ip address 172.18.60.3 255.255.255.0
!
interface Vlan99
ip address 172.18.99.3 255.255.255.0
!
interface GigabitEthernet1/0/3
ip address 172.18.0.2 255.255.0.0
!
Con este comando ya la red de hospital funciona correctamente.

Tambien tuvimos problemas configurando el NAT en el R_HOSP, pero con los videos que se encuentran en las referencias encontramos el problema y el llevamos a cabo la solución. Teniamos una pequeña confunsión con la NAT dinamica y la NAT estatica, y estabamos intentando configurar las dos a la vez.

# REFERENCIAS
-	[1] Y4nbow, “Qué es #NAT, tIPos y COMO FUNCIONA! - Desde 0 y en PACKET TRACER!”, 2023 [En linea]. Disponible en: https://www.youtube.com/watch?v=Tlw-sVJfPlk 
-	[2]  Kev Techify, “Configure NAT for IPv4 Example - NAT for IPv4 - Lab 6.8.1 - CCNA - KevTechify | vid 79”, YouTube, 2023 [En linea]. Disponible en: https://www.youtube.com/watch?v=Tlw-sVJfPlk 







