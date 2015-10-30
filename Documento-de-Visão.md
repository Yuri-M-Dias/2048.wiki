## Documento de Visão
## 
**2048**

* Daniel de Oliveira Vasconcelos
* Gabriela Aimée Guimarães
* Rafael Canêdo de Moraes Mereb
* Yuri Matheus Dias Pereira

## 1. Introdução
A finalidade deste documento é coletar, analisar e definir necessidades e recursos do Projeto 2048. Ele se concentra nos recursos necessários aos envolvidos e aos usuários-alvo e nas razões que levam a essas necessidades. Os detalhes de como o 2048 satisfaz essas necessidades são descritos no caso de uso e nas especificações suplementares, assim como suas funcionalidades e detalhamento do escopo.
### 1.2 Referências
Link do repositório: https://github.com/Yuri-M-Dias/2048

## 2. Descrições dos Envolvidos e dos Usuários
### 2.1  Resumo dos Envolvidos e Usuários
| Nome | Descrição | Responsabilidades | Responsável |
|----------|-------------|-----------------------------|------------------|
| Líder do Projeto | Será o líder responsável por gerenciar o projeto no tempo estipulado. | Deve atribuir tarefas, gerenciar o escopo e o tempo da sua equipe e garantir que o projeto seja entregue no tempo estipulado, utilizando dos recursos estipulados. Também deve gerenciar o repositório onde os documentos serão salvos e versionados. | Gabriela Aimée |
| Engenheiro de Requisitos | Irá gerenciar os requisitos e as suas mudanças, também procurando por novas definições dos requisitos utilizados no sistema. | Detalhamento dos casos de uso do sistema, definição dos requisitos funcionais e não funcionais, e responsável pelo documento de detalhamento dos requisitos. | Rafael Canêdo |
| Arquiteto de Software | Gerenciará a arquitetura e a definição formal de como os componentes do sistema se relacionam e conversam entre si. | Detalhar os componentes do sistema e a forma como eles conversam, e fazer os diagramas necessários para tal detalhamento, para poder ser implementado na fase de construção.  | Yuri Matheus Dias  |
| Programador | Irá fazer novas funcionalidades e cuidar do gerenciamento do código fonte do projeto. | Deve ter proeficiência na linguagem em que o sistema será implementado, com conhecimento das funcionalidades e das restrições do mesmo, para poder melhorar o código fonte e criar novas funcionalidades.  | Daniel de Oliveira  |
| Usuário | Será o usuário final do sistema, que o acessará da forma que achar conveniente. | Apenas irá utilizar o sistema final. | Qualquer usuário com acesso ao sistema. |

### 2.2 Ambiente do Usuário
O ambiente do jogo pode ser mobile ou web, para apenas um jogador. O tempo médio para a execução da tarefa é de variável para cada jogador, estimativa média de 5 minutos.

## 3. Visão Geral do Produto

### 3.1 Perspectiva do Produto
2048 é um jogo interativo cujo objetivo é atingir 2048 pontos mesclando blocos com valores múltiplos de 2. É jogado em um tabuleiro de 4x4, com blocos numéricos que deslizam suavemente quando o jogador os move usando as quatro setas. Cada vez, um novo aparece aleatoriamente em um local vazio na placa com um valor de 2 ou 4. Os blocos deslizam o mais longe possível na direção escolhida até que eles sejam interrompidos por qualquer outro bloco ou a borda do tabuleiro. Se dois blocos do mesmo número colidem durante a movimentação, elas irão se fundir em um só bloco com o valor total da soma dos dois que colidiram. O bloco resultante não pode se fundir com outro novamente na mesma jogada. O objetivo do jogo é atingir a célula com 2048 pontos.
O jogo 2048 é auto-suficiente, funcionando normalmente no ambiente do usuário sem a influência de aplicativos ou interfaces de terceiros, possui a possibilidade de integração com o twitter, para compartilhar as pontuações.

### 3.2 Descrição do Produto
| Nome | Descrição |
|----------|-------------|
| Para | Usuário qualquer  |
| Que | Deseja entretenimento em um jogo de raciocínio lógico   |
|O(nome do produto) | 2048 |
|Que | Estimula a concentração, a percepção visual, a coordenação motora e a noção espacial do usuário |
|Nosso produto | Promove desafios únicos, gerados aleatóriamente, cada vez que o usuário joga.  |

### 3.3 Resumo dos Recursos
| Benefício para o Cliente | Recursos de Compartilhamento |
|-------------------------------------|------------------------------------------------|
| O usuário poderá compartilhar seus resultados em tempo real | APIs do facebook, twitter e google plus fornecem a opção de compartilhar os resultados do jogador. Assim, o mesmo poderá ter registros de suas pontuações e seus familiares, amigos, conhecidos, etc., poderão ter acesso à essas informações e ao jogo, em si. |
| Reiniciar o Jogo | É possível reiniciar o jogo a qualquer momento durante o processo. 
| Armazena a Maior Pontuação | Armazena a maior pontuação feita pelo usuário. |

### 3.4 Custos e Preços
O produto que temos como base é open-source e não precisaremos de nenhum hardware ou software proprietário para desenvolver o projeto. Então, como custo do projeto temos somente o tempo dos membros da equipe a serem investidos.
O projeto está sendo desenvolvido como um trabalho acadêmico de aprendizado de técnicas de engenharia reversa. Com isso, o produto final e toda a documentação desenvolvida ao final do deste projeto será disponilizada de forma gratuita no repositório do GitHub.

### 3.5 Licenciamento e Instalação
Não será necessário nenhum esforço com relação à licensiamento e instalação. O software produzido será distribuído de forma gratuita no GitHub. Além disso, o software é web e poderá ser executado em qualquer navegador sem a necessidade de instalação.

## 4. Restrições
Como a proposta é de aprimoramento do software original, temos as seguintes restrições:
* O software deverá estar disponível na web, ou no ambiente do usuário, sempre que necessário; 
* O design deverá ser responsivo, ajustável ao ambiente em que está operando;
* O design deverá compartilhar da mesma paleta de cores utilizada pelo original;
* O jogo deverá utilizar as mesmas tecnologias do projeto original, tais como javascript, CSS, HTML, etc.;
