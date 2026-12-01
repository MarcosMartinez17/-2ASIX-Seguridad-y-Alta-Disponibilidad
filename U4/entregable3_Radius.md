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

Paso 2 - Proteger el archivo
sudo chown root:root /etc/openvpn/server/radiusplugin.cnf
sudo chmod 600 /etc/openvpn/server/radiusplugin.cnf

<img width="632" height="62" alt="image" src="https://github.com/user-attachments/assets/c7f0b608-1d4d-4e62-b295-439e8c65107b" />

En dmz-vpn se ha creado el archivo radiusplugin.cnf para conectar OpenVPN con el servidor FreeRADIUS situado en 10.0.20.40. Se han configurado los puertos UDP 1812 para autenticacion y UDP 1813 para accounting, junto con el secreto compartido entre ambas maquinas. Finalmente, se han establecido permisos restrictivos para proteger el archivo de configuracion.


### 2.3 - Modificar server.conf
Paso 1 - Modificar la configuracion

<img width="827" height="463" alt="image" src="https://github.com/user-attachments/assets/5709b586-7206-4b61-958c-a39c68a1a7c5" />

Reiniciar OpenVPN

<img width="657" height="62" alt="image" src="https://github.com/user-attachments/assets/523bce89-2305-410a-9d50-2b275bec6d95" />

<img width="961" height="63" alt="image" src="https://github.com/user-attachments/assets/567fa362-a46f-4ac3-96e8-d2a72b7082a9" />

### Parte 2.4 - Configurar el Cliente
Paso 1 - Modificar cliente.conf

<img width="847" height="337" alt="image" src="https://github.com/user-attachments/assets/2052c7df-a162-41e9-8e55-2548e010fe21" />

En la maquina Cliente se ha modificado el archivo cliente.conf para añadir las directivas auth-user-pass y auth-nocache. La primera permite solicitar el usuario y la contraseña al establecer la conexion VPN, mientras que la segunda evita conservar la contraseña en memoria despues de utilizarla. De esta forma se prepara la autenticacion mediante certificado y credenciales RADIUS

Crear el certificado tecnico03
Paso 1 - Generar una nueva clave y peticion

Maquina: Cliente
cd ~/easy-rsa
./easyrsa gen-req tecnico03 nopass

<img width="532" height="112" alt="image" src="https://github.com/user-attachments/assets/d0629106-487d-4ea1-b304-93a1257a6756" />

<img width="700" height="82" alt="image" src="https://github.com/user-attachments/assets/c7b8c182-3d2a-4343-a91b-dcd28ef4d821" />

Paso 2 - Enviar la peticion a srv-ca
scp ~/easy-rsa/pki/reqs/tecnico03.req srv-ca@10.0.20.30:/tmp/

<img width="580" height="91" alt="image" src="https://github.com/user-attachments/assets/7509cc70-7084-4a1b-a368-9054c1d272fe" />



### Paso 3 - Firmar el certificado de tecnico03

<img width="681" height="201" alt="image" src="https://github.com/user-attachments/assets/cc7fea9e-4a4f-489e-a3c0-6d2542da0ca4" />


Comprobar el certificado

<img width="745" height="60" alt="image" src="https://github.com/user-attachments/assets/32a73190-d1b5-41ac-a9ab-2fcd7bd857f8" />

<img width="841" height="75" alt="image" src="https://github.com/user-attachments/assets/febb187e-da18-42e6-9933-2443befb3a03" />

Paso 4 - Copiar tecnico03.crt al Cliente
Maquinas encendidas: srv-ca y Cliente.

Copiar el certificado
scp srv-ca@10.0.20.30:~/easy-rsa-ca/pki/issued/tecnico03.crt ~/vpn-torrent/

Copiar la clave privada
cp ~/easy-rsa/pki/private/tecnico03.key ~/vpn-torrent/
chmod 600 ~/vpn-torrent/tecnico03.key

<img width="632" height="207" alt="image" src="https://github.com/user-attachments/assets/4aca21cc-c16e-473e-ab38-26834f27e623" />

Paso 5 - Actualizar cliente.conf

<img width="870" height="341" alt="image" src="https://github.com/user-attachments/assets/95b76076-a476-4645-ac1b-8b8d703fdfa0" />

<img width="841" height="143" alt="image" src="https://github.com/user-attachments/assets/39370295-bdb1-4ec2-9c73-5e7e927cb1db" />

### Comprobar FreeRADIUS

<img width="812" height="533" alt="image" src="https://github.com/user-attachments/assets/61e0e6fa-8da9-482c-b633-292d34a9c287" />

Comprobar la conexion con dmz-vpn

<img width="825" height="472" alt="image" src="https://github.com/user-attachments/assets/cf31bf76-7e6e-4c40-be29-ba8bf551df29" />



## Parte 3 · Conectar y comprobar
### Preparar los registros maquina radius
sudo freeradius -X (modo depuracion)

Máquina: dmz-vpn
sudo journalctl -fu openvpn-server@server
Déjala abierta para ver las conexiones y las comprobaciones del certificado y RADIUS.

### Conectar desde Cliente
cd ~/vpn-torrent
sudo openvpn --config cliente.conf

<img width="955" height="342" alt="image" src="https://github.com/user-attachments/assets/602be070-762e-4339-851b-79e2088ab66f" />

### 3.2 Casos que deben fallar

Prueba 1: contraseña incorrecta

<img width="957" height="105" alt="image" src="https://github.com/user-attachments/assets/356079e7-bd34-4e3e-a780-13eb37b15d0f" />


Prueba 2: usuario inexistente
<img width="732" height="327" alt="image" src="https://github.com/user-attachments/assets/79e38dff-5c89-4247-a37a-7bc9e44bd451" />

Prueba 3: quitar auth-user-pass

<img width="843" height="330" alt="image" src="https://github.com/user-attachments/assets/a90cc791-c364-474c-8481-d5d17cfce669" />

<img width="946" height="333" alt="image" src="https://github.com/user-attachments/assets/f5432641-39b6-4cb1-a61a-99215bedb9fb" />

Prueba 4: servidor RADIUS apagado
<img width="960" height="343" alt="image" src="https://github.com/user-attachments/assets/52727dcf-0eaa-4dd7-bdb9-ac284d15b5fa" />

## 3.3 Una sorpresa: ¿quién es quién?

Paso 1 - Comprobar el certificado
<img width="802" height="355" alt="image" src="https://github.com/user-attachments/assets/a0c47517-bcc7-4293-a50d-b59dd09835ca" />

<img width="958" height="802" alt="image" src="https://github.com/user-attachments/assets/94228ed6-7e0f-41c1-89cc-4f948a8c0dd6" />

En la captura se observa:
- VERIFY OK: CN=tecnico03: el certificado es válido.
- Got no response from radius server: falla la autenticación RADIUS.
- AUTH_FAILED: OpenVPN rechaza la conexión.

## Parte 4 - Accounting: registro de conexiones
Paso 1 - Comprobar si existen registros
<img width="640" height="336" alt="image" src="https://github.com/user-attachments/assets/091fcb4a-a5ab-466c-8d9f-7fdb49edf304" />

En FreeRADIUS se generaron correctamente los registros de accounting de la sesion VPN. En el fichero detail aparecio una entrada Start del usuario tecnico01, con la IP de tunel 10.8.0.2, indicando el inicio de la conexion. Mas tarde aparecio la entrada Stop correspondiente, confirmando el cierre normal de la sesio


## arte 5 · La última prueba: certificado revocado
Paso 1 - Revocar el certificado

<img width="612" height="532" alt="image" src="https://github.com/user-attachments/assets/286e8932-aa17-471a-9cdb-73b11e4023d5" />

Paso 2 - Comprobar la revocación

<img width="773" height="85" alt="image" src="https://github.com/user-attachments/assets/9dfbcd2a-86a2-435d-8397-afe6414d47c2" />

Tiene que aparecer una R

<img width="888" height="75" alt="image" src="https://github.com/user-attachments/assets/206ce4b9-6b38-4183-8ff3-d07f3ec83f37" />

Paso 4 - Copiar la CRL a dmz-vpn
<img width="815" height="97" alt="image" src="https://github.com/user-attachments/assets/e932f9a0-1e7e-4804-89e7-63bc6d92a1e1" />

Paso 5 - Intentar conectar con el certificado revocado

<img width="948" height="177" alt="image" src="https://github.com/user-attachments/assets/2867bf80-a4ba-4794-8d04-f663ca9a349a" />

La conexion debe fallar porque el certificado tecnico03 esta revocado.

<img width="957" height="86" alt="image" src="https://github.com/user-attachments/assets/ec8a7621-ca89-455e-bf32-0f949d031031" />

Se ha revocado el certificado tecnico03 desde srv-ca y se ha generado una nueva lista de revocacion (crl.pem), que posteriormente se ha copiado a dmz-vpn.

Al intentar conectarse desde Cliente utilizando el certificado revocado, OpenVPN ha rechazado la conexion. En los registros del servidor se ha comprobado el error certificate revoked.

El rechazo se produce durante la validacion del certificado, antes de llegar a la autenticacion RADIUS. Por tanto, srv-radius no recibe una nueva peticion de autenticacion de esta conexion.

Esta prueba demuestra que un certificado revocado ya no permite acceder a la VPN, aunque se introduzcan un usuario y una contraseña correctos.




