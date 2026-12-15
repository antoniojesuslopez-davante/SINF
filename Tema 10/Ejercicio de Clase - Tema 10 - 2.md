# ¿Por qué no llega el mensaje a Córdoba?

**Sistemas Informáticos · 1.º DAM · Tema 10**  
**Práctica guiada · 35 minutos + 5 de ampliación · Cisco Packet Tracer**

TECNORED tiene dos oficinas. En Jaén, PC0 necesita enviar un mensaje a PC2, situado en Córdoba. Monta la red, comprueba en qué momento se interrumpe la comunicación y consigue que el mensaje llegue y la respuesta vuelva.

Trabaja únicamente con la interfaz gráfica. Usa **Config** para los routers, **Desktop** para los ordenadores y el **sobre cerrado** para las pruebas. Deja cerradas las consolas CLI y Command Prompt.

## 1. Monta las dos oficinas · 6 min

Coloca cuatro **PC-PT**, dos switches **2960** y dos routers **1941**. En cada router abre **Config → Settings** y cambia **Display Name** a JAEN o CORDOBA según corresponda.

```mermaid
flowchart TB
    subgraph J["Jaén · 192.168.1.0/24"]
        A["PC0"] --- S["Switch0"]
        B["PC1"] --- S
        S ---|"G0/0"| R["JAEN"]
    end
    R ---|"G0/1 a G0/1 · 10.0.0.0/30"| T["CORDOBA"]
    subgraph C["Córdoba · 192.168.2.0/24"]
        T ---|"G0/0"| U["Switch1"]
        U --- D["PC2"]
        U --- E["PC3"]
    end
```

En **Connections**, elige cable directo (*Copper Straight-Through*) para los equipos de cada oficina y cruzado (*Copper Cross-Over*) para unir los routers.

| Desde | Hasta |
|---|---|
| PC0 · FastEthernet0 | Switch0 · Fa0/1 |
| PC1 · FastEthernet0 | Switch0 · Fa0/2 |
| Switch0 · Fa0/24 | JAEN · G0/0 |
| JAEN · G0/1 | CORDOBA · G0/1 |
| CORDOBA · G0/0 | Switch1 · Fa0/24 |
| Switch1 · Fa0/1 | PC2 · FastEthernet0 |
| Switch1 · Fa0/2 | PC3 · FastEthernet0 |

Los enlaces de los routers pueden seguir en rojo hasta el paso 3. Deja los switches con su configuración inicial.

## 2. Configura los PC y envía el primer mensaje · 6 min

En cada ordenador abre **Desktop → IP Configuration → Static**. Introduce los datos de su fila y deja el DNS vacío.

| Equipo | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

**Cómo hacer una prueba.** En modo **Realtime**, selecciona **Add Simple PDU** (sobre cerrado). Pulsa primero en el origen y después en el destino. Busca en la lista de PDU el resultado *Successful* o *Failed*. Si falla el primer intento, repite una vez por si los equipos aún están averiguando las direcciones MAC mediante ARP.

Copia esta tabla en tus apuntes. Completa la primera fila ahora y las demás cuando llegues al paso indicado.

| Momento | PC0 → PC1 | PC2 → PC3 | PC0 → PC2 |
|---|---|---|---|
| Paso 2 · Solo los PC configurados | | | |
| Paso 3 · Interfaces activas | | | |
| Paso 4 · Solo la ruta de Jaén | | | |
| Paso 4 · Ambas rutas | | | |

**Para comentar en clase.** ¿En qué envío necesita PC0 utilizar su puerta de enlace? Compara las direcciones de destino con la dirección y la máscara de PC0.

## 3. Activa las cuatro interfaces · 7 min

Abre cada router y entra en **Config → INTERFACE**. Selecciona la interfaz indicada, escribe la IP y la máscara y marca **Port Status → On**. Comprueba la máscara incluso si Packet Tracer la rellena automáticamente.

| Router | Interfaz | IPv4 Address | Subnet Mask | Conecta con |
|---|---|---|---|---|
| JAEN | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | Switch0 |
| JAEN | GigabitEthernet0/1 | 10.0.0.1 | 255.255.255.252 | CORDOBA |
| CORDOBA | GigabitEthernet0/0 | 192.168.2.1 | 255.255.255.0 | Switch1 |
| CORDOBA | GigabitEthernet0/1 | 10.0.0.2 | 255.255.255.252 | JAEN |

Espera a que los enlaces estén en verde. Repite los tres envíos y completa la segunda fila. Si algún enlace sigue en rojo, revisa el cable, los puertos utilizados y la casilla **On** de cada extremo del enlace entre routers.

> **Detente antes de añadir rutas.** ¿Basta con que todos los enlaces estén en verde para que PC0 reciba una respuesta de PC2? Explica qué has observado. ¿Qué red le falta conocer al router JAEN?

## 4. Indica el camino de ida y el de vuelta · 9 min

En cada router abre **Config → ROUTING → Static**. Para añadir una ruta debes responder tres preguntas.

| Campo | ¿Qué debes indicar? |
|---|---|
| Network | ¿Cuál es la dirección de la red de la otra oficina? |
| Mask | ¿Qué máscara utiliza esa oficina? |
| Next Hop | ¿Qué IP tiene el router vecino en el enlace entre routers? |

1. En **JAEN**, añade la ruta a Córdoba. Usa **Network** `192.168.2.0`, **Mask** `255.255.255.0` y **Next Hop** `10.0.0.2`. Pulsa **Add** y comprueba que la ruta aparece en la lista.
2. Antes de tocar CORDOBA, repite los envíos y completa la tercera fila. ¿Por dónde debería regresar la respuesta de PC2?
3. En **CORDOBA**, deduce los tres valores para llegar a la oficina de Jaén. Anótalos antes de pulsar **Add**.

   | Router | Network | Mask | Next Hop |
   |---|---|---|---|
   | CORDOBA | __________ | __________ | __________ |

4. Comprueba que la segunda ruta figura en su router. Completa la última fila y prueba también **PC3 → PC1**.

**Si falla el envío entre oficinas**, comprueba que Network identifica una red completa, que Mask corresponde a la oficina de destino y que Next Hop pertenece al router vecino. Revisa también la puerta de enlace de ambos PC.

## 5. Sigue el mensaje y su respuesta · 7 min

1. Cambia de **Realtime** a **Simulation**.
2. En **Edit Filters**, deja visibles únicamente **ICMP** y **ARP**. ICMP permite seguir la solicitud y la respuesta. ARP puede aparecer si falta averiguar alguna dirección MAC.
3. Crea una nueva PDU simple desde **PC0** hasta **PC2**.
4. Avanza con **Capture/Forward**. Sigue los eventos ICMP hasta que la respuesta llegue a PC0.
5. Anota en orden los dispositivos que atraviesa la solicitud. Señala en qué punto sale de la red de Jaén y por dónde regresa la respuesta.

### Antes de terminar

Guarda el proyecto desde **File → Save As** con el nombre `Apellido_Nombre_Dos_Routers.pkt`. Ten preparados para la puesta en común el proyecto, la tabla de pruebas y los tres valores de la ruta que has deducido.

Explica con tus palabras qué diferencia hay entre la **puerta de enlace de PC0** y el **siguiente salto del router JAEN**. Utiliza las dos direcciones IP de tu montaje.

## Reto opcional · 5 min

Guarda una copia del proyecto. En esa copia, abre **CORDOBA → Config → Routing → Static**, selecciona la ruta hacia Jaén y pulsa **Remove**. Envía otra PDU de PC0 a PC2 en modo Simulation.

¿Hasta dónde llega la solicitud? ¿En qué dispositivo se interrumpe la respuesta? Recupera la ruta y demuestra con una última prueba que ambas oficinas vuelven a comunicarse.
