# IIS e FTP
## IIS
O IIS fornece um ambiente robusto para hospedar e gerenciar aplicativos e sites baseados em tecnologias web, como HTML, ASP.NET, PHP e outros. Em resumo, o IIS é um serviço do Windows Server que permite hospedar e gerenciar aplicativos e sites web, fornecendo recursos avançados de segurança, escalabilidade e monitoramento.

## FTP
FTP (File Transfer Protocol) é um protocolo de rede utilizado para transferir arquivos entre um cliente e um servidor. Ele permite que os usuários copiem, movam ou acessem arquivos em servidores remotos por meio de uma conexão FTP.<br>
Para instalar os serviços vamos em Server Manager na aba a direita vamos em “Manage” e depois em “Add Roles and Features”<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS.png)<br>
Aqui somos apresentado a uma janela de pré-requisitos! Como já foi feito anteriormente vamos marcar a caixa de dialogo “Skip this page by default” e clicar em “Next”<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS2.png)<br>
Como a instalação vai ser na maquina local vamos só apertar em “Next”<br>![ISS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS3.png)
Agora escolhermos o servidor pra configurar! Como na minha rede só tem 1 só apareceu ele.<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS4.png)
Essa tela é onde escolhermos os serviços a serem instalados, escolhermos a opção “Web Server(IIS)<br>
![ISS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS5.png)<br>
Agora escolhermos a opção “Add Features”<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS6.png)<br>
Note que agora marcou a opção Web Server(ISS) aperte Next
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS7.png)<br>
Aqui pergunta se você quer adicionar alguma features no nosso caso não será nessesário, aperte em Next<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS8.png)<br>
Nessa tela é apresentado um resumo com os recursos que estamos adicionando, aperte em Next.<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS9.png)<br>
Aqui é onde vamos escolher quais recursos vamos instalar junto com nossa função, marquei as funções que iremos utilizar, é só seleciona-las e aperte Next<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS10.png)
Note que aqui marcaremos também o FTP para instalar junto!<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS11.png)
Nessa tela apresenta um resumo dos serviços a serem instalados no Windows!  Note que também tem a opção de exportar a configuração, essa exportação é muito útil pois ela gera um relatório de tudo que foi instalado, isso é muito importante para auditoria do sistema.<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS12.png)<br>
Salvando relatório. 
![ISS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS13.png)
e depois só aperta Install e aguardar a instalação!
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS14.png)
ao finalizar click em Close
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS15.png)
note que o serviço já apareceu no Server Manager<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS16.png)
testando o serviço abrindo o endereço IP do servidor em outra máquina.<br>
![ISS](https://github.com/Luciogp/Servidor-Windows/blob/main/ISS18.png)
## Criando  um certificado SSL auto assinado.
Primeiro vamos no menu IIS e escolhemos Server Sertificates.
![Certificado](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf10.png)
Após na barra lateral “Actions” escolhermos a opção “Create Self-Signed Certificate.
Colocamos o nome e escolhemos a opção Web Hosting<br>
![Certificado](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf11.png)<br>
![Certificado](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf12.png)<br>
Primeiro vamos em nosso site na barra lateral e selecionamos ele, depois vamos na barra lateral “Actions” no sub-menu Edit Site escolhermos a opção "bindings. <br>
![Certificado](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf9.png)
Aqui podemos notar que o site já não abre mais por problemas de certificados, pois o mesmo foi criado localmente a cunho educativo! E não foi assinado digitalmente!
![Certificado](https://github.com/Luciogp/Servidor-Windows/blob/main/Captura%20de%20tela%202023-06-20%20162159.png)



