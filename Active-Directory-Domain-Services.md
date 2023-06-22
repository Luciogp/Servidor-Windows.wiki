# Active Directory Domain Services
O Active Directory Domain Services (AD DS) é um recurso do sistema operacional Windows Server que fornece uma forma centralizada e padronizada de gerenciar e organizar recursos de rede. É um serviço de diretório que armazena informações sobre recursos de rede, como contas de usuário, computadores, grupos e outros objetos. O AD DS utiliza uma estrutura hierárquica chamada de domínio para gerenciar e controlar o acesso aos recursos em uma rede.

Instalando 

[Instalação AD.webm](https://github.com/Luciogp/Servidor-Windows/assets/38143874/57f96f4f-6ba4-4980-8e1c-6be17d9462a4)

Após concluir a instalação vamos configurar! Após concluir a configuração podemos usar a opção no próprio assistente de instalação fornece em azul “Promover esse servidor a um controlador de domínio” ao clicar abrira outro assistente de configuração de implantação. Como nosso servidor vai ser local vamos selecionar Adicionar uma nova floresta, e colocar o nome de domínio raiz 
![AD](https://github.com/Luciogp/Servidor-Windows/assets/38143874/361e46a9-e162-424d-a040-7c9020fad2f5)

Aqui iremos selecionar um nível funcional da floresta Windows server 2012 para aumentar a compatibilidade com sistemas Windows em versões anteriores, Deixamos o nível funcional do domínio como Windows Server 2016 em em baixo criamos  a senha do Administrador do domínio 
![AD1](https://github.com/Luciogp/Servidor-Windows/assets/38143874/9acbd0a5-340e-4bc7-addc-2affaf13292c)
Aqui nos deparamos com uma mensagem de alerta! Pois o nosso servidor de DNS não possui o DNS autoritativo! Só ignoramos e avançamos 
![AD2](https://github.com/Luciogp/Servidor-Windows/assets/38143874/13dce3dc-31cb-4462-a1bc-1db52ffe7346)
Agora escolhemos o nome que aparecerá na rede!
![AD3](https://github.com/Luciogp/Servidor-Windows/assets/38143874/da3255c0-14e9-4f34-8027-336eeab346bc)
Agora escolhemos o local do banco de dados e logs não alterarei deixarei padrão 
![AD4](https://github.com/Luciogp/Servidor-Windows/assets/38143874/544feb8e-857f-42d9-9935-b5215e48d959)
tela de conferencia do que será instalado
![AD5](https://github.com/Luciogp/Servidor-Windows/assets/38143874/8a424cf7-4c44-418b-93d8-3632afca54c1)
aqui aparece umas advertências com relação a pré-requisitos mas está tudo ok só instalar! 
![AD6](https://github.com/Luciogp/Servidor-Windows/assets/38143874/ed1c61ef-c3bb-42f1-95f5-6a3dc31745f4)

Note qua ao terminar de instalar o sistema será reiniciado automaticamente e mudara o nome de usuário para o administrador do domínio  
![AD7](https://github.com/Luciogp/Servidor-Windows/assets/38143874/d9c214ea-7b4e-488a-ba37-616f17427f5a)
