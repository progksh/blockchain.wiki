## 이더리움에서 제공하는 합의 알고리즘은 Ethash(PoW), Clique(PoA), Casper(PoS *update 예정)  

Puppeth는 Ethereum private network manager로  
Ethash와 Clique로 구성할 수 있으며 CLI를 통해 쉽고 빠르게 private network를 구성할 수 있게한다.  
Clique(Proof of Authority)로 로컬에서 Private Network를 구축한다.  
  

# 환경구성(macOS 기준)

* Go 설치  
[Go 다운로드 페이지](https://golang.org/dl/)   
  
* Geth 설치  
`$ git clone -b release/1.8 https://github.com/ethereum/go-ethereum`  
`$ cd go-ethereum`  
`$ make all`   

* Ethereum Network Stats 설치  
`$ git clone https://github.com/cubedro/eth-netstats`  
`$ cd eth-netstats`  
`$ npm install`  
`$ grunt`   
 
Eth-netstats는 이더리움 네트워크 상태를 추척하기 위한 인터페이스로  
인터페이스는 웹으로 실행되며, 이더리움 노드와 통신하기 위하여 웹소켓을 사용한다.  
따라서 노드에서 eth-netstats에 등록하기 위하여 서로 약속된 WS_SECRET 라는 환경변수를 사용한다.

# workspace  

`$ mkdir soblonetwork`  
`$ cd soblonetwork`  
`$ mkdir sealer1, sealer2, sealer3`  

PoW에서는 블록을 채굴하는 작업을 mining이라 표현하고 블록을 채굴 검증하는 노드를 miner라고 함.  
그러나 POA에서는 이 작업을 signing이라 표현하고 블록을 검증하는 노드를 signer(geth에서는 sealer)라고 표현한다.  

sealer1, sealer2, sealer3은 PoA의 검증 노드가 되고 이 3개의 노드들이 돌아가면서 정해진 주기에 블록을 생성하게 된다.  

# 계정 생성

`$ geth --datadir sealer1/ account new`  
`$ geth --datadir sealer2/ account new`  
`$ geth --datadir sealer3/ account new`  
`$ echo '1234' > password.txt`  

# Puppeth로 이더리움 네트워크 설정 및 생성  

`$ puppeth`  

// 생성할 네트워크의 이름을 정의  
`Please specify a network name to administer (no spaces or hyphens, please)`  
`> soblonetwork`  

`Sweet, you can set this via --network=soblonet next time!`  

`INFO [10-18|11:05:27.881] Administering Ethereum network           name=soblonet`  
`WARN [10-18|11:05:27.881] No previous configurations found         path=/Users/jin/.puppeth/soblonet`  

// 2. 새로운 genesis파일 정의  
`What would you like to do? (default = stats)`  
` 1. Show network stats`  
` 2. Configure new genesis`  
` 3. Track new remote server`  
` 4. Deploy network components`  
` > 2`  

// 2. Clique - PoA엔진 선택  
`Which consensus engine to use? (default = clique)`  
` 1. Ethash - proof-of-work`  
` 2. Clique - proof-of-authority`  
` > 2`  

// 블록의 생성시간 정의  
`How many seconds should blocks take? (default = 15)`  
`> 5`  

// 생성해둔 signer계정의 주소를 입력  
`Which accounts are allowed to seal? (mandatory at least one)`  
`> 0xc3a4a53e80619bdeafc6f6f57f2eed164977faaa`  
`> 0xa5c8b64cd80ea2045154c4a5aa6ec0c994082dd0`  
`> 0xe431c6ba3a3f48db223f1144bcd07eaa930bbb55`  
`> 0x`  

// 미리 이더를 지급받아놓을 계정의 주소를 입력  
`Which accounts should be pre-funded? (advisable at least one)`  
`> 0xa5c8b64cd80ea2045154c4a5aa6ec0c994082dd0`  
`> 0xc3a4a53e80619bdeafc6f6f57f2eed164977faaa`  
`> 0xe431c6ba3a3f48db223f1144bcd07eaa930bbb55`  
`> 0x`  

// 사용할 networkid를 입력 디폴트는 랜덤  
`Specify your chain/network ID if you want an explicit one (default = random)`  
`> 1515`  
`INFO [10-18|11:07:10.278] Configured new genesis block`  

// 2. 위에서 설정한 genesis파일 추출  
`What would you like to do? (default = stats)`  
` 1. Show network stats`  
` 2. Manage existing genesis`  
` 3. Track new remote server`  
` 4. Deploy network components`  
`> 2`  

` 1. Modify existing fork rules`  
` 2. Export genesis configuration`  
` 3. Remove genesis configuration`  
`> 2`  

// 저장될 genesis파일명 입력 디폴트는 정의한 네트워크이름의 json파일  
`Which file to save the genesis into? (default = soblonet.json)`  
`> genesis.json`  
`INFO [10-18|11:07:56.156] Exported existing genesis block `  

// contrl+c로 설정 종료  
`What would you like to do? (default = stats)`  
` 1. Show network stats`  
` 2. Manage existing genesis`  
` 3. Track new remote server`  
` 4. Deploy network components`  
`> ^C`  

위 과정이 끝나면 설정된 genesis.json 파일이 생성된다.  


# Bootnode 생성 및 실행  
bootnode는 노드들 끼리의 연결을 돕는 역활을 한다.  
고유한 enode식별 값을 생성하기 위해 boot.key 파일을 생성한다.


`$ bootnode -genkey boot.key`  
`$ more boot.key`   
`edef308838d69ba102ad3309570a4600b306d5d2992a07cab708f7e7e94eb3d7`  


생성된 boot.key파일로 bootnode를 실행한다.  
`$ bootnode -nodekey boot.key -verbosity 9`    
`INFO [10-18|12:04:17.520] UDP listener up                          self=enode://589792305dc56b5e363b07fa2d008b83ef4cc3019559bdf05a96c1ac10bf759d08fb625783d0589c48191279b894b5e89fca8e6b62ed29778e4c33c56ba4442a@[::]:30301`  

bootnode는 default로 30301 포트를 실행한다.  


# node 초기화 및 실행  

Puppeth에서 만든 genesis.json파일로 생성해둔 sealer 노드들을 초기화 하고 실행한다.  


`$ geth --datadir sealer1/ init genesis.json`  
`$ geth --datadir sealer1/ --ethstats sealer1:soblo@127.0.0.1:3000 --syncmode 'full' --port 30302 --rpc --rpcaddr 'localhost' --rpcport 8500 --rpcapi 'personal,db,eth,net,web3,txpool,miner' --bootnodes 'enode://d2212326bed0912f0424cf15d1319350fbf1b11d8e724c22ce814a79dd81b5c712d9137a47b1d154612fed066ac6e3e7e360a315acf6c952207c7bc4af9f0448@127.0.0.1:30301' --networkid 1515 --gasprice '1' -unlock '0x3b2560a002bf04e362f5f48d29c2be2e9ac655ca' --password password.txt --mine`  



`$ geth --datadir sealer2/ init genesis.json`  
`$ geth --datadir sealer2/ --ethstats sealer2:soblo@127.0.0.1:3000 --syncmode 'full' --port 30303 --rpc --rpcaddr 'localhost' --rpcport 8501 --rpcapi 'personal,db,eth,net,web3,txpool,miner' --bootnodes 'enode://d2212326bed0912f0424cf15d1319350fbf1b11d8e724c22ce814a79dd81b5c712d9137a47b1d154612fed066ac6e3e7e360a315acf6c952207c7bc4af9f0448@127.0.0.1:30301' --networkid 1515 --gasprice '1' -unlock '0x5014c76dedcd9d947c114f5c3d029cad965a4abf' --password password.txt --mine`  



`$ geth --datadir sealer3/ init genesis.json`  
`$ geth --datadir sealer3/ --ethstats sealer3:soblo@127.0.0.1:3000 --syncmode 'full' --port 30304 --rpc --rpcaddr 'localhost' --rpcport 8502 --rpcapi 'personal,db,eth,net,web3,txpool,miner' --bootnodes 'enode://d2212326bed0912f0424cf15d1319350fbf1b11d8e724c22ce814a79dd81b5c712d9137a47b1d154612fed066ac6e3e7e360a315acf6c952207c7bc4af9f0448@127.0.0.1:30301' --networkid 1515 --gasprice '1' -unlock '0xaf03f5b749f5ebe7b4e28bc3a3ab032cb041f3f3' --password password.txt --mine`


# eth-netstats 실행  

노드를 실행할 때 --ethstats 옵션으로 설정해주었던 soblo로 값을 주면 된다.  
`$ WS_SECRET=soblo npm start ` 

` eth-netstats@0.0.9 start /Users/jin/dev/eth-netstats`  
` node ./bin/www `

http://localhost:3000 
