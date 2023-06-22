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
Agora iremos configurar os usuários para fazer isso precisamos ir em  Gerenciador do Servidor, Ferramentas e Usuário e Computadores do Active Diretory<br>
![AD8](https://github.com/Luciogp/Servidor-Windows/assets/38143874/74996415-371b-4b1e-8b7d-c5f7e8fa3977)
Aqui vemos todos os usuários cadastrado no sistema! Podemos adicionar cada usuário e criar regas para cada um deles! Mas como isso pode demandar muito trabalho ou ser inviável! Vamos criar Grupo de usuários com as mesma características e criar regras para cada grupo assim poupando tempo!
![AD10](https://github.com/Luciogp/Servidor-Windows/assets/38143874/e9e63c8b-2852-43be-8d5d-31e4e45fd709)
E para fazer isso vamos clicar com o botão direito no servidor de domínio escolher novo e Unidade Organizacional.
![AD9](https://github.com/Luciogp/Servidor-Windows/assets/38143874/42c09e27-03dd-40aa-82e1-1ddd45be0a65)
Agora Criarei 3 grupos TI, Professores e Aluno
![AD11](https://github.com/Luciogp/Servidor-Windows/assets/38143874/fcdfaffb-e354-479e-a0cd-ea4b8b1a4f5a)
Agora devemos criar os usuários dentro do grupo que criamos click com o botão direito do mouse e escolha Novo Usuário 
![AD12](https://github.com/Luciogp/Servidor-Windows/assets/38143874/4471861f-532a-43f6-a5d1-7da5410a2811)
Agora somos apresentado a tela de criação de usuários e preenchemos conforme necessidade 
![AD13](https://github.com/Luciogp/Servidor-Windows/assets/38143874/56276e5c-8a70-425b-81d2-9250eef73c58)
Aqui temos as opções de senha tipo o usuário terar que mudar a senha ao logar pela primeira vez ou o usuário não pode mudar a senha e também ela nunca expirar
![AD14](https://github.com/Luciogp/Servidor-Windows/assets/38143874/f5ff7197-91d1-45c0-8de4-f2c75c3d39ea)
Tela de confirmação!
![AD15](https://github.com/Luciogp/Servidor-Windows/assets/38143874/4797d43d-255d-48d9-9cfc-e44c559c3a05)
Agora podemos criar usuários conforme necessidade! Depois vamos configurar o administrador do domínio para fazer isso click com o botão direito do mouse em propriedades
![AD16](https://github.com/Luciogp/Servidor-Windows/assets/38143874/67dffc06-3532-40f3-8eb0-4d4f361c08b2)
para isso vamos na aba membro de depois adicionar
![AD17](https://github.com/Luciogp/Servidor-Windows/assets/38143874/5235e9a1-4707-4f5d-9d1b-cb9f53b0b98b)
Depois Vamos em avançado
![AD18](https://github.com/Luciogp/Servidor-Windows/assets/38143874/4e452fa7-6129-4ce1-ba2d-db81e9af83e5)
após localizar agora! Escolhemos a opção Domain Admins e depois aperte ok
![AD120](https://github.com/Luciogp/Servidor-Windows/assets/38143874/4fc50a2d-4122-471a-b1b5-7dae19c93686)
Agora no Grupo primário aperte definir grupo primário e remova o mebro de Domain Users e de ok
Agora vamos configurar as regas de grupos de usuário, para fazer isso vamos no Gerenciamento do Servidor depois Ferramentas e Gerenciamento de Politica de Grupo
![AD122](https://github.com/Luciogp/Servidor-Windows/assets/38143874/1dae0e93-b0f9-4c01-9f3d-569ce2f22158)
No canto esquerdo expandindo a floresta em domínio>IFMAlucio.local> encontramos os grupo que criamos e serão neles que vamos fazer as configurações. Porem vale ressalta que em Defaut Domain Policy é a politica padrão para usuário que não tem politica especificas vale a pena da uma olhada nessas configurações pois há mais de 1000 opções de modificações<br>
Agora criaremos uma politica para alunos como demonstração com um botão direito em alunos escolha a opção Criar um GPO neste domínio e fornecer um link para ele aqui
![AD124](https://github.com/Luciogp/Servidor-Windows/assets/38143874/d295f316-4fb8-4b42-8497-084567a4d768)
escolhemos um nome
![AD125](https://github.com/Luciogp/Servidor-Windows/assets/38143874/e7a71453-3e72-4395-8954-639b3c93a9e5)
Na janela "Editor de Gerenciamento de Politica de Grupo", navegue até "Configuração do Computador" -> "Configurações do Usuário" -> "Políticas" -> "Modelos Administrativos:" -> "Painel de Controle". e escolha "Proibir acesso ao Painel de Controle...
![AD127](https://github.com/Luciogp/Servidor-Windows/assets/38143874/b1ef6c8f-ec7f-42c4-89c2-b2eee9af973e)
Na janela "Editor de Gerenciamento de Política de Grupo", navegue até "Configuração do Computador" ->  "Configurações do Usuário" -> "Políticas" -> "Modelos Administrativos:" -> "Sistema" -> "Acesso de armazenamento removível podemos habilitar como esta na imagem! O objetivo é bloquear uso de PENDRIVE! e CD
![AD129](https://github.com/Luciogp/Servidor-Windows/assets/38143874/3c13c5ac-f6bc-471f-be0a-09b066b811e8)
