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


