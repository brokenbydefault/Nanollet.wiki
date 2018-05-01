> Translations is on going.

***

Se tornou comum a utilização de autenticação em duas etapas, é um recurso muito útil para prevenir acessos indevidos e não-autorizados. A autenticação em duas etapas não é tão segura quanto a carteiras multi-assinadas, mas a Nano não suporta este tipo de operação, inviabilizando seu uso.

Tudo descrito aqui não está limitado ao uso em smartphone, mas por conivência iremos considerar que o usuário utilizador do 2FA sempre está utilizando o smartphone como um fornecedor do Token, enquanto o computador é aquele que necessita do token.

O smartphone deverá enviar um token para o computador, encriptado usando uma chave temporária, conhecido como ephemeral-key, ambos os dispositivos envolvidos vão gerar uma chave X25519 a cada uso. Esta chave será utilizada para encriptar um token e a assinatura do token, usando XChaCha20Poly1305. O resultado desta operação será transmitido usando um intermediário, online, para provê uma melhor experiencia de uso. 

Uma vez que o computador possui a posse do token ele deverá utilizar o token no espaço de `additional data` descrito no SEEDFY.

### Objetivos:
- A posse do SEEDFY e da SENHA, usado no computador, não será suficiente para acessar os fundos.

   O uso do 2FA deve assegurar que alguém com posse do SEEDFY e da SENHA, utilizados no computador, consiga acessar os fundos do usuário.
- Um servidor, ou qualquer outro intermediário na comunicação, não deve ser capaz de extrair o token, a partir da mensagem recebida.

   Um servidor desonesto, ou um agente malicioso que consiga monitorar todo o tráfego de rede, não deve ser capaz de recuperar o token.
- Um servidor, ou qualquer outro intermediário na comunicação, não deve ser capaz de reutilizar a mensagem capturada.

   Um servidor desonesto, ou um agente malicioso que consiga monitorar todo o tráfego de rede, não deve ser capaz de reutilizar a mensagem obtida (o dado criptografado) novamente no momento futuro.
- O computador não pode armazenar o token.

   O token não deve ser armazenado de maneira persistente no computador, apenas o próprio smartphone poderá armazena-lo, mesmo assim ele não armazenará em texto-claro.


### Descrição geral:

O computador deve criar uma chave temporária, X25519, e mostrar um QR-Code com a chave pública. 

O smartphone deve criar uma chave temporária e deve criar uma chave persistente do dispositivo, além disso deverá criar um SEEDFY. O usuário deverá fazer o backup do SEEDFY. Ele será usado para a criação do Token. Usando uma senha escolhida pelo usuário o SEEFY será derivado e criará o token. Então lendo o QR-CODE será lido a chave temporária do computador, então poderá efetuar um acordo de chaves, usando X25519. Essa chave simétrica será usada no XChaChaPoly1305, que irá cifrar o token e a assinatura do token usando a chave do dispositivo.

O computador com a posse do token poderá usa-lo no `additionaldata` no SEEDFY, combinando-a junto a senha do usuário.

### Token:

O token é um código gerado usando o SEEDFY e a SENHA, este código deve ter no mínimo 256 bits e deve ter no mínimo 253 bits de entropia. O token é, especificamente, o COINSEED usando `size = 32` e `identifier = BASE`, estes parâmetros estão definidos na página do SEEDFY.
Uma vez que possui o COINSEED poderá criar uma chave privada usando `index = 0`, ou qualquer outro índice.  Esta chave privada será o token.

### Capsula:

A “capsula” é o local que contém o token, chave-publica e assinatura, possuindo 128 bytes.

- A chave pública do dispositivo, Ed25519.
- O token, um valor permanente, derivado do SEEDFY com a SENHA.
- A assinatura usando a chave do dispositivo, a assinatura contem o remetente, o destinatário, a chave pública e o token.

### Envelope:

O “envelope” é um conjunto de 208 bytes, que contém as seguintes informações:

- A chave pública temporária do remetente, X25519.
- A chave pública temporária do destinatário, X25519.
- A capsula criptografada e autenticada, XChaCha20Poly1305.

O XChaCha20Poly1305 utiliza como NONCE o resultado de `Blake2b(size = 24, message = ChaveRemetente || ChaveDestinatário)`.

***

#### Fase de preparo:

> O smartphone precisa de passos adicionais antes de estar pronto para o uso. 

1.	Deverá criar uma chave Ed25519 persistente, que será único por dispositivo, essa é chamada de “Chave do Dispositivo”.
2.	Deverá criar ou importar um SEEDFY, um código aleatório que irá derivar um valor para ser o token, num ponto futuro.
#### Fase de transmissão:

> Para transmitir o Token será necessário algum passo:

1.	O computador deve criar uma chave temporária, que será descartada após o uso.
2.	O computador deverá exibir um QR-CODE contendo a chave pública temporária.
3.	O smartphone deverá criar o token, com o SEEDFY e a SENHA entrada pelo usuário, descrito anteriormente.
4.	O smartphone irá criar uma chave temporária e criar uma chave acordada com a chave temporária do computador, usando X25519.
5.	O smartphone irá criar um envelope e envia-lo para o servidor.
6.	O computador irá receber o envelope.

#### Verificação e uso:

> Para utilizar o Token recebido teremos que fazer:
1.	O computador deverá verificar se chave do destinatário coincide com sua chave temporária, se não for igual parará aqui.
1.	O computador criar chave acordada, usando a chave do destinatário presente no envelope e sua própria chave temporária.
2.	O computador verificará se o Poly1305 é válido, se não desiste aqui.
3.	O computador abrirá o XChaCha20, assim decifrando a capsula.
4.	O computador verificar a chave do dispositivo, se ele não for um dos autorizados a emitir um token ele deve parar aqui.
5.	O computador irá verificar a assinatura se a assinatura dos dados condiz com a chave pública do dispositivo.
6.	O computador irá utilizar o Token como um dos `additionaldata` presente no SEEDFY.


