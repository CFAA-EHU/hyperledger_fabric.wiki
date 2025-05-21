El siguiente paso sería desplegar un chaincode para que los peers puedan hacer smartContracts entre ellos y ejecutar transacciones. Desplegar un chaincode en Hyperledger Fabric implica varios pasos, desde empaquetar el chaincode hasta instalarlo, aprobarlo y finalmente comprometerlo en el canal. A continuación, se explica cada uno de los comandos necesarios para este proceso.

Empaquetar el Chaincode (por ejemplo si se escribe un smartContract en go empaquetarlo con todas sus dependencias y crear un .tgz con toda la información del chaincode empaquetada)-

_peer lifecycle chaincode package mycc.tar.gz --path ~/fabric-samples/red-propia/chaincode-go/ --lang golang --label mycc_1_

Instalar el Chaincode en los Peers. Este comando debe ejecutarse en cada peer donde se desee instalar el chaincode, tanto en peer0.org1.example.com como en peer0.org2.example.com.

_peer lifecycle chaincode install mycc.tar.gz_

Aprobar el Chaincode por la Organización. Este comando debe ejecutarse en ambas organizaciones para que cada una apruebe el chaincode.

_peer lifecycle chaincode approveformyorg -o orderer.example.com:7050 --channelID mychannel --name mycc --version 1 --package-id mycc_1:fbf3a62d2d5e9132ef343beef5e33c1c45a4c80762389bf4f52daa770ad7f8f4 --sequence 1_

Comittear el Chaincode en el Canal.

_peer lifecycle chaincode commit -o orderer.example.com:7050 --channelID mychannel --name mycc --version 1 --sequence 1 --peerAddresses peer0.org1.example.com:7051 --peerAddresses peer0.org2.example.com:8051_

Verificar el Chaincode comitteado.

_peer lifecycle chaincode querycommitted --channelID mychannel --name mycc_

Invoca la función InitLedger` del chaincode con los argumentos proporcionados.

_peer chaincode invoke -o orderer.example.com:7050 --channelID mychannel --name mycc --peerAddresses peer0.org1.example.com:7051 --peerAddresses peer0.org2.example.com:8051 -c '{"function":"InitLedger","Args":[]}'_

Consultar el Chaincode.

_peer chaincode query -C mychannel -n mycc -c '{"Args":["GetAllAssets"]}'_