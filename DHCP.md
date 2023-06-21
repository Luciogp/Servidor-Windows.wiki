O DHCP (Dynamic Host Configuration Protocol) é um protocolo de rede usado para fornecer configurações de rede automaticamente a dispositivos em uma rede IP. Ele permite que os dispositivos obtenham automaticamente informações de configuração, como endereços IP, máscaras de sub-rede, gateways padrão, sem a necessidade de configuração manual.

## Instalando servidor DHCP
Em Server Manager Vamos em Manage depois Add Roles and Features<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP.png)<br>
Aqui só avançamos <br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP1.png)
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP2.png)
Aqui marcamos a opção DHCP e nos é apresentada uma janela das features clicamos em Add Features<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP3.png)<br>
Aqui só avançamos.
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP4.png)<br>
Aqui uma tela de aviso de pré-requisitos 
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP5.png)<br>
Janela de confirmação dos serviços a serem instalados.
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP6.png)<br>
Instalação completa<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCP7.png)<br>
## Configurando o DHCP
Em Server Manager vamos em Tools e DHCP<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf1.png)<br>
Agora na barra lateral esquerda expandimos o nome do nosso servidor e clicamos com o botão direito do mouse em IPv4 e new scope
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf2.png)<br>
Isso vai abrir o assistente de configuração. agora só clicar em Next<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf3.png)<br>
Escolhemos o nome da configuração<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf4.png)<br>
Escolhendo a faixa de IP<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf5.png)<br>
aqui podemos definir a faixa de exclusão de IP como não vou usar vou só avançar 
Aqui vamos configurar o tempo que uma máquina permanece com o mesmo IP que é um aspecto importante do DHCP que determina por quanto tempo um dispositivo pode usar um endereço IP atribuído pelo servidor DHCP antes de renovar a solicitação.

Esse tempo é importante pois há ambientes com alta rotatividade de dispositivos como shoppings que caso esse tempo seja muito alto, logo logo os IPs disponíveis acabariam fazendo com que novos dispositivos não consigam se conectar na rede.
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf7.png)<br>
Nessa janela nos pergunta se queremos configurar o gateway padrão só avançar <br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf8.png)<br>
Aqui escolhemos o gateway padrão, eu vou usar o IP do servidor
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf9.png)<br>
Aqui é onde definimos os servidores DNS que as máquinas iram receber aqui já pegou o DNS da maquina e o 1.1.1.1 só  avançar
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf10.png)<br>
Não usarei o servidor WINS então só da Next
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf11.png)<br>
Tela de confirmação se quero ativar o Scope que criamos deixamos sim marcado e vamos em next
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf12.png)<br>
instalação concluida!
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf13.png)<br>
Testando servidor<br>
![DHCP](https://github.com/Luciogp/Servidor-Windows/blob/main/DHCPconf14.png)<br>



