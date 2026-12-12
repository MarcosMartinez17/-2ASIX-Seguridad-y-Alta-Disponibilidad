## Parte A · Cortafuegos del propio equipo (cadena input)
Protegemos a dmz-vpn: ¿quién puede hablar con ella?

## A.1 Tabla de reglas (antes de escribir comandos)
Política por defecto: **drop**. Solo se permite lo que aparece en la tabla.

| # | Origen | Protocolo / puerto | Acción | Motivo |
|---|--------|--------------------|--------|--------|
| 1 | cualquiera (conexiones ya aceptadas) | estado `established,related` | accept | Que vuelvan las respuestas a lo que dmz-vpn ya ha iniciado o aceptado |
| 2 | interfaz de gestión `enp0s3` | cualquiera | accept | Para no quedarnos sin acceso por SSH desde el anfitrión |
| 3 | `lo` (loopback) | cualquiera | accept | La máquina necesita hablar consigo misma (por ejemplo, DNS local en 127.0.0.53) |
| 4 | cliente `203.0.113.50` | tcp/22 | accept | SSH solo desde el cliente autorizado |
| 5 | cualquiera | icmp `echo-request` | accept | Permitir `ping` para comprobar que el equipo está vivo |
| 6 | cualquiera | udp/1194 | accept | Puerto de OpenVPN, para no romper la Práctica 2 |
| — | todo lo demás | — | drop (política) | Principio de mínimo privilegio |

## A.2: escribir las reglas

Paso 1: partir de cero
sudo nft flush ruleset

Paso 2: crear la tabla y la cadena input con política accept
sudo nft add table inet practica
sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'

Paso 3: añadir las reglas, una por una
sudo nft add rule inet practica input ct state established,related accept
sudo nft add rule inet practica input iifname enp0s3 accept
sudo nft add rule inet practica input iifname lo accept
sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept
sudo nft add rule inet practica input icmp type echo-request accept
sudo nft add rule inet practica input udp dport 1194 accept

Paso 4: comprobar antes de activar el drop

<img width="655" height="205" alt="image" src="https://github.com/user-attachments/assets/b6abb7a2-507b-45c2-a9b9-ff715939e753" />

Paso 5: activar la política drop
sudo nft add chain inet practica input '{ policy drop ; }'

Paso 6: ver el resultado final
<img width="650" height="210" alt="image" src="https://github.com/user-attachments/assets/aca3de75-3e64-47db-9742-1cd60fb91aab" />

Pregunta de comprobación: ¿qué habría pasado si hubieras puesto policy drop antes de la regla 2?

Me habría quedado sin acceso a dmz-vpn. Mi SSH entra por enp0s3, y solo la regla 2 permite ese tráfico. Sin ella, los paquetes no coincidirían con ninguna regla de accept y caerían en la política drop, así que la sesión se cortaría y habría que recuperar el control desde la consola de VirtualBox con sudo nft flush ruleset. Por eso la política drop se pone al final, una vez que todas las reglas están escritas.


## A.3 Comprobar desde cliente
Paso 1: ping (en cliente)

<img width="576" height="71" alt="image" src="https://github.com/user-attachments/assets/ea26895c-0f1a-4aa3-a629-fc6f3db3aa2a" />

Paso 2: nmap (en cliente)
nmap -Pn -p 22,80,1194 203.0.113.10

<img width="261" height="93" alt="image" src="https://github.com/user-attachments/assets/ba4183d2-0059-4f71-9f33-76e9b16da44c" />

Paso 3: ssh

<img width="676" height="742" alt="image" src="https://github.com/user-attachments/assets/a655f5e2-3fa8-4336-b4f7-3e6e75afd332" />

| Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|
| ping | Responde: la regla 5 acepta icmp echo-request | 2 enviados, 2 recibidos, 0% de pérdida |
| ssh (22) | Entra: la regla 4 permite SSH desde 203.0.113.50 | Pide contraseña y abre sesión en dmz-vpn |
| puerto 80 | filtered: no hay regla y la política drop lo descarta | `80/tcp filtered http` |


¿Qué significa `filtered`?

nmap envía un paquete SYN al puerto y no recibe ninguna respuesta: ni SYN-ACK (que
indicaría puerto abierto) ni RST (puerto cerrado). Como no puede saber cuál de los
dos casos es, deduce que un cortafuegos está filtrando el tráfico. Aquí se debe a que
la política por defecto es `drop`, que descarta el paquete en silencio.

## Parte B · Cortafuegos de paso (cadena forward)
### B.1 Listado traducido a tabla

Política por defecto: **drop**.

| # | Origen | Destino | Protocolo / puerto | Acción | Motivo |
|---|--------|---------|--------------------|--------|--------|
| 1 | cualquiera (conexiones ya aceptadas) | cualquiera | estado `established,related` | accept | Que vuelvan las respuestas de las conexiones permitidas |
| 2 | cliente `203.0.113.50` | srv-hmi `10.0.20.20` | tcp/8080 | accept | El cliente solo puede abrir conexiones a la web |
| 3 | cliente `203.0.113.50` | srv-hmi `10.0.20.20` | icmp `echo-request` | accept | El cliente puede hacer ping a srv-hmi |
| — | todo lo demás entre EXT y LAN | | | drop (política) | Mínimo privilegio |


### B.2: escribir las reglas

Paso 1: crear la cadena forward
sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'

Paso 2: añadir las 3 reglas
sudo nft add rule inet practica forward ct state established,related accept
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept

Paso 3: comprobar antes del drop

<img width="931" height="183" alt="image" src="https://github.com/user-attachments/assets/6b1ac026-9b99-4497-be08-8e666bba12b5" />

Paso 4: activar el drop

<img width="912" height="167" alt="image" src="https://github.com/user-attachments/assets/575b0b3c-396a-4125-abaa-4adce9ec9ffa" />

Paso 5: pruebas

<img width="585" height="576" alt="image" src="https://github.com/user-attachments/assets/55c58dfd-5b91-4b49-9421-bfb77aa179ad" />


### B.3 Qué pasa si falta la regla de estado

Paso 1: dejar tcpdump escuchando
sudo tcpdump -ni any tcp port 8080

Paso 2: borrar la regla de estado
sudo nft delete rule inet practica forward handle 9
sudo nft -a list chain inet practica forward

Paso 3: lanzar la prueba

<img width="475" height="35" alt="image" src="https://github.com/user-attachments/assets/1a9a1e9d-c8a2-4b13-9a17-1ce701643cc1" />

Paso 4: observar y guardar

<img width="958" height="72" alt="image" src="https://github.com/user-attachments/assets/f27b4c27-951c-4346-9b76-96e48cf2f1fa" />

Paso 5: restaurar la regla al principio
sudo nft insert rule inet practica forward ct state established,related accept
sudo nft -a list chain inet practica forward

Comprobar:

<img width="427" height="440" alt="image" src="https://github.com/user-attachments/assets/4157b24e-f07f-4b1c-88f3-c877d1cb5543" />


### B.4 DROP frente a REJECT

Prueba 1: drop

sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 drop
sudo nft -a list chain inet practica forward

<img width="927" height="205" alt="image" src="https://github.com/user-attachments/assets/278a4972-42cd-45a1-8040-a3ceba8f8c13" />

Máquina: cliente
time curl -m 5 http://10.0.20.20:22/
time nmap -Pn -p 22 10.0.20.20

<img width="480" height="105" alt="image" src="https://github.com/user-attachments/assets/47e9ae1f-cdc5-4c63-827c-ead02ce155f9" />

<img width="540" height="212" alt="image" src="https://github.com/user-attachments/assets/b9c78cb4-9ccd-4f5e-9c14-f00acb5178ec" />

Prueba 2: reject
sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject
sudo nft -a list chain inet practica forward

<img width="925" height="181" alt="image" src="https://github.com/user-attachments/assets/c2e39277-f04d-4683-be00-5e42c3b89ff4" />

Máquina: cliente
##
<img width="722" height="317" alt="image" src="https://github.com/user-attachments/assets/f4029ea2-98ab-42d7-8007-2a95c8fb04d0" />

Prueba 3: reject with tcp reset

<img width="957" height="228" alt="image" src="https://github.com/user-attachments/assets/b6bc85ee-7bb0-44f8-8e4c-d1509bedbdcc" />

Máquina: cliente

<img width="731" height="323" alt="image" src="https://github.com/user-attachments/assets/c67b784e-a6e6-4bbe-93b6-6d178c269147" />

<img width="920" height="160" alt="image" src="https://github.com/user-attachments/assets/737a3327-20d3-4ae4-8f1a-5c771957c019" />

Cuál elegiría hacia Internet? ¿Y hacia los usuarios de la LAN?

Hacia Internet elegiría `drop`: no responde nada, el atacante pierde tiempo esperando
y el escaneo es más lento. Además no confirma que hay un equipo detrás ni qué puertos
cierra. Hacia los usuarios de la LAN elegiría `reject`: son usuarios legítimos y, si un
servicio no está permitido, es mejor que el error sea inmediato (`Connection refused`)
que dejarles esperando un timeout sin saber qué pasa, lo que además facilita el
diagnóstico.

## Parte C · Fichero y persistencia
Paso 1: añadir la regla de registro

sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter
sudo nft -a list chain inet practica forward

<img width="957" height="242" alt="image" src="https://github.com/user-attachments/assets/fd3acb19-be7e-4d74-a6f9-ee6ef2c855e3" />

Paso 2: generar tráfico descartado

<img width="585" height="323" alt="image" src="https://github.com/user-attachments/assets/c0729fbf-c7a1-4309-872b-a1c5f415c84e" />

Todos esos puertos salen filtered, porque ninguna regla los permite.

Paso 3: revisar registro y contador

<img width="945" height="573" alt="image" src="https://github.com/user-attachments/assets/455fc8bc-fb2e-4560-8611-39b0c6108e30" />


Campos de la línea de registro:

| Campo | Significado |
|---|---|
| `IN` | Interfaz por la que entró el paquete a dmz-vpn (enp0s8, el lado EXT) |
| `OUT` | Interfaz por la que habría salido (enp0s9, el lado LAN) |
| `SRC` | Dirección IP de origen (203.0.113.50, el cliente) |
| `DST` | Dirección IP de destino (10.0.20.20, srv-hmi) |
| `PROTO` | Protocolo del paquete (TCP) |
| `DPT` | Puerto de destino (uno del 20 al 30, el que sondeaba nmap) |

¿Qué cuenta el `counter`?

Los paquetes y bytes que llegan a esa regla, es decir, los que
ninguna regla anterior aceptó. Como `limit` va antes que `counter`, solo se cuentan los que
superan el límite de 5 por minuto, no todos los descartados; por eso el contador y el
número de líneas del registro coinciden aproximadamente.

## Parte C · Fichero y persistencia
C.1: crear el fichero

cat > ~/practica4.nft << 'EOF'
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname "enp0s3" accept
    iifname "lo" accept
    ip saddr 203.0.113.50 tcp dport 22 accept
    icmp type echo-request accept
    udp dport 1194 accept
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
    ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
    limit rate 5/minute log prefix "FW-DROP-FWD: " counter
  }
}
EOF
cat ~/practica4.nft

C.2: comprobar la sintaxis sin aplicar

<img width="505" height="85" alt="image" src="https://github.com/user-attachments/assets/574d6e72-5451-40b2-b7c7-b17c9ebb4b89" />

Si no hay errores, no imprime nada y echo $? da 0. La opción -c (check) analiza el fichero sin tocar las reglas activas.


C.3: provocar un error a propósito
sed -i 's/tcp dport 8080/tcp dpor 8080/' ~/practica4.nft
sudo nft -c -f ~/practica4.nft

<img width="762" height="110" alt="image" src="https://github.com/user-attachments/assets/b73697e4-a088-484c-9795-ece2f9ca6ff3" />

Corrígelo y vuelve a comprobar:

<img width="728" height="81" alt="image" src="https://github.com/user-attachments/assets/d8d1807f-6fc6-4040-9543-b3e28a74be21" />

C.4: cargarlo y probar

<img width="943" height="451" alt="image" src="https://github.com/user-attachments/assets/a60a10b0-e189-4694-8df5-afe96e04cf03" />

Máquina: cliente

<img width="541" height="592" alt="image" src="https://github.com/user-attachments/assets/be035470-8c91-427f-9e49-e2edc1f98abb" />

C.5: guardar el fichero en el repositorio


Qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?

Se aplica de forma atómica: nft carga todo el fichero como una sola transacción, así que
o se aplican todas las reglas o no se aplica ninguna. Si hay un error, el cortafuegos
no se queda a medias, y con `-c` puedo detectarlo antes de tocar nada. Además el fichero
es reproducible (se carga igual cada vez, con el orden de reglas fijado), se puede
versionar en Git y se puede cargar al arrancar para que las reglas no se pierdan.

## Parte D · Caza de errores
D.1: crear el fichero roto
cat > ~/roto.nft << 'EOF'
#!/usr/sbin/nft -f
flush ruleset

define EXT     = "enp0s8"
define LAN     = "enp0s9"
define CLIENTE = 203.0.113.50
define HMI     = 10.0.20.20

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname $LAN tcp dport 22 counter accept
    iifname $EXT icmp type echo-request counter accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ip saddr 203.0.113.0/24 counter drop
    ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
  }
}
EOF

D.2: cargarlo y anotar los síntomas
sudo nft -f ~/roto.nft
Máquina: cliente

<img width="522" height="120" alt="image" src="https://github.com/user-attachments/assets/f9410be8-248c-449e-817c-1208bc417d92" />

<img width="545" height="125" alt="image" src="https://github.com/user-attachments/assets/d89b0557-54e0-4619-82e0-7e686d3191d7" />

Se queda congelado:

<img width="546" height="52" alt="image" src="https://github.com/user-attachments/assets/b3fd5860-5a63-47b6-97b3-84407cb0c794" />

<img width="478" height="60" alt="image" src="https://github.com/user-attachments/assets/ed3fae52-b1ba-476e-a7eb-4d23dfbfc069" />

D.3: diagnóstico

<img width="962" height="287" alt="image" src="https://github.com/user-attachments/assets/2c7e2e5f-4c4b-4863-a06e-e17f7defbb45" />

Máquina: dmz-vpn
sudo tcpdump -ni enp0s8 tcp port 22

Maquina cliente:

<img width="541" height="150" alt="image" src="https://github.com/user-attachments/assets/948d0c4e-8df5-448d-8bf2-60b8a9fcf18d" />

<img width="951" height="88" alt="image" src="https://github.com/user-attachments/assets/e4054f9b-4331-466f-978c-fbbdebb8d735" />

Máquina: srv-hmi 
sudo tcpdump -ni any tcp port 8080

Máquina: cliente: curl -m 5 http://10.0.20.20:8080/

<img width="462" height="60" alt="image" src="https://github.com/user-attachments/assets/72de5aa5-7da4-4053-bbd6-b6860f1a60c4" />

D.4: los tres errores y cómo arreglarlos
sudo nft -c -f ~/roto.nft && sudo nft -f ~/roto.nft

Error 1: SSH aceptado por la interfaz equivocada
Síntoma: nmap marca el 22 como filtered y ssh se cuelga.
Cómo lo descubres: en nft list ruleset la regla del 22 tiene counter packets 0, y el tcpdump muestra que el SYN entra por enp0s8.
Causa: la regla usa iifname $LAN (enp0s9), pero el cliente llega por EXT (enp0s8).
Arreglo:
sed -i 's/iifname \$LAN tcp dport 22/iifname \$EXT tcp dport 22/' ~/roto.nft

Prueba desde cliente: nmap -Pn -p 22 203.0.113.10 debe dar open

<img width="556" height="98" alt="image" src="https://github.com/user-attachments/assets/a21263a8-c2df-4764-aba1-798ded23495d" />

Error 2: un drop anterior se come la regla de accept
Síntoma: curl sigue dando timeout y en srv-hmi no llega ningún paquete.
Cómo lo descubres: en nft list ruleset, el contador de la regla drop sube con cada curl, y el del accept del 8080 sigue en 0. El tcpdump de srv-hmi no muestra nada.
Causa: el primer veredicto gana. ip saddr 203.0.113.0/24 drop coincide con el cliente antes de llegar a la regla que lo acepta.
Arreglo (quitar la regla drop, que además es redundante con la política):

sed -i '/ip saddr 203.0.113.0\/24 counter drop/d' ~/roto.nft

Error 3: falta la regla de estado en forward
Solo se ve después de arreglar el error 2.

Síntoma: curl sigue dando timeout.
Cómo lo descubres: el tcpdump de srv-hmi muestra el SYN entrando y varios SYN-ACK retransmitidos sin respuesta (igual que en B.3). En dmz-vpn el contador de la regla del 8080 sube, pero la respuesta no vuelve.
Causa: forward no tiene ct state established,related accept, así que el SYN-ACK de vuelta cae en la política drop.
Arreglo: sed -i '/hook forward/a\    ct state established,related accept' ~/roto.nft

Verificación final

<img width="962" height="308" alt="image" src="https://github.com/user-attachments/assets/c23944c2-d3f2-44f5-9349-80ffed114242" />


<img width="537" height="141" alt="image" src="https://github.com/user-attachments/assets/d886928f-ba36-44a0-bb53-709e8afab73d" />

<img width="637" height="173" alt="image" src="https://github.com/user-attachments/assets/9a7c5ce0-d4c1-470e-80f6-b3eeb6ef64fa" />

D.5: restaurar la Práctica 2

<img width="860" height="470" alt="image" src="https://github.com/user-attachments/assets/a2740baf-f90f-4ebd-b1e7-574f44d48ac4" />

Paso 3: comprobar el servicio OpenVPN

<img width="868" height="105" alt="image" src="https://github.com/user-attachments/assets/de07365f-aba8-4e73-977d-e058cce90339" />

Paso 4: probar la VPN

<img width="955" height="171" alt="image" src="https://github.com/user-attachments/assets/026fcd7d-a160-48d4-815e-f3b27fec4de7" />


## Preguntas de reflexión

1. ¿Por qué las reglas que protegen a srv-hmi van en `forward` y no en `input`?

Porque dmz-vpn funciona como un portero que deja pasar paquetes de una red a otra.
La cadena `input` mira solo lo que va **dirigido a dmz-vpn**, como el correo que lleva
su nombre. Lo que el cliente manda a srv-hmi no lleva el nombre de dmz-vpn: solo **pasa
por ella** de camino. Ese tráfico lo revisa `forward`. Si pusiera las reglas en `input`,
nunca se aplicarían a ese tráfico.

2. ¿Qué significa que "el primer veredicto gana"? Ejemplo de mi práctica.

Significa que el cortafuegos lee las reglas de arriba abajo y, cuando una encaja con el
paquete, hace lo que dice (aceptar o descartar) y **no sigue leyendo**. Es como una cola
con varios carteles: te haces caso del primero que te afecta.

Ejemplo: en `roto.nft` había una regla que descartaba todo lo que viniera de la red
203.0.113.0/24, puesta **antes** de la regla que aceptaba al cliente en el puerto 8080.
El cliente pertenece a esa red, así que el cortafuegos lo descartaba en la primera regla
y nunca llegaba a leer la que lo aceptaba.

3. En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usé y por qué importa saber dónde mirar?

Usé `tcpdump` en srv-hmi, que muestra los paquetes que llegan y salen. El cliente solo
veía "Connection timed out", un mensaje que no dice **dónde** falla. En srv-hmi vi que
la petición **sí llegaba** y que el servidor contestaba, pero la respuesta no volvía al
cliente. Así supe que el fallo estaba en el camino de vuelta (en dmz-vpn). Es como un
paquete perdido: hay que mirar en cada punto del camino para saber dónde se pierde.

4. ¿Qué diferencia hay entre `filtered` y `closed` en nmap? ¿Qué información recibe un atacante?

- `closed` (cerrado): el equipo responde "aquí no hay nada". Es como llamar a un timbre
  y que alguien conteste "no es aquí". El atacante sabe que el equipo existe y que ese
  puerto está libre.
- `filtered` (filtrado): nadie responde. Es como llamar y que no conteste nadie. El
  atacante no sabe si hay algo detrás ni si el puerto está abierto o cerrado, solo que
  algo lo bloquea, y además pierde tiempo esperando.

5. Si mañana añado un servicio nuevo en srv-hmi, ¿qué tendría que tocar en el cortafuegos? ¿Y si lo olvido?

Tendría que añadir en `forward` una regla que permita el puerto del servicio nuevo, y
guardarla también en el fichero `practica4.nft`. Si me olvido, el servicio funcionaría
en srv-hmi, pero el cortafuegos descartaría todas las conexiones que llegan desde fuera
(la política es `drop`): el cliente vería un error de tiempo agotado y nmap diría
`filtered`. Se detecta mirando el registro, donde aparecerían paquetes descartados hacia
ese puerto nuevo.

6. ¿Por qué se comprueba un fichero con `nft -c` antes de cargarlo?

Para encontrar errores de escritura **sin aplicar nada**, como el corrector ortográfico
antes de enviar un correo. Si cargara un fichero con errores directamente, el
cortafuegos podría quedarse a medias o dejarme sin acceso a la máquina. Eso sí: `-c` solo
detecta fallos de escritura, no de lógica. `roto.nft` pasa la comprobación y aun así no
funciona, porque sus errores son de lógica (interfaz equivocada, reglas mal ordenadas...).



