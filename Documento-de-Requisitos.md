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
| RFUN 1| O sistema possibilitará o início de uma partida |
| RFUN 2 | O sistema deverá disponibilizar a mescla de células em cada partida em andamento |
| RFUN 3 | O sistema exibirá instruções de jogo |
| RFUN 4 | O sistema exibirá créditos do jogo |
| RFUN 5 | O sistema deverá disponibilizar cinco modos de jogo: fácil, normal, difícil erelógio  |
| RFUN 6 | O sistema deverá disponibilizar opção de compartilhamento dos resultados nas redes sociais facebook e twitter |
| RFUN 7 | O sistema deverá disponibilizar tempo total gasto para finalizar a partida ao atingir os objetivos do modo escolhido, junto de um resultado com a pontuação do usuário. |
| RFUN 8 | O sistema exibirá os recordes do jogador |
| RFUN 9 | O sistema deverá disponibilizar o fim da partida (GameOver), oferecendo em seguida a opção de início de outra partida. |

#### 3.1.1 Requisito Funcional 1 - RFUN1

O sistema deverá disponibilizar o início de um novo jogo utilizando um botão acessível a qualquer momento, fora da área do grid.

#### 3.1.2 Requisito Funcional 2 - RFUN2

O sistema deverá exibir a pontuação associada a cada célula a todo momento (sujeito a alterações segundo modo de jogo escolhido). Também possibilitará que o jogador mova as células (quando a movimentação delas estiver livre) na direção pretendida, e que a pontuação seja somada no momento de colisão entre células de mesmo valor associado. No momento de colisão, a célula que estiver mais na extremidade da direção escolhida será a remanescente. 

#### 3.1.3 Requisito Funcional 3 - RFUN3

O sistema exibirá pequenas instruções de como jogar uma partida do jogo 2048 a todo momento na interface do cliente. 

#### 3.1.4 Requisito Funcional 4 - RFUN4

O sistema exibirá os créditos do jogo 2048 na tela principal, de forma que os colaboradores estejam visíveis na interface do cliente. 

#### 3.1.5 Requisito Funcional 5 - RFUN5

O sistema deverá disponibilizar cinco modos de jogo: fácil, normal, relógio e difícil.

*Descrição dos modos*

**Fácil**: o jogador deverá mover os blocos dispostos no grid para os lados, somando blocos de valores correspondentes até atingir 2048. Os blocos assumem potências de 2 como valor, sendo que no início surgirão 2 blocos de valor 2 ou 4 aleatoriamente nos espaços disponíveis do grid e a partir de cada movimentação um novo bloco surgirá sob essas mesmas condições. Não há tempo limite para atingir o resultado, e o jogo acaba caso o resultado 1024 seja obtido (vitória) ou todos os espaços estejam ocupados e não haja possibilidade de soma através da movimentação dos blocos dispostos. 

**Normal/Clássico**: possui as mesmas condições do modo Fácil, porém a condição de vitória é de atingir o resultado de 2048

**Relógio**: possui condições próximas do modo Clássico, porém as o jogador pode escolher um tempo máximo para chegar na condição de vitória, recebendo Game Over caso não consiga atingir a célula no tempo escolhido.

**Difícil**: possui condições semelhantes ao modo Relógio, porém jogador deverá atingir o objetivo do game, mas com tempo limitado. A partida iniciará com 5 segundos disponíveis num cronômetro regressivo disposto na tela e serão somados ao cronômetro 2 segundos, caso nenhum bloco seja somado como resultado de uma movimentação, e 3 caso um ou mais blocos sejam somados como resultado de uma movimentação.

#### 3.1.6 Requisito Funcional 6 - RFUN2

O sistema deverá disponibilizar opção de compartilhamento dos resultados nas redes sociais facebook e twitter. Esse compartilhamento estará disponível apenas após o usuário chegar num quadrado de número 2048, e pode ser ativado qualquer momento após essa marca conforme o usuário desejar.

#### 3.1.7 Requisito Funcional 7 - RFUN7

O sistema deverá disponibilizar o tempo gasto de jogo para chegar no 2048 quando o usuário conseguir, e também quando ficar sem movimentos possíveis restantes e chegar no Game Over. A pontuação é calculada somando o resultado de cada junção de quadrados, por exemplo, quando dois quadrados 2 se juntam e viram um de 4, é adicionado 4 a pontução do usuário. Isso vale para quaisquer movimentos que o usuário faça, sendo que se em um mesmo movimento ele consiga dois quadrados de 4, ele terá um acréscimo de 8 na sua pontuação.

#### 3.1.8 Requisito Funcional 8 - RFUN8

O sistema deverá armazenar e disponibilizar ao usuário a informação de qual foi a maior célula obtida dentre as partidas jogadas pelo jogador.

#### 3.1.9 Requisito Funcional 9 - RFUN9

O sistema deverá disponibilizar o GameOver no momento em que os objetivos do modo de jogo forem alcançados ou não haja possível movimentação de blocos. Quando os objetivos são alcançados, o jogador vence a partida.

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

### 4     Observações Legais, de Direitos Autorais etc

Como resultado da licença utilizada no jogo original(MIT), o jogo também deve ser oferecido utilizando da mesma, onde, por padrão, todo o resultado saindo da base desse software deve ser oferecido nas mesmas condições de gratuidade e distribuição.

### 5     Padrões Aplicáveis

Teremos apenas o padrão i18n de internacionalização, que pode ser aplicado na tradução do menu do sistema e em demais funcionalidades que precisem de textos no jogo.

### 6 Detalhamento dos casos de uso
#### 6.1 CSU 1 - Movimentar e mesclar células
**Ator**:Jogador
**Descrição**: O jogador deve ser capaz de movimentar as células no tabuleiro, e as mesclar caso sejam de números iguais.
**Relação com os requisitos**: RFUN2

#### 6.2 CSU 2 - Gerar Células Aleatórias
**Ator**: Sistema
**Descrição**: O sistema deve gerar células novas aleatórias todas as vezes que duas células forem mescladas e que um movimento for feito. As células devem ser de 2 ou 4, também decididos aleatóriamente.
**Relação com os requisitos**: RFUN2

#### 6.3 CSU 3 - Diferir células visualmente
**Ator**: Sistema
**Descrição**: O sistema deve gerar uma cor diferente para cada número de célula, parando no 4096 e deixando os números subsequentes com a mesma cor gerada para o 4096.
**Relação com os requisitos**: RFUN2, RFUN9

#### 6.4 CSU 4 - Reiniciar/Continuar/Game Over
**Ator**: Jogador
**Descrição**: O jogador deve poder reiniciar o jogo em qualquer momento. Quando receber um Game Over por não ter mais movimentos possíveis, o jogo também deve poder ser reiniciado. O jogo também deve salvar o estado atual, permitindo continuar a jogar depois.
**Relação com os requisitos**: RFUN1, RFUN9

#### 6.5 CSU 5 - Jogar Modo Fácil
**Ator**: Jogador
**Descrição**: Todas as regras anteriores são aplicáveis, porém o jogo é considerado ganho quando ele consegue formar uma célula com o número 1024.
**Relação com os requisitos**: RFUN1, RFUN5

#### 6.6 CSU 6 - Jogar Modo Clássico
**Ator**: Jogador
**Descrição**: Todas as regras anteriores são aplicáveis, porém o jogo é considerado ganho quando ele consegue formar uma célula com o número 2048.
**Relação com os requisitos**: RFUN1, RFUN5

#### 6.7 CSU 7 - Jogar Modo Relógio
**Ator**: Jogador
**Descrição**: Funciona como o modo Clássico, porém o jogador pode setar um tempo máximo de jogo, onde ele irá ter um Game Over caso não consiga chegar no número 2048 antes do tempo especificado.
**Relação com os requisitos**: RFUN1, RFUN5

#### 6.8 CSU 8  - Jogar Modo Difícil
**Ator**: Jogador
**Descrição**: Funcionará como o Modo Relógio, porém quatro células escolhidas aleatoriamente irão ser obfuscadas e o jogador não poderá ver qual é o número delas. O jogador deverá atingir o objetivo do Modo Clássico, mas com tempo limitado. A partida iniciará com 5 segundos disponíveis num cronômetro regressivo disposto na tela e serão somados ao cronômetro 2 segundos, caso nenhum bloco seja somado como resultado de uma movimentação, e 3 caso um ou mais blocos sejam somados como resultado de uma movimentação, com um segundo adicional para cada bloco somado.
**Relação com os requisitos**: RFUN1, RFUN5, RFUN7

#### 6.9 CSU 9 - Compartilhar Resultados em Rede Social
**Ator**: Jogador
**Descrição**: O Jogador, ao ganhar o jogo em qualquer modo, pode escolher compartilhar seu resultado nas redes sociais Facebook e Twitter, com o seu tempo de jogo, pontução e modo de jogo vencido.
**Relação com os requisitos**: RFUN6, RFUN9

#### 6.10 CSU 10 - Visualizar Tempo, Pontuação, Recorde e Maior Célula atigida
**Ator**: Jogador
**Descrição**: O jogador deverá poder ver seu tempo de jogo, sua pontuação atual, o seu recorde até agora e a maior célula atingida de todos os tempos.
**Relação com os requisitos**: RFUN2, RFUN8
