# Cálculo de hosts y subredes IPv4

**Sistemas Informáticos · 1.º DAM · Nivel medio · 75–90 min**

Trabaja con subredes de igual tamaño dentro de cada ejercicio. Numéralas desde la primera, incluida la que empieza en la dirección de la red original. Cuando aparezca una dirección abreviada como .35, conserva los tres primeros octetos del caso.

## Cómo empezar

- **Si te dan el prefijo /p**, quedan h = 32 − p bits de host. Calcula 2ʰ direcciones totales y resta dos para obtener los hosts útiles de estas redes. Se reservan la dirección de red y la de difusión (broadcast).
- **Si te piden N subredes**, busca el menor número s que cumpla 2ˢ ≥ N. Suma s al prefijo original.
- **Si te piden H hosts**, busca el menor número h que cumpla 2ʰ − 2 ≥ H. El prefijo será 32 − h.
- **Para localizar un bloque**, calcula 256 menos el valor del octeto parcial de la máscara. Busca el múltiplo del salto igual o inmediatamente inferior al octeto de la IP. Pon a cero los octetos posteriores para obtener la red. El broadcast es la dirección anterior al siguiente bloque.

| Bits a 1 en el octeto parcial | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Valor decimal | 128 | 192 | 224 | 240 | 248 | 252 | 254 |
| Salto | 128 | 64 | 32 | 16 | 8 | 4 | 2 |

## Ejemplo resuelto · ¿Dónde está 192.168.3.83/28?

1. Hay 28 − 24 = 4 bits de red en el último octeto. La máscara es 255.255.255.240.
2. Quedan 4 bits de host. De las 16 direcciones, 14 son útiles.
3. El salto es 256 − 240 = 16. Los bloques empiezan en 0, 16, 32, 48, 64, 80, 96… El 83 está entre 80 y 95.
4. La red comienza en .80 y el siguiente bloque en .96. Por tanto, el broadcast es .95.

**Ficha de respuesta.** Copia esta tabla en cada ejercicio y añade las operaciones y las respuestas razonadas. Usa una fila por subred solicitada.

| Red/prefijo | Máscara | Primera útil | Última útil | Broadcast | Hosts útiles |
|---|---|---|---|---|---:|
| 192.168.3.80/28 | 255.255.255.240 | 192.168.3.81 | 192.168.3.94 | 192.168.3.95 | 14 |

## 1. ¿Cabe todo el aula?

Un aula usa 192.168.12.64/26. Hay 58 ordenadores, 2 impresoras y una puerta de enlace.

1. Calcula los bits de host, la máscara y las direcciones totales y útiles.
2. Determina el rango útil y el broadcast. Asigna la primera IP útil a la puerta de enlace.
3. ¿Cuántos equipos más caben? ¿Podrías añadir dos y un punto de acceso?

<details>
<summary>Ver pista</summary>

Cuenta todos los dispositivos que necesitan IP, incluida la puerta de enlace.

</details>

## 2. El portátil sin etiqueta

Un portátil tiene 192.168.24.173 con máscara 255.255.255.224.

1. Convierte la máscara a prefijo y calcula el salto.
2. Localiza los dos múltiplos consecutivos del salto entre los que se encuentra 173. Completa la ficha de su subred.
3. Decide si .159, .160, .190 y .191 son IP asignables de esa subred. Justifica cada caso.

<details>
<summary>Ver pista</summary>

En el último octeto, 224 en binario es 11100000. Suma sus unos a los 24 anteriores.

</details>

## 3. Cuatro departamentos

Divide 192.168.40.0/24 en cuatro subredes iguales para Recepción, Ventas, Soporte y Dirección, en ese orden.

1. ¿Cuántos bits debes tomar prestados? Calcula el nuevo prefijo y la máscara.
2. Completa una fila por departamento en la ficha. Reserva la última IP útil de cada fila para el router.
3. ¿Cuántos ordenadores admite cada departamento después de esa reserva?

<details>
<summary>Ver pista</summary>

Parte de 2ˢ = 4. El inicio de cada bloque se obtiene sumando el salto al inicio anterior.

</details>

## 4. Seis aulas y dos reservas

El centro dispone de 192.168.50.0/24 y necesita al menos seis subredes iguales. Conserva la mayor capacidad posible por aula.

1. Compara los resultados de tomar 2 y 3 bits. Elige el prefijo.
2. Calcula el número de subredes, los hosts útiles por subred y las subredes que sobran.
3. Completa la ficha para la primera, la sexta y la última subred. ¿Cuál usarías para una séptima aula si asignas en orden?

<details>
<summary>Ver pista</summary>

La primera subred empieza en .0. Para llegar a la sexta se dan cinco saltos.

</details>

## 5. Elegir por cantidad de equipos

Una oficina recibe 172.16.8.0/24. Cada departamento tendrá 27 PC, 2 impresoras, un servidor y una puerta de enlace.

1. Suma los hosts necesarios. Compara los resultados de dejar 5 y 6 bits de host.
2. Elige el bloque más pequeño que sirva. ¿Cuántos departamentos iguales caben en la red original?
3. Completa la ficha del segundo bloque y calcula las IP libres tras instalar los equipos.

<details>
<summary>Ver pista</summary>

Comprueba si las direcciones totales y las utilizables te llevan a la misma decisión.

</details>

## 6. ¿Hace falta pasar por el router?

A tiene 10.1.5.94, B tiene 10.1.5.97 y C tiene 10.1.5.65. Los tres usan /27 y comparten el mismo switch.

1. Calcula el salto y agrupa los equipos por subred. Completa una fila por red distinta.
2. Indica qué parejas se comunican directamente y cuáles necesitan enrutamiento.
3. Propón una puerta de enlace por red usando la última IP útil. Comprueba si hay conflictos y corrígelos sin cambiar las IP de los equipos.

<details>
<summary>Ver pista</summary>

Antes de reservar una dirección para el router, mira si algún equipo ya la utiliza.

</details>

## 7. El salto cambia de octeto

El servidor tiene 172.20.14.77/22. Un técnico propone 172.20.15.255 como IP para una impresora.

1. Obtén la máscara e identifica en qué octeto se produce el salto.
2. Localiza la red, el rango útil y el broadcast. Calcula la capacidad.
3. Valora la propuesta del técnico y decide también si 172.20.14.255 y 172.20.16.1 son asignables dentro de esta red.

<details>
<summary>Ver pista</summary>

Escribe los múltiplos del salto en el tercer octeto. El cuarto puede recorrer de 0 a 255.

</details>

## 8. Ocho sedes

Reparte 10.30.0.0/20 entre ocho sedes del mismo tamaño, numeradas desde 1 y en orden ascendente.

1. Determina el nuevo prefijo, la máscara y el número de hosts por sede.
2. Completa la ficha para las sedes 1, 5 y 8.
3. ¿A qué sede corresponde 10.30.11.200? ¿Puede utilizarse 10.30.9.0 en la sede 5?

<details>
<summary>Ver pista</summary>

Calcula cuántos valores del tercer octeto ocupa cada sede. Una dirección acabada en .0 puede ser útil.

</details>

## 9. Revisar una configuración

En 192.168.70.128/28, el router usa .129. Los PC A, B, C y D tienen respectivamente .128, .142, .143 y .144. Todos usan /28.

1. Completa la ficha e identifica qué equipo puede conservar su IP.
2. Explica el fallo de cada equipo afectado y propón direcciones válidas sin duplicados.
3. ¿Cuántas IP quedan libres tras la corrección? ¿Caben diez PC adicionales?

<details>
<summary>Ver pista</summary>

Distingue la dirección de red, el broadcast y el principio del siguiente bloque.

</details>

## 10. Reto final del centro

Dispones de 192.168.80.0/23. Debes atender ocho aulas iguales, cada una con 54 PC, 3 impresoras, 2 puntos de acceso y una puerta de enlace.

1. Calcula la demanda por aula. Encuentra el prefijo que permita cubrir simultáneamente las ocho aulas y sus equipos.
2. Completa las ocho filas en orden. Usa como puerta de enlace la primera IP útil de cada aula.
3. Asigna el último host útil del aula 6 a un PC. ¿Qué IP, máscara y puerta de enlace tendrá? ¿Se podrían añadir tres PC por aula manteniendo el diseño?

<details>
<summary>Ver pista</summary>

Comprueba los dos límites por separado. ¿Cuántos bits puedes dedicar a crear subredes y cuántos debes conservar para hosts?

</details>


