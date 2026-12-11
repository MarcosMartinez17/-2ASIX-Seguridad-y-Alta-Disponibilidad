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

Falta rellenar la tabla!!!



