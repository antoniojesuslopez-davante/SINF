# Cuestionario de Repaso — Tema 10: Direcciones de Red

**Módulo:** Sistemas Informáticos  
**Instrucciones:** Lee atentamente cada pregunta y selecciona la **única respuesta válida** entre las cuatro opciones propuestas.

---

### 1. ¿En qué capa trabaja el protocolo IPv4 y cuáles son sus dos características principales?
a) Capa 2 (enlace); orientado a conexión y fiable.  
b) Capa 3 (nivel de red); no orientado a conexión y no fiable.  
c) Capa 4 (transporte); orientado a conexión y no fiable.  
d) Capa 3 (nivel de red); orientado a conexión y fiable.  

---

### 2. ¿Cuántos bits tiene una dirección IPv4 y cómo se representa habitualmente en formato decimal?
a) 48 bits divididos en 6 octetos separados por dos puntos.  
b) 32 bits divididos en 4 octetos (grupos de 8 bits) separados por puntos.  
c) 128 bits divididos en 8 secciones de 16 bits.  
d) 32 bits divididos en 8 grupos de 4 bits separados por guiones.  

---

### 3. Dentro del rango de direcciones asignado a una red IP, ¿qué dirección se utiliza para enviar datos a todos los equipos (host) de la red al mismo tiempo?
a) Dirección de red (primera dirección del rango).  
b) Dirección de loopback.  
c) Dirección de broadcast (última dirección del rango).  
d) Dirección de host (cualquier dirección intermedia).  

---

### 4. Al convertir el valor decimal `42` a sistema binario mediante divisiones sucesivas entre 2, ¿qué resultado se obtiene?
a) `101010`  
b) `110010`  
c) `100110`  
d) `010101`  

---

### 5. Aplicando el Teorema Fundamental de la Numeración (tabla de potencias de 2), ¿qué valor decimal corresponde al octeto binario `11000000`?
a) 128  
b) 192  
c) 224  
d) 172  

---

### 6. ¿Qué clase de dirección IPv4 dedica los tres primeros octetos a la parte de red y el último octeto a la parte de host (`R.R.R.H`), y cuál es su rango decimal?
a) Clase A; de `0.0.0.0` a `127.255.255.255`.  
b) Clase B; de `128.0.0.0` a `191.255.255.255`.  
c) Clase C; de `192.0.0.0` a `223.255.255.255`.  
d) Clase D; de `224.0.0.0` a `239.255.255.255`.  

---

### 7. ¿Para qué se utilizan las direcciones IPv4 de Tipo D y cómo comienza su primer octeto en binario?
a) Para redes locales (LAN) y comienza por `110`.  
b) Para investigación y comienza por `11110`.  
c) Para multidifusión (reenvío global de mensajes dentro de redes) y comienza por `1110`.  
d) Para redes de gran extensión (WAN) y comienza por `0`.  

---

### 8. En una máscara de red IPv4, ¿qué indican los bits con valor `1` y los bits con valor `0`?
a) `1` indica la parte de host y `0` indica la parte de red.  
b) `1` indica la parte de red y `0` indica la parte de host.  
c) `1` indica dirección pública y `0` indica dirección privada.  
d) `1` indica dirección física y `0` indica dirección lógica.  

---

### 9. ¿A qué función está reservado el rango `127.0.0.0 – 127.255.255.255` en IPv4?
a) Dirección de encaminamiento por defecto.  
b) Pruebas de comunicaciones entre redes independientes.  
c) Dirección de *loopback* o circuito cerrado (nuestro propio dispositivo).  
d) Mensajes de broadcast a toda la red.  

---

### 10. ¿Cuál de las siguientes direcciones pertenece al rango reservado para direcciones IP privadas de Tipo B?
a) `10.15.20.1`  
b) `172.20.10.5`  
c) `192.168.1.100`  
d) `172.35.0.1`  

---

### 11. En una red local (LAN) conectada a Internet mediante un router, ¿cómo funcionan las direcciones IP públicas y privadas?
a) Cada dispositivo conectado a la LAN tiene su propia IP pública única y comparten una única IP privada en el router.  
b) Todos los dispositivos de la LAN tienen su propia IP privada y comparten una única IP pública asignada al router para salir a Internet.  
c) La IP privada cambia cada vez que se reinicia el router, mientras que la IP pública es siempre fija en cada equipo.  
d) Las IP privadas se utilizan para conectarse directamente a Internet sin necesidad de router.  

---

### 12. ¿Cuál de las siguientes afirmaciones sobre la dirección MAC es correcta?
a) Es una dirección lógica de capa 3 formada por 32 bits en decimal.  
b) Es una dirección física de capa 2 formada por 48 bits en hexadecimal, donde los tres primeros pares identifican al fabricante y los seis últimos dígitos al dispositivo.  
c) Un equipo con conexión cableada y wifi comparte exactamente la misma dirección MAC en ambas interfaces.  
d) Es asignada dinámicamente por el router al conectarse a una red local.  

---

### 13. ¿Cuántos bits tiene una dirección IPv6 y qué regla se aplica al comprimir grupos de ceros consecutivos con `::`?
a) 64 bits; se puede usar `::` tantas veces como grupos de ceros haya.  
b) 128 bits; solo se permite comprimir un grupo de ceros consecutivos con `::` por dirección para evitar ambigüedades.  
c) 128 bits; se deben mantener todos los ceros a la izquierda de cada sección obligatoriamente.  
d) 48 bits; se sustituyen todos los ceros por el símbolo `:`.  

---

### 14. ¿Cómo se comportan las direcciones *anycast* en IPv6?
a) Definen una única interfaz y entregan el paquete en una comunicación uno a uno.  
b) Entregan el paquete a todos los miembros de un grupo de interfaces simultáneamente.  
c) Identifican a múltiples interfaces, pero el paquete se entrega únicamente al miembro más cercano del grupo.  
d) Se utilizan exclusivamente como dirección de *loopback* (`::1/128`).  

---

### 15. ¿En qué consiste la técnica de transición IPv4-IPv6 denominada *tunelización*?
a) En ejecutar simultáneamente los protocolos IPv4 e IPv6 en la misma estación consultando al DNS.  
b) En encapsular el paquete IPv6 dentro de un paquete IPv4 para que dos dispositivos IPv6 puedan comunicarse a través de una región IPv4.  
c) En convertir las cabeceras de IPv4 a IPv6 en la capa de aplicación cuando no hay interoperabilidad.  
d) En combinar varias redes de clase C para formar una superred sin utilizar IPv6.  
