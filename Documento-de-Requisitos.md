#Documento de Especificação de Requisitos - **2048**
#Autores:
>Daniel de Oliveira

>Gabriela Aimée

>Rafael Canêdo

>Yuri Matheus Dias

## 1.                  Introdução

### 1.1     Definições, Acrônimos e Abreviações

**RFUNX**: Requisito Funcional X(em que X representa o número do requisito)

**RNFUNX**: Requisito Não Funcional X(em que X representa o número do requisito).

## 2.                  Descrição Geral de Funcionalidades
O jogo 2048 é um jogo dinâmico que nunca será jogado da mesma maneira, pois ele gera todos os número utilizados aleatoriamente e que mudam a cada movimento que o usuário, sendo que o jogo consiste em juntar quadrados com o mesmo número em múltiplos de 2 até chegar no número 2048.

## 3.                  Requisitos Específicos
O jogo deve ser jogável com apenas 4 teclas de direcionamento, que indicam quando os quadrados devem ser empurrados para cada um dos lados no tabuleiro. Cada quadrado pode conter um múltiplo de 2, sendo que dois quadrados só se juntam quando tem o mesmo número, esse número é somado quando eles se juntam, mostrando o novo número no lugar do quadrado que foi adicionado que está na direção da seta pressionada para fazer o movimento. Todo novo movimento que for feito um novo quadrado, contendo 2 ou 4, deve aparecer em um dos cantos possíveis e disponíveis(sem quadrado) do tabuleiro, até que todos os espaços no tabuleiro estejam preenchidos e novas combinações de números não são mais possíveis, que seria o estado de Game Over. O objetivo do jogo seria passar por todos os números somando de 2 até ter um só quadrado com o número 2048, porém o jogo pode ser continuado após chegar nesse número, contabilizando as mudanças para o resultado do jogo de qualquer maneira. O resultado pode ser compartilhado após chegar no quadrado de número 2048, e em qualquer momento após isso caso o usuário queira. O jogo deve ser fácil o bastante para ser jogado sem muitas instruções, e intuitivo para que as regras e o funcionamento do mesmo sejam entendidas após alguns poucos movimentos.

### 3.1     Funcionalidades

| RFUN | Descrição |
|----------|---------------|
| RFUN 1 | O sistema deverá disponibilizar cinco modos de jogo: fácil, normal, difícil erelógio  |
| RFUN 2 | O sistema deverá disponibilizar opção de compartilhamento dos resultados nas redes sociais facebook e twitter |
| RFUN 3 | O sistema deverá disponibilizar tempo total gasto para finalizar a partida ao atingir os objetivos do modo escolhido, junto de um resultado com a pontuação do usuário. |
| RFUN 4 | O sistema deverá disponibilizar o número da maior célula atingida das partidas jogadas. |
| RFUN 5 | O sistema deverá avisar o usuário caso não haja mais formas de movimentação dos blocos e finalizar a partida, oferecendo opção de início de outra partida. |

#### 3.1.1 Requisito Funcional 1 - RFUN1

O sistema deverá disponibilizar cinco modos de jogo: fácil, normal, difícil, relógio e reverso.

*Descrição dos modos*

**Fácil**: o jogador deverá mover os blocos dispostos no grid para os lados, somando blocos de valores correspondentes até atingir 2048. Os blocos assumem potências de 2 como valor, sendo que no início surgirão 2 blocos de valor 2 ou 4 aleatoriamente nos espaços disponíveis do grid e a partir de cada movimentação um novo bloco surgirá sob essas mesmas condições. Não há tempo limite para atingir o resultado, e o jogo acaba caso o resultado 2048 seja obtido (vitória) ou todos os espaços estejam ocupados e não haja possibilidade de soma através da movimentação dos blocos dispostos. Para auxílio da tarefa, o jogador terá acesso ao recurso descrito a seguir três vezes durante a partida.

**Recurso**: o jogador poderá desfazer até os últimos três movimentos realizados, com mínimo de três movimentações entre o uso do recurso.

**Normal/Clássico**: possui as mesmas condições do modo Fácil, com exceção do acesso ao recurso disponível no mesmo.

**Difícil**: possui condições próximas do modo Normal/Clássico, com a adição de um empecilho nas partidas, descrito a seguir.

**Empecilho**: após cada movimentação de blocos realizada, serão aleatoriamente ofuscados 4 blocos/espaços do grid, exceto os blocos iniciais e os novos blocos de valor 2 que surgirão nos espaços disponíveis após cada movimentação.

**Relógio**: possui condições próximas do modo Difícil, com substituição do empecilho existente pelo descrito a seguir.

**Empecilho**: o jogador deverá atingir o objetivo do game, mas com tempo limitado. A partida iniciará com 5 segundos disponíveis num cronômetro regressivo disposto na tela e serão somados ao cronômetro 2 segundos, caso nenhum bloco seja somado como resultado de uma movimentação, e 3 caso um ou mais blocos sejam somados como resultado de uma movimentação.

#### 3.1.1 Requisito Funcional 2 - RFUN2

O sistema deverá disponibilizar opção de compartilhamento dos resultados nas redes sociais facebook e twitter. Esse compartilhamento estará disponível apenas após o usuário chegar num quadrado de número 2048, e pode ser ativado qualquer momento após essa marca conforme o usuário desejar.

#### 3.1.1 Requisito Funcional 3 - RFUN3

O sistema deverá disponibilizar o tempo gasto de jogo para chegar no 2048 quando o usuário conseguir, e também quando ficar sem movimentos possíveis restantes e chegar no Game Over. A pontuação é calculada somando o resultado de cada junção de quadrados, por exemplo, quando dois quadrados 2 se juntam e viram um de 4, é adicionado 4 a pontução do usuário. Isso vale para quaisquer movimentos que o usuário faça, sendo que se em um mesmo movimento ele consiga dois quadrados de 4, ele terá um acréscimo de 8 na sua pontuação.

#### 3.1.1 Requisito Funcional Quatro - RFUN4

O sistema deverá armazenar e disponibilizar ao usuário a informação de qual foi a maior célula obtida dentre as partidas jogadas pelo jogador.

##3.2 Usabilidade

#### 3.2.1  Requisito de Usabilidade Um
	
O jogo deverá ter uma interface simples de modo que, até sem acessar as regras, um jogador qualquer possa inferi-las durante uma partida.

### 3.3    Desempenho

#### 3.3.1 Requisito de Desempenho Um

O jogo deverá possuir um tempo de resposta máximo de 0,1 seg a cada interação do usuário.

### 3.4 Manutenibilidade

#### 3.4.1 Requisito de Manutenibilidade 1 - Orientações no código

Todo o código-fonte deverá estar documentado segundo padrões e comentários, contendo:
- Descrição geral das classes, sendo que documentos que não utilizem de uma abordagem orientada a objetos também devem conter uma explicação do seu própósito no começo dos mesmos;
- Descrição sucinta de entradas (argumentos), saídas e tarefas que cada método realiza;
- Nomes auto-explicativos para métodos, variáveis e semelhantes relativos ao propósito de cada um deles;
- Identação dos arquivos-fonte, restringindo-se apenas ao necessário para manter a legibilidade do mesmo.

### 3.5 Restrições de Design

#### 3.5.1    Restrição de Design 1 - RD1

As adições de conteúdo ao software deverão respeitar as mesmas tecnologias utilizadas pelo sistema original, feitas em Javascript com o estilo de código condizente.

### 3.6     Observações Legais, de Direitos Autorais etc

Como resultado da licença utilizada no jogo original(MIT), o jogo também deve ser oferecido utilizando da mesma, onde, por padrão, todo o resultado saindo da base desse software deve ser oferecido nas mesmas condições de gratuidade e distribuição.

### 3.7     Padrões Aplicáveis

Teremos apenas o padrão i18n de internacionalização, que pode ser aplicado na tradução do menu do sistema e em demais funcionalidades que precisem de textos no jogo.
