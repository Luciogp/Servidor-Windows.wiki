# Configurações iniciais 
## Inserindo nome do servidor
Para iniciarmos as configurações primeiro vamos mudar o nome do servidor na rede, para uma fácil identificação do mesmo. No Server manager é onde encontramos todas as configurações no nosso servidor, na aba a esquerda vamos em "Local server" depois na opção "Computer name" e clicamos no nome do computador! 
![Nome do servidor](https://github.com/Luciogp/Servidor-Windows/blob/main/nome%20do%20servidor.png)
 Um nome bem escolhido pode ajudar na organização e categorização dos servidores de acordo com sua função, localização, departamento ou qualquer outro critério relevante. Isso simplifica a administração da rede e permite uma gestão mais eficiente dos recursos. Aqui eu escolhi seguir um padrão SVR: indica que é um servidor, IFMA o local, e LUCIO seria o departamento da empresa!<br>
![Nome servidor](https://github.com/Luciogp/Servidor-Windows/blob/main/nome%20do%20servidor2.png)<br>
Após isso o servidor precisa ser reiniciado para atualizar a informação do nome!
## Atualizar data e hora 
Manter a hora correta em um servidor é essencial para sincronizar operações em uma rede. Quando os dispositivos em uma rede estão sincronizados, é mais fácil rastrear eventos, solucionar problemas e coordenar atividades entre sistemas. atualizar a hora do servidor é fundamental para a sincronização de operações, a precisão dos registros, a segurança, a integridade dos dados e a coerência na colaboração. Garantir que o servidor esteja com a hora correta é essencial para o bom funcionamento e a confiabilidade de uma rede. <br>
![Data e hora](https://github.com/Luciogp/Servidor-Windows/blob/main/data%20e%20hora.png)<br>
Ao clicar vai abrir essa janela como demostrado na foto escolhemos a aba  “internet time”  e em seguida “Change setings”.<br>
![data e hora](https://github.com/Luciogp/Servidor-Windows/blob/main/data%20e%20hora2.png)<br>
Agora verificamos se a opção de sincronização automática está ativa! Caso não esteja é recomendado deixa a mesma ativa 
![data e hora](https://github.com/Luciogp/Servidor-Windows/blob/main/data%20e%20hora3.png)
Agora verificamos se a opção de sincronização automática está ativa! Caso não esteja é recomendado deixa a mesma ativa após isso clicamos em “ok”
## Configuração de IP
Agora vamos fazer a configuração de IP em “Server Manager/Local Server vamos em Ethernet<br>
![IP](https://github.com/Luciogp/Servidor-Windows/blob/main/configurando%20o%20ip.png)<br>
Agora com um click duplo na placa de rede vai abrir uma janela de informações clicando em Properties <br>
![IP](https://github.com/Luciogp/Servidor-Windows/blob/main/configurando%20o%20ip2.png)<br>
Agora irá abrir a janela de Ethernet Properties damos um click duplo em internet Protocol Version 4(TCP/IPv4) para abrirmos as configurações de IP do Windows! Note que as configurações de IP variam de cada rede! No caso da minha usarei essas configurações demostradas na foto. O objetivo aqui é deixar o servidor com IP fixo para atender aos pré-requisitos de serviços que iremos implementar posteriormente!
![IP](https://github.com/Luciogp/Servidor-Windows/blob/main/configurando%20o%20ip3.png)
Agora é só da ok para fechar as janelas!
