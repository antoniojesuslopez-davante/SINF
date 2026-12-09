# Diseño de la red local del centro en Cisco Packet Tracer

**1.º DAM · Sistemas Informáticos · Trabajo por parejas · 60 minutos**

El centro Davante MEDAC Vandelvira quiere renovar su red cableada. Usad el plano facilitado en clase para decidir dónde colocar los switches, cómo conectar las aulas y cuántos puertos necesita cada zona. Entregaréis una maqueta en Cisco Packet Tracer que retomaréis en la próxima sesión para configurar el direccionamiento IP.

## 1. Localizad las zonas y calculad los puertos · 15 min

Buscad estos espacios en el plano. La columna de previsión indica cuántos equipos habrá que conectar en la instalación completa. La última columna indica cuántos equipos debéis insertar y cablear en la maqueta.

| Zona | Espacio | Previsión de equipos | Equipos en la maqueta |
| --- | --- | ---: | ---: |
| Oeste | 1.º ADM y Finanzas | 6 | 1 PC |
| Oeste | 2.º ADM y Finanzas | 6 | 1 PC |
| Oeste | 1.º Radioterapia | 2 | 1 PC |
| Oeste | 2.º Radioterapia | 2 | 1 PC |
| Oeste | 2.º Infantil | 1 | 1 PC |
| Oeste | 1.º TCAE | 1 | 1 PC |
| Oeste | J.E. | 2 | 1 PC |
| Central | Sala de Profesores | 5 | 1 PC y 1 servidor |
| Este | 1.º SMR Informática | 16 | 1 PC |
| Este | 2.º SMR Informática | 16 | 1 PC |
| Este | Taller de Tecnología | 6 | 1 PC |
| Este | Laboratorio | 3 | 1 PC |
| Este | Simulación TCAE | 1 | 1 PC |
| | **Total** | **67** | **13 PC y 1 servidor** |

- Colocad el router en la **Sala de Profesores**. Podéis ubicar switches en **J.E.**, **Sala de Profesores**, **2.º SMR Informática** y **Taller de Tecnología**.
- Elegid cuántos switches necesita cada zona. Basad el cálculo en los puertos del modelo seleccionado y en la previsión completa de equipos.
- Contad un puerto por equipo final y un puerto por cada extremo de un enlace que termine en un switch. Un enlace entre dos switches ocupa un puerto en cada uno.
- Preved **al menos dos puertos libres por zona** tras conectar todos los equipos previstos. Si hay varios switches en una zona, comprobad también que el reparto cabe en cada uno.

## 2. Montad la topología · 35 min

1. Cread un proyecto y trabajad en la vista **Logical**. Agrupad los dispositivos en **Oeste**, **Central** y **Este**. Orientad las zonas como en el plano.
2. Elegid un router con **tres interfaces Ethernet aptas para conectar redes distintas**. Unid cada zona a una interfaz diferente mediante un enlace entre el router y uno de sus switches.
3. Insertad los switches y los **14 equipos finales** de la última columna. Conectad cada equipo a un switch de su zona. Si una zona tiene varios switches, conectadlos entre sí.
4. Usad cables Ethernet y elegid puertos compatibles. Revisad en ambos extremos de cada enlace a qué dispositivo y puerto llega.
5. Poned nombres que se puedan relacionar con el plano, como `PC-1SMR`, `PC-JE` y `SRV-PROFESORES`. Añadid una nota junto a cada switch indicando su ubicación, puertos disponibles, puertos previstos para equipos y enlaces, y puertos libres.
6. Añadid una nota sobre **la zona Este**. Justificad dónde habéis puesto sus switches e indicad qué tramo de cable mediríais primero en el edificio. Usad los recorridos por el pasillo que permite el plano. La imagen carece de escala, así que basta con identificar el tramo entre dos puntos.

> **Alcance de esta sesión.** Dejad los cables conectados y reservad la configuración de interfaces, direcciones IP y pruebas de conectividad para la siguiente sesión. Los enlaces del router pueden verse en rojo mientras sus interfaces estén pendientes de activación.

## 3. Revisad y entregad · 10 min

- [ ] Cada espacio de la tabla tiene sus equipos representativos conectados y etiquetados.
- [ ] Cada zona llega a una interfaz diferente del router.
- [ ] El cálculo de puertos cubre los 67 equipos previstos, los enlaces y la reserva de dos puertos por zona.
- [ ] El proyecto indica dónde se instalaría cada switch y explica la decisión de la zona Este.

Entregad **un archivo de Packet Tracer** llamado `Red_Centro_Apellido1_Apellido2.pkt`. Incluid en el propio proyecto las notas del cálculo de puertos y de ubicación.