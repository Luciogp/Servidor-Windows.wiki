# Configuração IIS
para acessar as configurações do IIS abrimos o Server manager na aba Tools escolhemos o Internet Information Services (IIS) Manager.
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf.png)<br>
Agora vamos na parra lateral e abrimos nosso servidor<br>
![IISconf](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf2.png)<br>
Aqui vemos as configurações<br>
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf3.png)
Na barra lateral ao expandir o servidor aparece site ao clicar no mesmo aparece a opção na direita de Add Website
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf4.png)<br>
Agora colocamos o nome do site e o local dos arquivos. O site padrão fica no local C:\inetpub\wwwroot aqui criaremos uma nova pasta com o nome do site
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf5.png)
Agora vamos criar o arquivo index.html indo na barra lateral Actions e clicando em Explore para abrir a pasta do site que estamos criando.
![IIS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf6.png)
Agora voltamos uma pasta e vamos para a pasta e copiamos a pagina padrão issstart e colamos na pasta que criamos, após renomeamos a mesma para index.
![ISS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf8.png)<br>
Agora editando o arquivo com bloco de notas para aparecer uma mensagem personalizada.<br>
![ISS](https://github.com/Luciogp/Servidor-Windows/blob/main/IIS%20conf7.png)
Vou abrir  a porta 8080 no firewall do Windows do  site que acabei de criar.<br>
![Abrindo portas](https://github.com/Luciogp/Servidor-Windows/blob/main/abrindo%20portas%20(2).gif)
Agora podemos verificar que nosso site abriu corretamente! Contem alguns erros de fontes, mas o intuito é demonstrar o funcionamento do serviço!
![Abrindo pagina](https://github.com/Luciogp/Servidor-Windows/blob/main/Capturar.PNG)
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

