Se tornou comum a utilização de autenticação em duas etapas, é um recurso muito útil para prevenir acessos indevidos e não-autorizados. A autenticação em duas etapas não é tão segura quanto a carteiras multi-assinadas, mas a Nano não suporta este tipo de operação, inviabilizando seu uso.

Tudo descrito aqui não está limitado ao uso em smartphone, mas por conivência iremos considerar que o usuário utilizador do 2FA sempre está utilizando o smartphone como um fornecedor do Token, enquanto o computador é aquele que necessita do token.

O smartphone deverá enviar um token para o computador, encriptado usando uma chave temporária, conhecido como ephemeral-key, ambos os dispositivos envolvidos vão gerar uma chave X25519 a cada uso. Esta chave será utilizada para encriptar um token e a assinatura do token, usando XChaCha20Poly1305. O resultado desta operação será transmitido usando um intermediário, online, para provê uma melhor experiencia de uso. 

Uma vez que o computador possui a posse do token ele deverá utilizar o token no espaço de `additional data` descrito no SEEDFY.

Objetivos:
- A posse do SEEDFY e da SENHA, usado no computador, não será suficiente para acessar os fundos.
O uso do 2FA deve assegurar que alguém com posse do SEEDFY e da SENHA, utilizados no computador, consiga acessar os fundos do usuário.
- Um servidor, ou qualquer outro intermediário na comunicação, não deve ser capaz de extrair o token, a partir da mensagem recebida.
Um servidor desonesto, ou um agente malicioso que consiga monitorar todo o tráfego de rede, não deve ser capaz de recuperar o token.
- Um servidor, ou qualquer outro intermediário na comunicação, não deve ser capaz de reutilizar a mensagem capturada.
Um servidor desonesto, ou um agente malicioso que consiga monitorar todo o tráfego de rede, não deve ser capaz de reutilizar a mensagem obtida (o dado criptografado) novamente no momento futuro.
- O computador não pode armazenar o token.
O token não deve ser armazenado de maneira persistente no computador, apenas o próprio smartphone poderá armazena-lo, mesmo assim ele não armazenará em texto-claro.


Descrição geral:
O computador deve criar uma chave temporária, X25519, e mostrar um QR-Code com a chave pública. 
O smartphone deve criar uma chave temporária e deve criar uma chave persistente do dispositivo, além disso deverá criar um SEEDFY. O usuário deverá ler o QR-CODE, então criará uma chave secreta, porém simétrica, combinados ambas as chaves temporárias. Essa chave simétrica será usada no XChaChaPoly1305. O token será construído baseado no SeedFY e na senha. A chave do dispositivo será utilizada para assinar o destinatário e o token, essa assinatura, junto com o token, estará encriptada. 

Capsula:
A “capsula” é o local que contém o token, chave-publica e assinatura, possuindo 128 bytes.
- A chave pública do dispositivo, Ed25519.
- O token, um valor permanente, derivado do SEEDFY com a SENHA.
- A assinatura usando a chave do dispositivo, a assinatura contem o remetente, o destinatário, a chave pública e o token.

Envelope:
O “envelope” é um conjunto de 208 bytes, que contém as seguintes informações:
- A chave pública temporária do remetente, X25519.
- A chave pública temporária do destinatário, X25519.
- A capsula criptografada e autenticada, XChaCha20Poly1305.

// TODO
// Na lista de afazeres