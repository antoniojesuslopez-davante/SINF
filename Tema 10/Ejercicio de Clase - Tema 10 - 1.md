# Ejercicios de direcciones de red

**Sistemas Informáticos · 1.º DAM · Tema 10**

Trabaja en papel o en un documento de texto. Muestra los cálculos y justifica tus decisiones. En cada ficha indica red con prefijo, máscara decimal, primer y último host, difusión y número de hosts útiles. Un final como .45 conserva los tres primeros octetos del caso.

## Bloque 1 · Tipos de direcciones

### 1. Las etiquetas del inventario

Identifica cada dato y explica para qué sirve. A) 192.168.3.22. B) 08:00:27:BC:10:04. C) 2001:db8:3::22. D) /24. ¿Qué dos datos son direcciones del protocolo IP?

### 2. Un error por línea

Revisa 10.1.2.3, 192.168.300.2, 172.16.8, 10.4.-1.7 y 192.168.0.255. Señala cuáles tienen formato IPv4 válido y propón una corrección para las demás. ¿Puedes saber solo por el formato si se asignan a un PC?

### 3. El límite de las privadas

Clasifica como privadas o de espacio público 10.6.1.4, 172.15.8.1, 172.16.8.1, 172.31.8.1, 172.32.8.1, 192.168.5.7 y 8.8.4.4. Escribe los tres bloques privados en CIDR.

### 4. Cuatro direcciones especiales

Relaciona 127.0.0.1, 169.254.6.8, 0.0.0.0 como origen al solicitar una IP y 255.255.255.255 con difusión limitada, bucle local, origen sin dirección y enlace local. ¿Cuál sugiere un problema al obtener IP automáticamente?

### 5. La ficha antigua

Indica la clase histórica de 10.5.2.7, 150.4.1.9, 192.168.3.5, 230.1.1.1 y 245.1.1.1. Anota los prefijos históricos de A, B y C. ¿Qué prefijo se aplica hoy a 10.5.2.7/24?

## Bloque 2 · Binario y máscaras

Pesos de izquierda a derecha: 128, 64, 32, 16, 8, 4, 2 y 1. Conserva los ocho bits de cada octeto.

### 6. Ocho casillas

Convierte 5, 26, 64, 130, 168 y 254 a binario de ocho bits. Muestra los pesos que has sumado para obtener 168.

### 7. Lee el mensaje

Convierte 00010111, 01111111, 10000001 y 11100000 a decimal. Explica por qué hay una diferencia de dos entre el segundo y el tercero.

### 8. Un bit cambia de sitio

Escribe 192.168.12.45 en binario. Cambia únicamente el bit de mayor peso del último octeto de 0 a 1. Escribe la IP resultante en decimal y calcula cuánto ha aumentado ese octeto.

### 9. Del prefijo a la máscara

Pasa /16, /23, /24, /25, /26 y /27 a máscara decimal. Convierte 255.255.255.240 a prefijo. Explica por qué 255.255.255.160 no es una máscara CIDR válida.

### 10. La operación AND

Para 192.168.12.173/26, escribe en binario el último octeto de la IP y de la máscara. Aplica AND, calcula la dirección de red y expresa en decimal el valor de los bits de host.

## Bloque 3 · Red, hosts y difusión

### 11. Cuántas direcciones caben

Para /24, /25, /26, /27 y /28 calcula bits de host, direcciones totales y hosts utilizables. Escribe la fórmula y explica las dos direcciones que se reservan en estas LAN.

### 12. La biblioteca

Completa la ficha de 192.168.41.73/24. Reserva el primer host para la puerta de enlace y el último para una impresora. ¿Cuántas IP quedan libres con esos dos dispositivos y el PC .73?

### 13. La frontera del 128

Completa la ficha de 192.168.41.163/25. Clasifica los finales .127, .128, .129, .254 y .255 como ajenos al bloque, dirección de red, hosts o difusión.

### 14. Un aula con /26

Completa la ficha de 172.19.8.94/26. Los finales disponibles en una lista son .63, .64, .65, .94, .126, .127 y .128. ¿Cuáles puedes dar a dos equipos nuevos si .94 es la única IP ocupada?

### 15. El último hueco

Completa la ficha de 10.3.6.219/28. Asigna el primer host al router y los tres últimos a lectores. Si el equipo .219 sigue activo, ¿cuántas IP quedan libres?

## Bloque 4 · Tamaño y límites de las redes

### 16. Dos números de diferencia

A tiene 192.168.9.126 y B tiene 192.168.9.128. Estudia por separado /24 y /25 en ambos equipos. ¿Son las dos IP asignables? ¿Comparten red? Si con /25 una es inválida, propón otra para que sean vecinos.

### 17. Un cero que sí se puede usar

Completa la ficha de 10.14.7.203/23. Decide si 10.14.6.255, 10.14.7.0 y 10.14.8.1 son hosts del mismo bloque. Justifica la respuesta con el tercer octeto.

### 18. El edificio de oficinas

Completa la ficha de 172.20.14.85/22. Un empleado propone la puerta 172.20.11.254 y otro propone 172.20.15.254. ¿Qué propuesta es compatible si el router ocupa el último host?

### 19. Una cámara más

Una sala tiene 28 PC, una impresora y una interfaz de router. Elige el bloque más pequeño entre /26, /27 y /28 que los admita. Repite al añadir una cámara. Calcula las IP libres en ambos casos.

### 20. Cuatro aulas iguales

Divide 192.168.64.0/24 en cuatro subredes iguales. Indica los bits tomados, el prefijo y la máscara. Para cada aula escribe red, primer host, último host y difusión. Reserva el primer host para el router. ¿Cuántos equipos adicionales admite cada aula?

## Bloque 5 · IPv6 y coexistencia

### 21. Una dirección más corta

Abrevia 2001:0db8:000a:0000:0000:0000:0000:002f. Escribe su prefijo de red si usa /64. Expresa 002f en decimal y explica cuántos bits representa cada cifra hexadecimal.

### 22. El doble hueco

Expande 2001:db8:12::8 a ocho grupos completos. Corrige 2001:db8::4::9 sabiendo que el 4 ocupa el cuarto grupo y el 9 el último. ¿Por qué es necesaria esa pista?

### 23. Quién recibe el mensaje

Asocia unicast, multicast y anycast a estos envíos IPv6. A) Un único equipo identificado. B) Todos los miembros de un grupo. C) Una de varias réplicas elegida por el encaminamiento. Explica además el uso de ::1, ::, fe80::12 y ff02::1.

### 24. Tres caminos de transición

Una aplicación funciona en un equipo con IPv4 e IPv6. En otra sede encapsulan paquetes IPv6 dentro de IPv4. En una tercera, clientes exclusivamente IPv6 llegan a un servicio exclusivamente IPv4 mediante un intermediario que convierte los paquetes. Nombra y justifica cada mecanismo.

### 25. Dos familias y un solo enlace

A tiene 192.168.5.62/26 y 2001:db8:5::a/64. B tiene 192.168.5.66/26 y 2001:db8:5::b/64. Comparten enlace sin router. ¿Qué familia permite comunicación directa? Corrige un único dato de B para que funcionen ambas, manteniendo los prefijos.

## Bloque 6 · Diagnóstico y ensayo final

Supón enlaces operativos, sin filtros y con las rutas directamente conectadas. Para cada fallo explica causa y corrección. Una ficha incluye red/prefijo, máscara, rango útil, difusión y capacidad.

### 26. Dos diagnósticos opuestos

A tiene 192.168.33.70/26 y B 192.168.33.140/24. Comparten enlace sin router. ¿Qué red calcula cada uno? ¿Consideran local al otro? Explica si se completa una ida y vuelta. Propón una solución conservando las IP y otra usando /26 en ambos.

### 27. El inventario defectuoso

La red es 172.18.4.96/27. El router ocupa el primer host. A usa .98/27, B .98/27, C .127/27, D .115/27 con puerta .129 y E .116/28. Los demás tienen la puerta prevista. Conserva A, encuentra cuatro errores y corrige un campo por equipo afectado.

### 28. La respuesta que no vuelve

Un router conecta 10.2.0.1/26 y 10.2.0.65/26. Un PC .20/26 usa la puerta .1 y un servidor .90/26 usa .66, que está libre. Ambos alcanzan la interfaz local del router. La solicitud del PC llega al servidor pero no vuelve la respuesta. Explica el fallo, corrige un campo e indica qué MAC necesita el PC para enviar al servidor.

### 29. Una única máscara posible

Dos equipos 192.168.75.75 y 192.168.75.110 deben ser vecinos. El equipo 192.168.75.130 debe quedar en otra red. Se exigen al menos 50 hosts útiles y se quiere el bloque más pequeño posible. Compara /24, /25, /26 y /27. Descarta tres con argumentos y completa la ficha elegida para .75.

### 30. Ensayo final del festival

El festival dispone de 192.168.90.0/24. Venta necesita 42 hosts y Control 50, incluidas las puertas. Usa bloques iguales del menor tamaño posible. Taquilla es .78 y Servidor .150. Calcula ambas fichas y demuestra la red de .78 mediante AND. Asigna el primer host de cada LAN al router y el último de Venta al Lector. El Servidor usa como puerta .130, libre. Explica qué ocurre en Taquilla → Lector y Taquilla → Servidor, y corrige el fallo.
