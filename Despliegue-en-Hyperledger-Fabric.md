Para desplegar una red de Hyperledger Fabric, debemos configurar y generar varios archivos esenciales y seguir una serie de comandos específicos. En este ejemplo, se va a desplegar una red con dos máquinas virtuales, donde se desplegará un orderer y dos organizaciones. El orderer y la organización 1 (Org1) estarán en la máquina virtual 1 (MV1); la organización 2 (Org2) estará en la máquina virtual 2 (MV2).

El archivo _crypto-config.yaml_ es crucial para definir la estructura y configuración de la red blockchain. Este archivo especifica las organizaciones participantes, sus dominios, los nodos de tipo orderer y los pares (peers). También define la generación de materiales criptográficos (certificados y llaves) necesarios para la autenticación y comunicación segura entre los nodos de la red.

- __OrdererOrgs__: Define las organizaciones que actúan como nodos orderer. Se especifican el nombre de la organización, el dominio y se activan las Organizational Units (OU) para los nodos.
- __PeerOrgs__: Define las organizaciones que actúan como pares. En este ejemplo, hay dos organizaciones, Org1 y Org2, cada una con un nodo de par. Se definen el nombre de la organización, el dominio, se activan las Organizational Units (OU) para los nodos y se define el número de nodos de par junto con el número de usuarios asociados a la organización.

Para generar los materiales criptográficos definidos en el archivo _crypto-config.yaml_, utilizamos la herramienta _cryptogen_.

_cryptogen generate --config=./crypto-config.yaml_

La variable de entorno _FABRIC_CFG_PATH_ se utiliza para especificar la ruta donde se encuentran los archivos de configuración de Fabric, como _configtx.yaml_ y otros archivos YAML necesarios para configurar y desplegar la red.

_export FABRIC_CFG_PATH=/home/ubuntu/fabric-samples/red-propia_

Para configurar y desplegar una red de Hyperledger Fabric, el archivo _configtx.yaml_ es fundamental. Este archivo define la configuración del canal, las organizaciones participantes y las políticas de consenso. Aquí se explicará la estructura y contenido del archivo _configtx.yaml_ que se utiliza para la configuración de la red.

- __Organizations__: Este apartado define las organizaciones participantes en la red, incluyendo tanto los nodos orderer como los nodos peer.
  - OrdererOrg: Define la organización del nodo orderer. Incluye el nombre de la organización, su ID, el directorio MSP (Membership Service Provider) y las políticas de acceso (lectura, escritura, administración y validación de bloques).
  - Org1: Define la primera organización peer (Org1). Incluye el nombre, ID, directorio MSP, políticas de acceso y los anchor peers.
  - Org2: Define la segunda organización peer (Org2) con la misma estructura a la de Org1.
- __Capabilitites__: Este apartado define las capacidades del canal, el orden y la aplicación. En este caso, se utilizan las capacidades de la versión 2.0 de Hyperledger Fabric.
- __Application__: Define las configuraciones por defecto para las aplicaciones, incluyendo políticas de acceso y capacidades.
- __Orderer__: Define las configuraciones por defecto del nodo orderer, incluyendo el tipo de orden, direcciones, tamaño de los lotes y políticas de acceso.
- __Channel__: Define las configuraciones por defecto para los canales, incluyendo las políticas de acceso y capacidades.
- __Profiles__: Define los perfiles de configuración para la red, incluyendo el genesis block y la configuración del canal.
  - TwoOrgsOrdererGenesis: Define el perfil para el genesis block, incluyendo las organizaciones orderer y sus capacidades.
  - TwoOrgsChannel: Define el perfil para la configuración del canal, incluyendo las organizaciones participantes y sus capacidades.

El siguiente paso que hay que hacer es crear el canal. Con el siguientes comando, se va a configurar y generar el archivo genesis block.

_configtxgen -profile TwoOrgsOrdererGenesis -outputBlock ./channel-artifacts/genesis.block -channelID system-channel_

Y la transacción del canal, lo que permite proceder con la creación y gestión de la red blockchain en Hyperledger Fabric.

_configtxgen -profile TwoOrgsChannel -outputCreateChannelTx ./channel-artifacts/channel.tx -channelID mychannel_

Para continuar con la configuración y despliegue de una red de Hyperledger Fabric, es necesario definir y actualizar los anchor peers para cada organización. Los peers de anclaje son nodos peer dentro de una organización que actúan como puntos de comunicación principales para el canal.

_configtxgen -profile TwoOrgsChannel -outputAnchorPeersUpdate ./channel-artifacts/Org1MSPanchors.tx -channelID mychannel -asOrg Org1MSP_  
_configtxgen -profile TwoOrgsChannel -outputAnchorPeersUpdate ./channel-artifacts/Org2MSPanchors.tx -channelID mychannel -asOrg Org2MSP_

De esta manera vamos a tener los siguientes elementos en la red:
- genesis.block: Es el bloque genesis que inicia la cadena de bloques en la red.
- channel.tx: Es el archivo de transacción utilizado para crear un nuevo canal en la red.
- Org1MSPanchors.tx y Org2MSPanchors.tx: Son archivos de transacción que actualizan los peers de anclaje de las organizaciones Org1 y Org2 respectivamente.

El siguiente paso es definir y configurar los archivos _docker-compose.yaml_. Estos archivos describen cómo se deben levantar los contenedores Docker para los nodos de la red. En este ejemplo, utilizamos dos archivos _docker-compose_ para dos máquinas virtuales (MV):
- _docker-compose-org1.yaml_ en la MV1, que levanta el contenedor para el orderer y el peer de la organización Org1. Se define la versión, los volumes persistentes para los contenedores orderer y peer de Org1, la red en la que se comunican los contenedores y los servicios a desplegar:
  - __orderer.example.com__: nombre del contenedor, imagen de Docker a utilizar (hyperledger/fabric-orderer:latest), environment (Variables de entorno necesarias para la configuración del orderer), volumes (Montaje de volúmenes para compartir archivos necesarios, como el bloque génesis y la MSP) y networks (Red en la que se comunica el contenedor).
  - __peer0.org1.example.com__: Similar configuración para el peer de Org1, especificando la imagen de Docker, variables de entorno, volúmenes y red.

- _docker-compose-org2.yaml_ en la MV2, que levanta el contenedor para el peer de la organización Org2. Se define la versión, los volumes persistentes para el contenedor peer de Org2, la red y el servicio a desplegar:
  - __peer0.org2.example.com__: Similar configuración al peer de Org1, pero con puertos y MSP específicos para Org2.

En cada máquina virtual, se ejecutan los siguientes comandos para levantar los contenedores:

En la MV1: _docker-compose -f docker-compose-org1.yaml up -d_  
En la MV2: _docker-compose -f docker-compose-org2.yaml up –d_  

Esto iniciará los contenedores definidos en cada archivo docker-compose, configurando así la red de Hyperledger Fabric con un orderer y dos organizaciones en diferentes máquinas virtuales.

Un canal es una subred de la red blockchain donde se pueden realizar transacciones específicas entre los miembros del canal. En el siguiente apartado, se detallan los pasos y comandos necesarios para que Org1 se una al canal llamado mychannel.
