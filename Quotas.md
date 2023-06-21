## Criando Quotas
No Windows Server, as quotas de disco são recursos que permitem controlar e limitar o espaço em disco utilizado por usuários, pastas compartilhadas ou grupos de usuários. As quotas podem ser configuradas para ajudar a gerenciar o uso de armazenamento e garantir que os recursos de armazenamento sejam distribuídos de forma equilibrada entre os usuários.

Agora criaremos um cota para a pasta que compartilhamos limitando o tamanho em 5GB e para fazermos isso vamos em Dashbord na aba Toos e File server Resouce Manager<br>
![cota](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas1.png)<br>
Agora expandindo a barra lateral e vamos em Quotas e na barra de Ação vamos em Create Quota
![cotas](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas2.png)<br>
Aqui a opção Quota path: escolhemos a pasta que compartilhamos anteriormente após isso marcamos a opção Difine Custom Quota properties
![cotas](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas3.png)<br>
Na opção Space limit colocamos 5GB e marcamos a opção Hard quota e confirmamos<br>
![cotas](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas4.png)<br>
Após terminar aparece a Quota que criamos e em baixo a descrição<br>
![cotas](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas5.png)
## File Screening Management
 é um recurso disponível no Windows Server que permite monitorar e controlar o tipo de arquivos que podem ser armazenados em determinadas pastas ou compartilhamentos. Com o "File Screening Management", é possível definir políticas de rastreamento de arquivos para evitar o armazenamento de determinados tipos de arquivos indesejados, como arquivos executáveis, arquivos de mídia ou qualquer outro tipo de arquivo especificado. 
Agora vamos criar um regra para bloqueio de arquivos executáveis mas ao invés de criar uma do zero vamos usar uma pré-configurada. Aqui vamos em File Screen Templates e escolhemos a opção Block Executable Files<br>
![cota](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas6.png)<br>
Agora aqui ao clicar em edit podemos ver as extensões que já veio configurada, e caso queira podemos adicionar mais. Mas como é só um servidor de teste não há necessidade <br>
![Cotas](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas7.png)<br>
Após confirma tudo agora vamos criar uma nova regra usando as configurações que editamos indo na barra de Actions em Create File Screen
Nessa tela que apareceu nos só escolhemos a pasta em File screen path e na barra de rolagem escolhemos Block Executable Files e clicar em Create
![Cotas](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas8.png)<br>
E ficou assim a regra que criamos em baixo mostra a descrição da mesma<br>
![cota](https://github.com/Luciogp/Servidor-Windows/blob/main/cotas9.png)
