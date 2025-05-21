Antes de ejecutar los comandos para crear y unirse al canal, es necesario configurar las variables de entorno para Org1. Estas variables especifican la configuración del peer que está ejecutando los comandos.
Deshabilita TLS (Transport Layer Security) para el peer. En un entorno de producción, generalmente se habilitaría TLS para mayor seguridad.

_export CORE_PEER_TLS_ENABLED=false_

Especifica el MSP (Membership Service Provider) ID local del peer, que en este caso es Org1MSP.

_export CORE_PEER_LOCALMSPID=Org1MSP_

Especifica el camino al directorio MSP que contiene los certificados y las claves de la identidad administrativa de Org1.

_export CORE_PEER_MSPCONFIGPATH=/home/ubuntu/fabric-samples/org1.example.com/users/Admin.org1.example/msp_

Define la dirección del peer peer0 de Org1.

_export CORE_PEER_ADDRESS=peer0.org1.example.com:7051_

El siguiente comando crea un canal llamado mychannel. Este canal será administrado por el orderer especificado.

_peer channel create -o orderer.example.com:7050 -c mychannel -f ./channel-artifacts/channel.tx --outputBlock ./channel-artifacts/mychannel.block_

-  _-f ./channel-artifacts/channel.tx_: Archivo de configuración del canal que especifica los parámetros y las políticas del canal.
-  _--outputBlock ./channel-artifacts/mychannel.block_: Archivo de salida donde se guarda el bloque génesis del canal.
  
Una vez que el canal ha sido creado, el peer de Org1 se une al canal utilizando el bloque génesis del canal (mychannel.block).

_peer channel join -b ./channel-artifacts/mychannel.block_

Para verificar que el peer se ha unido correctamente al canal, se puede listar los canales a los que el peer está unido: _peer channel list_.
