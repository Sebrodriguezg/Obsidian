# **I**
Comandos.


Instalar Zerotier 
curl -s https://install.zerotier.com | sudo bash


Instalar qtox (telegram)
sudo apt install qtox 


user: sebrodriguezg
password : Sebitas241229*



crear un grupo. (qtox para comunicarnos.)

Comando para instalar el paquete que permite  ver el servidor 
net-tools

Comando para ver el servidor 

Comando para entrar a la red.
sudo zerotier-cli join 9e1948db63be291a

Instalar 
sudo apt install openssh-client


Comandon para mandar archivos. verifica que el protocolo funciona
scp prueba.txt sebrodriguezg@172.26.154.165:/tmp/

Ingreaar a la terminal del otro dispositivo. 

ssh sebrodriguezg@172.26.154.165

-----------------------------------
Como hacer para que no me pidan el password:

Generacion de claves. 

ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""


copiar la clave al servidor:

ssh-copy-id -i ~/.ssh/id_rsa.pub usuario@ip_servidor