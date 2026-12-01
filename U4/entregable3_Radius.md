## Práctica 3 · Autenticación centralizada con RADIUS en la pasarela
### Parte 1 · El servidor srv-radius
### 1.1 Direccionamiento
Maquina: srv-radius

<img width="701" height="226" alt="image" src="https://github.com/user-attachments/assets/27e1be27-8fba-49e4-a909-84b97b83b351" />

### 1.1 Direccionamiento

Se ha configurado la maquina `srv-radius` con una interfaz NAT de gestion y otra conectada a la red interna `net-lan`, con la direccion `10.0.20.40/24`. Se ha comprobado la conectividad con la pasarela `dmz-vpn` (`10.0.20.1`) mediante ping, obteniendo dos respuestas y un 0% de paquetes perdidos. 
Para permitir esta comprobacion se ha añadido una regla ICMP en el cortafuegos de la pasarela.

### Parte 1.2 - Instalar FreeRADIUS
sudo apt update
sudo apt install -y freeradius freeradius-utils

Detener servivicio:
sudo systemctl stop freeradius

Comprobar la instalacion

<img width="957" height="277" alt="image" src="https://github.com/user-attachments/assets/a87e363d-b1ed-48f7-bc1f-541df43d17d8" />

### 1.3 - Declarar dmz-vpn como cliente RADIUS.

Generar secreto:

<img width="366" height="61" alt="image" src="https://github.com/user-attachments/assets/fa75da7b-ac69-4107-8a40-745cd13b179d" />
LpvyLFXDAkncAZYunt/XZXIaFo+2AQwn

Configurar clients.conf

<img width="492" height="102" alt="image" src="https://github.com/user-attachments/assets/11d0e42e-d784-4855-943b-b56192c9b6c5" />

En el local host:

<img width="267" height="60" alt="image" src="https://github.com/user-attachments/assets/3bb8fc53-6cee-45e9-9db5-ca496f1cb319" />

### 1.4: crear los usuarios.
Paso 1 - Crear los usuarios

<img width="900" height="65" alt="image" src="https://github.com/user-attachments/assets/fcfcab8d-b1b1-484d-934c-2a9f94c8fce6" />

Comprobar la configuracion

sudo freeradius -XC

<img width="281" height="73" alt="image" src="https://github.com/user-attachments/assets/70fb0707-be92-4fd5-a9b3-6ef963b51b57" />


### Parte 1.5 - Probar FreeRADIUS con radtest
Paso 1 - Arrancar FreeRADIUS en modo depuracion

sudo systemctl stop freeradius
sudo freeradius -X

<img width="728" height="208" alt="image" src="https://github.com/user-attachments/assets/42ac8b4b-6695-46e3-9cbe-744d2c9ca8e7" />

Abrir la segunda consola

Paso 2: Probar la autenticacion correcta

<img width="682" height="205" alt="image" src="https://github.com/user-attachments/assets/4650c636-21e2-4756-8d35-80de4c2868b4" />

### 1.5 Prueba de autenticacion correcta

Desde la maquina `srv-radius` se ha realizado una prueba de autenticacion utilizando `radtest` con el usuario `tecnico01`. FreeRADIUS ha comprobado las credenciales y ha respondido con `Received Access-Accept`, confirmando que el usuario puede autenticarse correctamente.


contraseña incorrecta

<img width="622" height="203" alt="image" src="https://github.com/user-attachments/assets/df9fd6ef-06d9-4f13-80cb-4288bb70b00d" />

Paso 3: Probar un secreto compartido incorrecto

<img width="632" height="167" alt="image" src="https://github.com/user-attachments/assets/93f36db9-9a44-4cf0-befe-f9b043c178c0" />

Comprobar el registro

<img width="957" height="577" alt="image" src="https://github.com/user-attachments/assets/8a430a23-2d86-444c-b006-12840d5fa8df" />

## Parte 2 · Conectar la pasarela con RADIUS
### Parte 2.1 - Instalar el plugin RADIUS
Instalar el plugin
Maquina: dmz-vpn

sudo apt update
sudo apt install -y openvpn-auth-radius
Comprobar la instalacion

<img width="672" height="98" alt="image" src="https://github.com/user-attachments/assets/d78483ec-ad0d-4588-a173-950feb3a79a0" />

En la maquina dmz-vpn se ha instalado el paquete openvpn-auth-radius, que permite integrar OpenVPN con el servidor FreeRADIUS. Este plugin se encargara de enviar las credenciales de los usuarios a srv-radius para comprobar su autenticacion. Finalmente, se ha verificado la existencia del archivo radiusplugin.so en /usr/lib/openvpn/.

### Parte 2.2 - Configurar el plugin RADIUS
Maquina: dmz-vpn

Paso 1 - Crear el archivo
sudo nano /etc/openvpn/server/radiusplugin.cnf

<img width="857" height="336" alt="image" src="https://github.com/user-attachments/assets/5612f036-a5f5-41cb-84d4-818d51ac6313" />















