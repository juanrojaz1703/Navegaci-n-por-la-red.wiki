En el diseño de red para Fernando Pérez y su familia, es fundamental configurar correctamente los servicios de DNS y DHCP para asegurar una conectividad eficiente y sin problemas. A continuación, se exploran las arquitecturas de red y los servicios que facilitan la navegación por el sitio web de DisneyPlus, y se detalla cómo configurarlos en CISCO Packet Tracer.

Arquitectura de Red:

> La arquitectura de red utilizada en este diseño es una combinación de LAN (Red de Área Local) y WLAN (Red de Área Local Inalámbrica), conectadas a una WAN (Red de Área Amplia) a través de un módem de cable. Esta arquitectura permite que todos los dispositivos de la red doméstica se conecten entre sí y accedan a internet de manera eficiente. La LAN proporciona conexiones por cable para dispositivos fijos como la PC, mientras que la WLAN ofrece conectividad inalámbrica para dispositivos móviles como la laptop y el smartphone. La WAN, representada por la conexión a internet, permite el acceso a servicios en línea como DisneyPlus.

Configuración de DHCP (Protocolo de Configuración Dinámica de Host)
> El servicio DHCP es crucial para la gestión de direcciones IP en la red doméstica. DHCP asigna automáticamente direcciones IP a los dispositivos, asegurando que cada uno tenga una dirección única y válida sin conflictos.

> Configuración en CISCO Packet Tracer:

> > - Acceder al Router: Haz clic en el router (HomeRouter-PT-AC) y selecciona la pestaña “Config”.
> > - Habilitar DHCP: En la sección “DHCP”, habilita el servicio DHCP.
Configurar el Pool de Direcciones: Define el rango de direcciones IP que el DHCP puede asignar. Por ejemplo, puedes configurar el rango de 192.168.1.100 a 192.168.1.200.
> > - Configurar la Puerta de Enlace y DNS: Especifica la dirección IP del router como la puerta de enlace predeterminada (por ejemplo, 192.168.1.1) y la dirección del servidor DNS.

Importancia: El servicio DHCP simplifica la administración de la red al asignar automáticamente direcciones IP a los dispositivos. Esto asegura que cada dispositivo tenga una dirección IP única y válida, evitando conflictos y facilitando la conexión a la red. Además, permite una fácil expansión de la red, ya que los nuevos dispositivos se configuran automáticamente.

Configuración de DNS (Sistema de Nombres de Dominio)
> El servicio DNS es esencial para la navegación por internet, ya que traduce los nombres de dominio (como disneyplus.com) en direcciones IP que los dispositivos pueden entender. Esto permite a los usuarios acceder a sitios web utilizando nombres de dominio en lugar de direcciones IP.

> Configuración en CISCO Packet Tracer:

> > - Acceder al Router: Haz clic en el router (HomeRouter-PT-AC) y selecciona la pestaña “Config”.
Configurar el Servidor DNS: En la sección “DNS”, habilita el servicio DNS.
> > - Añadir Entradas DNS: Añade una entrada para disneyplus.com con la dirección IP correspondiente (por ejemplo, 198.51.100.1).
> > - Importancia: El servicio DNS facilita la navegación por internet al permitir que los usuarios utilicen nombres de dominio fáciles de recordar en lugar de direcciones IP numéricas. Esto mejora la usabilidad y la experiencia del usuario, permitiendo un acceso rápido y sencillo a sitios web como DisneyPlus.

Otros Servicios Relevantes
> Además de DHCP y DNS, otros servicios como NAT (Traducción de Direcciones de Red) y firewall son importantes para la seguridad y funcionalidad de la red. NAT permite que múltiples dispositivos en la red local compartan una única dirección IP pública, mejorando la seguridad y eficiencia del uso de direcciones IP. Los firewalls protegen la red de accesos no autorizados y ataques externos, asegurando que solo el tráfico autorizado pueda entrar o salir de la red.

> Configuración en CISCO Packet Tracer:

> > NAT: Configura NAT en el router para permitir que los dispositivos de la red local accedan a internet utilizando una única dirección IP pública.
Firewall: Configura reglas de firewall en el router para proteger la red de amenazas externas.
> > > Importancia:

> > > > - NAT: Permite que múltiples dispositivos en la red local compartan una única dirección IP pública, mejorando la seguridad y eficiencia del uso de direcciones IP.
> > > > - Firewall: Protege la red de amenazas externas, asegurando que solo el tráfico autorizado pueda entrar o salir de la red.

La configuración adecuada de los servicios de DNS, DHCP y otros servicios relevantes en CISCO Packet Tracer es fundamental para asegurar una red eficiente y segura. Estos servicios facilitan la gestión de la red, mejoran la usabilidad y protegen la red de amenazas externas, asegurando que Fernando Pérez y su familia puedan navegar por DisneyPlus y otros servicios en línea sin problemas.