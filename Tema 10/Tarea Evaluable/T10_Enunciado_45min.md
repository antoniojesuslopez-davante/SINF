# Direcciones de red

**1.º DAM · Sistemas Informáticos · Tema 10 · Prueba individual**

Trabajo individual de **45 minutos** sobre **10 puntos**. Muestra las operaciones y escribe las IPv4 completas. Los ejercicios son independientes. Un final como `.45` conserva los tres primeros octetos del caso. 

## Entrega

Entrega la plantilla cumplimentada como `Apellidos_Nombre_T10.odt` o su exportación a PDF. Si trabajas en papel, identifica y entrega las dos hojas.

## 1. Binario y máscara

**6 min · 1,5 puntos**

Convierte 156 a binario de ocho bits y muestra la suma de pesos. Escribe la máscara decimal de `/27`. ¿Es válida `255.255.255.176` como máscara CIDR? Justifica tu decisión en binario.

> **Pista** · Usa las posiciones 128, 64, 32, 16, 8, 4, 2 y 1. Comprueba el orden de los unos y los ceros de la máscara.

## 2. Red mediante AND

**8 min · 2 puntos**

Para `192.168.36.182/27`, escribe el último octeto de la IP y de la máscara en binario. Aplica AND bit a bit. Indica la red completa con prefijo y el valor decimal de la parte de host.

> **Pista** · Compara las dos filas columna a columna. Solo obtienes un uno si las dos entradas valen uno. Comprueba la parte de host por diferencia.

## 3. Dos puestos nuevos

**9 min · 2 puntos**

El único equipo ocupado en una LAN tiene la IP `172.21.6.198/26`. Calcula máscara, red con prefijo, primer y último host, difusión y capacidad útil. De los finales `.191`, `.192`, `.193`, `.198`, `.254` y `.255` elige dos para puestos nuevos y justifica cada descarte.

> **Pista** · El salto se obtiene restando a 256 el último octeto de la máscara. Localiza los dos extremos del bloque y revisa qué direcciones están ocupadas.

## 4. La cámara del taller

**7 min · 1,5 puntos**

Un taller tiene 12 PC, una impresora y una interfaz de router. Elige el bloque más pequeño que los admita entre `/26`, `/27` y `/28`. Repite al añadir una cámara. En ambos casos indica demanda, prefijo, capacidad útil e IP libres. Justifica con cálculos.

> **Pista** · Cuenta todas las interfaces. Con h bits de host, cada LAN de esta prueba admite 2 elevado a h menos dos hosts. Compara los tamaños antes de elegir.

## 5. Cuatro salas de estudio

**15 min · 3 puntos**

Divide `192.168.52.128/25` en cuatro subredes iguales, ordenadas de menor a mayor. Indica bits tomados, nuevo prefijo, máscara y salto. Escribe para cada sala la red, el primer host, el último host y la difusión. Si el primer host es la puerta, ¿cuántos equipos adicionales caben por sala? Justifica el resultado.

> **Pista** · Parte del inicio de la red indicada. Cada bit tomado duplica el número de subredes. Comprueba que las cuatro caben en el bloque original y que ninguna se solapa.
