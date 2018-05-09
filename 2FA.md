> Translations is on going.

***

Se tornou comum a utilização de autenticação em duas etapas, é um recurso muito útil para prevenir acessos indevidos e não-autorizados. A autenticação em duas etapas não é tão segura quanto a carteiras multi-assinadas, mas a Nano não suporta este tipo de operação, inviabilizando seu uso.

Tudo descrito aqui não está limitado ao uso em smartphone, mas por conivência iremos considerar que o usuário utilizador do 2FA sempre está utilizando o smartphone como um fornecedor do TOKEN, enquanto o computador é aquele que necessita do  TOKEN.

O smartphone deverá enviar um TOKEN para o computador, encriptado usando uma chave temporária, conhecido como ephemeral-key, ambos os dispositivos envolvidos vão gerar uma chave X25519 a cada uso. Esta chave será utilizada para encriptar um  TOKEN e a assinatura do TOKEN, usando XChaCha20Poly1305. O resultado desta operação será transmitido usando um intermediário, online, para provê uma melhor experiencia de uso. 

Uma vez que o computador possui a posse do TOKEN ele deverá utilizar o TOKEN no espaço de `additional data` descrito no SEEDFY.

### Objetivos:
- A posse do SEEDFY e da SENHA, usado no computador, não será suficiente para acessar os fundos.

   O uso do 2FA deve assegurar que alguém com posse do SEEDFY e da SENHA, utilizados no computador, não consiga acessar os fundos do usuário.

- A posse do smartphone não deve permitir o acesso ao TOKEN.

   O smartphone não pode armazenar o TOKEN em texto claro e nenhuma forma facilmente recuperável, o TOKEN deve ser criado de maneira maneira razoavelmente segura contra atacantes presenciais.

- Um servidor, ou qualquer outro intermediário na comunicação, não deve ser capaz de extrair o TOKEN, a partir da mensagem recebida.

   Um servidor desonesto, ou um agente malicioso que consiga monitorar todo o tráfego de rede, não deve ser capaz de recuperar o TOKEN.
- Um servidor, ou qualquer outro intermediário na comunicação, não deve ser capaz de reutilizar a mensagem capturada.

   Um servidor desonesto, ou um agente malicioso que consiga monitorar todo o tráfego de rede, não deve ser capaz de reutilizar a mensagem obtida (o dado criptografado) novamente no momento futuro.
- O computador não pode armazenar o TOKEN.

   O TOKEN não deve ser armazenado de maneira persistente no computador, apenas o próprio smartphone poderá armazena-lo, mesmo assim ele não armazenará em texto-claro.

#### Limitações, contras e falhas:

O Nanollet 2FA possui uma segurança minima equivalente ao TOTP/HOTP. É importante lembrar que, diferente do TOTP/HOTP, a Nanollet 2FA não possui chaves simétricas para validação de acesso, logo o computador desconhece o TOKEN e não armazena ele persistentemente. 

O TOTP/HOTP é completamente inseguro se um dos dispositivos forem comprometidos, supondo que um cliente use TOTP num website, se um deles for comprometido o atacante potencialmente terá acesso as chaves TOTP/HOTP. O Nanollet 2FA possui camadas de segurança para mitigar alguns desses ataques. Caso o smartphone seja acessado indevidamente o atacante terá que adivinhar a senha utilizada, o que poderá levar algum tempo, além disso o atacante não terá como saber se o TOKEN gerado é correto ou não, exceto se já tiver posse das informações do computador da vitima (o SEEDFY e SENHA usados no Nanollet).  Caso o computador esteja completamente comprometido o atacante poderá ter acesso ao TOKEN (bem como ao SEEDFY e SENHA), em comparação seria o mesmo de usar um TOTP/HOTP num website que foi invadido. 



### Descrição geral:

O computador deve criar uma chave temporária, X25519, e mostrar um QR-Code com a chave pública. 

O smartphone deve criar uma chave temporária e deve criar uma chave persistente do dispositivo, além disso deverá criar um SEEDFY. O usuário deverá fazer o backup do SEEDFY. Ele será usado para a criação do TOKEN. Usando uma senha escolhida pelo usuário o SEEFY será derivado e criará o TOKEN. Então lendo o QR-CODE será lido a chave temporária do computador, então poderá efetuar um acordo de chaves, usando X25519. Essa chave será então inserida no Blake2b, de 256 bits, o resultado da computação da hash será usada como chave no XChaChaPoly1305, que irá cifrar o TOKEN e a assinatura do TOKEN e a chave do destinatário, usando a chave do dispositivo.

O computador com a posse do TOKEN poderá usa-lo no `additionaldata` no SEEDFY, combinando-a junto a senha do usuário.

### Token:

O TOKEN é um código gerado usando o SEEDFY e a SENHA, este código deve ter no mínimo 256 bits, devendo ter no mínimo 250 bits de segurança. O TOKEN é, especificamente, o COINSEED usando `size = 32` e `identifier = BASE`, estes parâmetros estão definidos na página do SEEDFY.
Uma vez que possui o COINSEED poderá criar uma chave privada usando `index = 0`, ou qualquer outro índice.  Esta chave privada será o TOKEN.

### Capsula:

A “capsula” é o local que contém o TOKEN, chave-publica e assinatura, possuindo 128 bytes.

- A chave pública do dispositivo, Ed25519.
- O TOKEN, um valor permanente, derivado do SEEDFY com a SENHA.
- A assinatura usando a chave do dispositivo, a assinatura contem o remetente, o destinatário, a chave pública e o TOKEN.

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
2.	Deverá criar ou importar um SEEDFY, um código aleatório que irá derivar um valor para ser o TOKEN, num ponto futuro.
#### Fase de transmissão:

> Para transmitir o TOKEN será necessário algum passo:

1.	O computador deve criar uma chave temporária, que será descartada após o uso.
2.	O computador deverá exibir um QR-CODE contendo a chave pública temporária.
3.	O smartphone deverá criar o TOKEN, com o SEEDFY e a SENHA entrada pelo usuário, descrito anteriormente.
4.	O smartphone irá criar uma chave temporária e criar uma chave acordada com a chave temporária do computador, usando X25519 e utilizará a chave a resultado do Blake2 desta chave.
5.	O smartphone irá criar um envelope e envia-lo para o servidor.
6.	O computador irá receber o envelope.

#### Verificação e uso:

> Para utilizar o TOKEN recebido teremos que fazer:
1.	O computador deverá verificar se chave do destinatário coincide com sua chave temporária, se não for igual parará aqui.
1.	O computador criar chave acordada, usando a chave do destinatário presente no envelope e sua própria chave temporária, usando X25519 e então utilizar este valor como entrada no Blake2, o resultado do Blake2 é chave.
2.	O computador verificará se o Poly1305 é válido, se não desiste aqui.
3.	O computador abrirá o XChaCha20, assim decifrando a capsula.
4.	O computador verificar a chave do dispositivo, se ele não for um dos autorizados a emitir um TOKEN ele deve parar aqui.
5.	O computador irá verificar a assinatura se a assinatura dos dados condiz com a chave pública do dispositivo, se houver algum erro deverá encerrar por aqui.
6.	O computador irá utilizar o TOKEN como um dos `additionaldata` presente no SEEDFY.
7.	O computador irá adicionar a chave pública do dispositivo na lista local de dispositivos confiáveis.

Por padrão é recomendado que apenas um único dispositivo seja confiável, aquele que primeiro enviar a mensagem, sendo assim um TOFU, um confiança no primeiro uso.


