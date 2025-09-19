# Relatório de Laboratório: Qualidade de Serviço (QoS) - A Otimização da Jornada dos Pacotes

**Disciplina:** Redes de Computadores II
**Professora:** Angelita Rettore de Araujo

**Nome do Aluno:** [Paulo Vitor Oliveira Da Silva]

**Turma:** [6 fase]

---

## 1. Introdução

Este laboratório aborda a **Qualidade de Serviço (QoS)**, um conjunto de mecanismos importantes para gerenciar o tráfego de rede e assegurar que aplicações críticas recebam tratamento preferencial. Diferente dos laboratórios anteriores que focaram na confiabilidade (garantir que os pacotes cheguem), o objetivo aqui é garantir que os pacotes cheguem *com qualidade* – ou seja, com a latência, jitter, throughput e perda de pacotes adequados.

A importância da QoS é contextualizada pela **narrativa da telecirurgia**, onde cada pacote de comando tátil, voz ou dado vital do paciente é crucial. Atrasos, variações irregulares na chegada ou perda de pacotes podem ter consequências catastróficas.

## 2. Objetivos

Os principais objetivos deste laboratório são:
1.  **Compreender e medir** os conceitos fundamentais de Latência, Jitter, Throughput, Perda de Pacotes e Classificação de Tráfego no contexto de QoS.
2.  **Configurar e executar simulações** no **Network Simulator 2 (NS2)** para observar o comportamento da rede sob diferentes condições de QoS.
3.  **Utilizar o Wireshark** para capturar e analisar o tráfego de rede, medindo parâmetros de QoS em tempo real.
4.  **Analisar o impacto** da variação dos parâmetros de QoS no desempenho de diferentes tipos de aplicações.
5.  **Comparar a tolerância a perdas e a sensibilidade à latência e jitter** de diversas aplicações.
6.  **Propor soluções** baseadas em QoS para otimizar o desempenho de aplicações críticas em cenários de rede desafiadores.

## 3. Ferramentas Utilizadas

*   **Network Simulator 2 (NS2)**: Ambiente de simulação de rede para modelar cenários.
*   **Wireshark**: Analisador de protocolo de rede para captura e inspeção de pacotes em tempo real.
*   **Acesso à Internet**: Para testes com ferramentas online (como Google Meet).

---

## 4. Parte I: Relembrando a Jornada – Preparando o Ambiente

**Contexto Teórico:** A narrativa da cirurgia remota é a base para entender a importância dos "pacotes heróis" (Pablo, Melody, Flash e Data) e como a QoS é vital para a missão deles de salvar uma vida.

### **4.1. Verificação e Configuração Inicial do NS2**

*   Confirmei a instalação do NS2 e criei o arquivo `qos_base.tcl`.

**Entrega:** Captura de tela do `qos_base.tcl` no editor de texto.
![texto](LABS/qos_base.png)

### **4.2. Configuração Inicial do Wireshark**

*   Abri o Wireshark e selecionei a interface de rede correta para captura.

**Entrega:** Captura de tela do Wireshark com a interface de captura selecionada.

 ![wireshark](SHARK/%7BEF8FB23A-9F8C-4662-8AE3-F98D28A3B58B%7D.png)

---

## 5. Parte II: Latência (Delay) – O Tempo é Essencial

**Contexto Teórico:** A latência é o tempo que um pacote leva para ir da origem ao destino, como o tempo para o comando tátil do Dr. Martinez (Flash) chegar ao bisturi em Manaus.

### **5.1. Simulação de Latência no NS2**

*   Criei e executei o script `lab_latencia.tcl`, experimentando diferentes valores para `link_delay` (ex: 10ms, 100ms, 500ms).

**Entrega:** O código `lab_latencia.tcl` utilizado.
```
#[# # lab_latencia.tcl
# Simulação de Latência (Delay)

# 1. Importação do Arquivo Base
source qos_base.tcl

# 2. Criação dos Nós
set n0 [$ns node] 
set n1 [$ns node]

# 3. Criação do Link com Latência Variável
# Experimente diferentes valores para o delay (ex: 10ms, 100ms, 500ms)
set link_delay "10ms" ;# Latência do link 
create_link $n0 $n1 $default_bw $link_delay $default_queue 

# 4. Criação dos Agentes e Aplicações
set udp0 [new Agent/UDP] 
$ns attach-agent $n0 $udp0 
set cbr0 [new Application/Traffic/CBR] 
$cbr0 attach-agent $udp0 
$cbr0 set packetSize_ 1000 
$cbr0 set interval_ 0.01 ;# 100 pacotes/segundo 
set null0 [new Agent/Null] 
$ns attach-agent $n1 $null0 
$udp0 set class_ 0 ;# Para identificação no trace 
$ns connect $udp0 $null0 

# 5. Agendamento de Eventos 
$ns at 0.5 "$cbr0 start" 
$ns at 4.5 "$cbr0 stop" 
$ns at 5.0 "finish" 

# 6. Início da Simulação 
$ns run
]
```
### **5.2. Análise da Latência no Arquivo de Trace (.tr)**

*   Analisei o arquivo `lab_latencia.tr`, identificando o envio e recebimento de pacotes para calcular a latência de ponta a ponta.

**Entrega:** Trecho do arquivo `.tr` destacando um pacote enviado e seu respectivo recebimento.
```
[+ 0.5 0 1 cbr 1000 ------- 0 0.0 1.0 0 0]
[- 0.5 0 1 cbr 1000 ------- 0 0.0 1.0 0 0]
[r 0.608 0 1 cbr 1000 ------- 0 0.0 1.0 0 0]
```

**Cálculos da Latência:**

| `link_delay` Configurado | Timestamp Envio | Timestamp Recebimento | Latência Calculada |
| :----------------------- | :-------------- | :-------------------- | :----------------- |
| [Valor 1 (e.g., 10ms)]   | [0.5]         | [0.518]               | [18ms]        |
| [Valor 2 (e.g., 100ms)]  | [0.5]         | [0.608]               | [108ms]        |
| [Valor 3 (e.g., 500ms)]  | [0.5]         | [---]               | [908ms]        |

### **5.3. Perguntas para Refletir e Discutir**

1.  **Qual a relação entre o `link_delay` configurado no script e a latência medida no arquivo `.tr`?**
    *   [quanto maior for o link_delay, maior será a latencia calculada como podemos ver acima na tabela]
2.  **Como a latência afeta a percepção do usuário em aplicações como VoIP ou jogos online?**
    *   [com atrasos escancarados, personagem q n se movem com o tempo do clique, ataques q n saem, vozes q chegam atrasadas, entre outras pessimas experiencias]
3.  **Se o Dr. Martinez estivesse em Tóquio e o paciente em Manaus, qual seria o impacto na latência?**
    *   [A comunicação ficaria perceptivelmente mais lenta, fazendo os calculos de latencia total com a distacia q temos entre manaus e Tokio  que é mais ou menos de 15000Km, considerando os dados viajando a velocidade da luz temos um atraso de no minimo cerca 150ms, mas podendo chegar a certa de 300 ou 400 dependendo da situa'`ao facilmente]
---

## 6. Parte III: Jitter e Perda de Pacotes – A Variação Inesperada e o Preço da Imperfeição

**Contexto Teórico:** **Jitter** é a variação no atraso dos pacotes, causando "voz robotizada" (pacotes de Melody). A **perda de pacotes** ocorre quando um pacote não chega, sendo a tolerância variável por aplicação (pacotes de Data). O **RTCP (Real-Time Control Protocol)** é utilizado por aplicações em tempo real (como Google Meet) para reportar a qualidade da transmissão, incluindo jitter e perda.

### **6.1. Análise do Jitter e Perda de Pacotes no Wireshark (Captura Local de RTCP)**

*   Iniciei uma chamada no Google Meet e capturei o tráfego com o Wireshark.
*   Filtrei o tráfego por `rtcp` e identifiquei os tipos de pacotes (SR, RR, SDES, Bye).
*   Analisei os **Receiver Reports (RR)** para localizar os campos `Fraction Lost`, `Cumulative Number of Packets Lost` e `Interarrival Jitter`.

**Entregas:**

1.  Captura de tela do Wireshark mostrando a captura inicial de pacotes.
    
    ![Init](SHARK/init.png)
    
2.  Captura de tela do Wireshark mostrando o filtro `rtcp` aplicado.
   
    ![INSERIR CAPTURA DE TELA DO FILTRO RTCP APLICADO AQUI](SHARK/%7B4A48F185-ABAC-4444-9A87-622D9A07AF1A%7D.png)
   
3.  Captura de tela dos detalhes de um pacote **Receiver Report (RR)**, com os campos `Fraction Lost`, `Cumulative Number of Packets Lost` e `Interarrival Jitter` claramente visíveis.
  
   ![RR]SHARK/%7B672BE01D-344F-4017-995D-755D3895D625%7D.png)
  
s
**Valores Observados:**

*   **Interarrival Jitter:** [Valor Observado] ms
*   **Fraction Lost:** [Valor Observado] (ou % se convertido)
*   **Cumulative Number of Packets Lost:** [Valor Observado]

### **6.2. Perguntas para Refletir e Discutir**

1.  **Como esses valores de Jitter e Fraction Lost se comparam aos limites aceitáveis para uma boa qualidade de voz/vídeo (ex: jitter idealmente abaixo de 30ms, perda abaixo de 1%)?**
    *   [O valor de Fraction Lost é 248/256, o que representa uma perda de pacotes de 96.8% no intervalo que eu medi, esse valor é absurdamente alto e maior que o limite que seria considerado aceitável de menos 1%, tornando a comunicação de voz/vídeo impossível, embora que a chamada estava sendo executada fosse possivel ouvir a voz do outro lado perfeitamente. com essa perca de pacotes, o Jitter está bem acima do limite aceitavel tambem]
2.  **Por que o RTCP é essencial para aplicações em tempo real, mesmo que o RTP (dados de mídia) esteja criptografado?**
    *   [Porque o RTCP opera como um canal de controle fora da banda. Ele fornece relatórios essenciais com estatísticas da rede como as que foram capturadas nos prints acima pelo wireshark, estastisticas essas que permitem monitorar a Qualidade de Serviço (QoS) e adaptar a transmissão em tempo real, uma função de controle que a criptografia dos dados de mídia no RTP não oferece.  ]
3.  **Como as informações de jitter e perda de pacotes reportadas pelo RTCP podem ser usadas pela aplicação (Google Meet) para ajustar a qualidade da transmissão?**
    *   [Se a perda é alta ele pode diminuir a resolução do vídeo]
    *   [Se o jitter aumenta, ele aumenta os buffers de playout e pode priorizar áudio em relação ao vídeo para manter inteligibilidade]
    *   [De forma geral esses relatórios são usados para adaptação dinâmica(ABR — Adaptive Bitrate), garantindo que a transmissão continue fluida mesmo em redes instáveis, isso ocorre não só no meet mas em outras plataformas de audio visual onde há só a entrega, youtube por exemplo, a prioridade é o audio e a imagem, se a internet estiver instavel, ele diminui a qualidade para q não haja atraso nos dados mais importantes]

---

## 7. Parte IV: Throughput vs. Responsividade – O Dilema da Rede

**Contexto Teórico:** **Throughput** é a quantidade de dados em um tempo (Pablo/vídeo HD), enquanto **responsividade** é a rapidez da resposta (Flash/comando tátil). Nem sempre é possível ter ambos em níveis máximos simultaneamente.

### **7.1. Simulação de Throughput e Responsividade no NS2**

*   Criei e executei o script `lab_throughput_responsividade.tcl`, comparando o comportamento de FTP (alto throughput) com Ping (alta responsividade).

**Entrega:** O código `lab_throughput_responsividade.tcl` utilizado.
````
#[# lab_throughput_responsividade.tcl
# Simulação de Throughput vs. Responsividade
# 1. Importação do Arquivo Base
source qos_base.tcl
$ns color 1 blue
$ns color 2 red
# 2. Criação dos Nós
set n0 [$ns node]
set n1 [$ns node]
set n2 [$ns node]
set n3 [$ns node]
# 3. Criação dos Links
# Link principal com capacidade limitada para observar
#congestionamento
create_link $n0 $n1 "10Mb" "10ms" $default_queue
create_link $n1 $n2 "10Mb" "10ms" $default_queue
create_link $n1 $n3 "10Mb" "10ms" $default_queue
# 4. Aplicação de Alto Throughput (FTP)
set tcp_ftp [new Agent/TCP]
$ns attach-agent $n0 $tcp_ftp
$tcp_ftp set fid_ 1 ;
set ftp [new Application/FTP]
$ftp attach-agent $tcp_ftp
set sink_ftp [new Agent/TCPSink]
$ns attach-agent $n2 $sink_ftp
$ns connect $tcp_ftp $sink_ftp
# Define uma implementação Tcl para o método 'recv' do Agent/Ping.
Agent/Ping instproc recv {from rtt} {
 $self instvar node_
 puts "node [$node_ id] received ping answer from \
 $from with round-trip-time $rtt ms."
}
# 5. Aplicação de Alta Responsividade (Ping - ICMP)
set ping_agent [new Agent/Ping]
$ns attach-agent $n0 $ping_agent
$ping_agent set fid_ 2 ;
set ping_sink [new Agent/Ping]
$ns attach-agent $n3 $ping_sink
$ping_sink set fid_ 2 ;
$ns connect $ping_agent $ping_sink
# 6. Agendamento de Eventos
$ns at 0.5 "$ftp start"
$ns at 1.0 "$ping_agent send" ;# Envia um ping
$ns at 1.3 "$ping_agent send" ;# Envia outro ping
$ns at 1.6 "$ping_agent send" ;# Envia outro ping
$ns at 1.9 "$ping_agent send" ;# Envia outro ping
$ns at 2.2 "$ping_agent send" ;# Envia outro ping
$ns at 2.5 "$ping_agent send" ;# Envia outro ping
$ns at 2.8 "$ping_agent send" ;# Envia outro ping
$ns at 3.1 "$ping_agent send" ;# Envia outro ping
$ns at 3.4 "$ping_agent send" ;# Envia outro ping
$ns at 3.7 "$ping_agent send" ;# Envia outro ping
$ns at 4.5 "$ftp stop"
$ns at 5.0 "finish"
# 7. Início da Simulação
$ns run]
````

### **7.2. Análise do Throughput e Responsividade**

*   Analisei o arquivo `lab_throughput_responsividade.tr` para calcular o throughput do FTP e a latência de cada ping.

**Cálculos Detalhados do Throughput do FTP:**
*   Número de pacotes TCP recebidos: [1850]
*   Tamanho do pacote TCP (padrão NS2): 512 bytes (ou especifique se diferente)
*   Tempo total da simulação para FTP (stop - start): [4] segundos
*   Throughput = (Número de pacotes * Tamanho do pacote) / Tempo
*   Throughput (em Kbps/Mbps): [1.894Mbps]

**Cálculos da Latência para cada pacote Ping e Impacto do FTP:**

| Ping Nº | Timestamp Envio | Timestamp Recebimento | Latência (ms) | Observações sobre o Impacto do FTP |
| :------ | :-------------- | :-------------------- | :------------ | :--------------------------------- |
| 1       | [1.0]           | [1.041]                | [41]          | [Já demostra uma rede com tráfego pela latencia avalisada]|
| 2       | [1.3]           | [1.345]                | [45]          | [A latência aumentou um pouco, refletindo que está havendo tráfego continuo no FTP]        
| ...     | [1.6]           | [1.680]               | [80]          | [Ocorre um pico de latência, indicando que o buffer do roteador estava quase cheio, fazendo o ping esperar o tempo máximo na fila.]                             |
| 2       | [1.9]           |  [1.950]              | [50]          | [A latência diminui em relação ao pico, mas continua alta, mostrando que a rede permanece congestionada pela transferência de dados]                           |
  

### **7.3. Perguntas para Refletir e Discutir**

1.  **Qual aplicação (FTP ou Ping) é mais sensível à latência? Por quê?**
    *   [Ping é mais sensível. Sua única função é medir a latência (tempo de ida e volta). Uma alta latência afeta diretamente a finalidade da aplicação. O FTP,por usa vez, é muito focado em transferir grandes volumes de dados, por isso ele é mais sensível a vazão e tolera mais a latência.]
2.  **Como o throughput do FTP foi afetado pela capacidade do link?**
    *   [O throughput do FTP é diretamente limitado pela capacidade do link. O protocolo TCP tenta preencher o link com o máximo de dados possível, então a velocidade da transferência (throughput) será governada pelo gargalo da rede, ou seja, o link com a menor capacidade no caminho.]
3.  **Em um cenário de telecirurgia, qual seria a prioridade: alto throughput para o vídeo HD (Pablo) ou alta responsividade para os comandos do bisturi (Flash)? Justifique.**
    *   [A prioridade absoluta seria a alta responsividade (baixa latência) para os comandos do bisturi. Um atraso de milissegundos nos comandos do cirurgião pode ter consequências catastróficas. Enquanto uma queda momentânea na qualidade do vídeo HD é indesejável, um comando atrasado compromete a segurança e a precisão do procedimento, sendo um risco inaceitável.]

---

## 8. Parte V: Perda de Pacotes – O Preço da Imperfeição

**Contexto Teórico:** A perda de pacotes ocorre quando um pacote não chega ao destino. A tolerância a essa perda varia drasticamente entre as aplicações, como os dados vitais do paciente (Data).

### **8.1. Simulação de Perda de Pacotes no NS2**

*   Criei e executei o script `lab_perda.tcl`, ajustando a taxa de erro de bit (`rate_`) para diferentes valores (ex: 1e-2, 1e-5) no `ErrorModel`.

**Entrega:** O código `lab_perda.tcl` utilizado.
````
#[# lab_perda.tcl
# Simulação de Perda de Pacotes
# 1. Importação do Arquivo Base
source qos_base.tcl
# 2. Criação dos Nós
set n0 [$ns node]
set n1 [$ns node]
# 3. Criação do Link e Configuração do Modelo de Erro
create_link $n0 $n1 $default_bw $default_delay $default_queue
# >>> INÍCIO DA CONFIGURAÇÃO DO MODELO DE ERRO (ErrorModel) <<<
set em [new ErrorModel]
# Taxa de erro de bit (BER): 1 erro a cada 100 bits (1e-2 = 0.01)
# Você pode ajustar este valor para controlar a frequência das perdas.
# Uma BER de 1e-2 é bem alta, resultando em muitas perdas.
# Para perdas mais sutis, experimente valores como 1e-5 ou 1e-6.
$em set rate_ 1e-2
$em set unit_ bit
# Anexa o modelo de erro a AMBAS as direções do link (n0 para n1 e n1
#para n0)
$ns lossmodel $em $n0 $n1
$ns lossmodel $em $n1 $n0
# >>> FIM DA CONFIGURAÇÃO DO MODELO DE ERRO <<<
# 4. Criação dos Agentes e Aplicações (UDP - Tolerante a perdas)
set udp0 [new Agent/UDP]
$ns attach-agent $n0 $udp0
set cbr0 [new Application/Traffic/CBR]
$cbr0 attach-agent $udp0
$cbr0 set packetSize_ 500
$cbr0 set interval_ 0.01
set null0 [new Agent/Null]
$ns attach-agent $n1 $null0
$ns connect $udp0 $null0
# 5. Criação dos Agentes e Aplicações (TCP - Intolerante a perdas)
set tcp0 [new Agent/TCP]
$ns attach-agent $n0 $tcp0
set ftp0 [new Application/FTP]
$ftp0 attach-agent $tcp0
set sink0 [new Agent/TCPSink]
$ns attach-agent $n1 $sink0
$ns connect $tcp0 $sink0
# 6. Agendamento de Eventos
$ns at 0.5 "$cbr0 start"
$ns at 0.5 "$ftp0 start"
$ns at 4.5 "$cbr0 stop"
$ns at 4.5 "$ftp0 stop"
$ns at 5.0 "finish"
# 7. Início da Simulação
$ns run]
````

### **8.2. Análise da Perda de Pacotes no Arquivo de Trace (.tr)**

*   Analisei o arquivo `lab_perda.tr` para calcular a taxa de perda de pacotes UDP e observar o comportamento do TCP.

**Cálculos da Taxa de Perda de Pacotes UDP:**

| `rate_` Configurado (ErrorModel) | Pacotes UDP Enviados | Pacotes UDP Recebidos | Pacotes Perdidos | Taxa de Perda (%) |
| :------------------------------- | :------------------- | :-------------------- | :--------------- | :---------------- |
| [Valor 1 (e.g., 1e-2)]           | [1502]               | [1132]                 | [378]          | [24,6]             |
| [Valor 2 (e.g., 1e-5)]           | [1530]               | [1112]                 | [405]          | [27,3]             |

**Descrição do Comportamento do TCP:**
*   [ script mostra que uma aplicação FTP (que usa TCP) foi executada simultaneamente com o tráfego UDP. O TCP tenta usar toda a largura de banda disponível e retransmite pacotes perdidos para garantir a entrega. Esse comportamento agressivo, somado ao tráfego UDP constante, provavelmente causou congestionamento no link da rede. As perdas de pacotes TCP, portanto, não afetam a entrega final dos dados (pois eles são retransmitidos), mas causam uma severa degradação em seu throughput (vazão).E ao contribuir para o congestionamento, o TCP indiretamente piora a situação para os pacotes UDP, que também são descartados na fila do roteador.]

### **8.3. Perguntas para Refletir e Discutir**

1.  **Qual protocolo (UDP ou TCP) é mais afetado pela perda de pacotes em termos de entrega final? Por quê?**
    *   [O UDP é mais afetado pela perda de pacotes em termos de entrega final. O motivo é que o UDP não possui mecanismos de controle de fluxo, confirmação de recebimento (ACKs) ou retransmissão. Se um pacote UDP é perdido na rede independente do motivo, ele é perdido permanentemente. A aplicação que o utiliza não é notificada da perda logo não é há tentativa de recuperação. O TCP, por outro lado, garante a entrega de todos os pacotes na ordem correta, mandando novamente qualquer pacote que tenha sido perdido.]
2.  **Como a taxa de perda configurada no script (`rate_`) se compara à taxa de perda observada para o UDP?**
    *   [A taxa de perda observada para o UDP no trace foi de 34.3%. O parâmetro rate_ no script de simulação define a probabilidade de que um pacote seja descartado. A taxa observada é o resultado prático dessa probabilidade aplicada a um número finito de pacotes. Ideal  para um grande volume de dados, a taxa se aproximaria da taxa configurada. Neste caso, uma taxa de perda observada de 34.3% sugere que o valor de rate_ no script foi configurado para um valor próximo, como 0.34 ou 3.4e-1]
3.  **Dê exemplos de aplicações que toleram alta perda de pacotes e aplicações que não toleram nenhuma perda.**
      
*[ Aplicações que toleram perda (geralmente usam UDP):
 
    Streaming de vídeo/áudio ao vivo(Lives na twitch) e VoIP(ligações audio e vídeo): A prioridade é a baixa latência e a continuidade. É melhor perder um pequeno trecho de áudio ou um quadro de vídeo do        que atrasar toda a transmissão para recuperar dados antigos.
    Jogos Online(Lol, Valorant, Cs): Ações em tempo real precisam de velocidade máxima. A perda de um pacote de atualização de posição é menos prejudicial do que o "lag" causado pela espera de uma               retransmissão.]
*Aplicações que não toleram perda (geralmente usam TCP):

    Transferência de arquivos (FTP, downloads HTTP): A perda de um único bit pode corromper o arquivo inteiro. A integridade dos dados é essencial
    Navegação na Web (HTTP/HTTPS) e E-mails (SMTP): Todo o conteúdo (texto, código, imagens) deve ser entregue integralmente para que a página ou a mensagem seja exibida corretamente]
  




## 9. Parte VI: Consolidação e Perspectivas Futuras

### **Síntese do Aprendizado**

*   [

Os experimentos mostram que não tem uma "melhor" forma de mandar dados para todas as aplicações. Protocolos como UDP priorizam a velocidade ao invés da confiabilidade, sendo ideais para aplicações em tempo real que toleram pequenas perdas. Já o TCP garante a entrega total dos dados, mas sacrifica o desempenho (aumentando a latência e reduzindo o throughput) quando a rede perde pacotes. Este conflito é o principal desafio em cenários mais criticos.

Em uma telecirurgia por exemplo, a rede precisa transportar quatro fluxos de dados com necessidades opostas ao mesmo tempo:

    *Comandos táteis: Exigem latência ultra-baixa e perda de pacotes zero. Um atraso ou perda de comando pode ter consequências fatais.
    *Vídeo HD: Demanda alto throughput (vazão) e baixo jitter (variação da latência) para uma imagem estável e nítida.
    *Voz: Requer baixa latência e jitter para comunicação clara.(Diferente do que foi mostrado naquela chamada no meet)
    *Dados do paciente: A transferência de exames (ex: ressonância) exige confiabilidade total (TCP), enquanto monitores de sinais vitais precisam de entrega contínua e em tempo real.
    
Uma solução baseada em QoS (Qualidade de Serviço) é essencial para gerenciar essas demandas conflitantes. A estratégia consiste em classificar e priorizar o tráfego de rede:

    *Prioridade Máxima (Fila Expressa): Para os comandos táteis. Este tráfego "fura a fila", garantindo a menor latência e jitter possíveis, sem nenhuma perda.
    *Prioridade Alta: Para vídeo HD e voz. Esses dados têm preferência sobre os demais, assegurando a fluidez necessária para a equipe médica.
    *Prioridade Padrão: Para os sinais vitais do paciente, que precisam de consistência.
    *Baixa Prioridade (Best-Effort): Para a transferência de arquivos de exames e outros dados não críticos. Este tráfego utiliza a largura de banda que sobra, sem impactar as aplicações em tempo real.

Implementando essa hierarquia, a rede deixa de tratar todo o tráfego como igual e passa a garantir que os recursos sejam alocados de forma inteligente, viabilizando o sucesso e a segurança do procedimento cirúrgico

]


