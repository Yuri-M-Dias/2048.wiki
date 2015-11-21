#Checklists Code Complete.
#Recomendável:[Acesse o link no Github!](https://github.com/Yuri-M-Dias/2048/wiki/Aplica%C3%A7%C3%A3o-das-Checklists-do-Code-Complete.)
#Capítulos: 31, 32, 11, 10 e 14.
##Capítulo 10: Problemas gerais utilizando variáveis
| Inicializando variáveis |  Resultados |
|---------------------------|----------|
| Cada subrotina checa pela validação dos dados de entrada? | Não.  |
| O código declara variáveis onde elas são usadas pela primeira vez? | Nem sempre. |
| O código inicializa as variáveis enquanto elas são declaradas, se possível? | Em geral, sim. |
| O código inicializa variáveis perto de onde elas são utilizadas pela primeira vez, se não for possível declarar e inicializar elas ao mesmo tempo?| Na maioria das vezes sim. |
| Os contadores e acumuladores são inicializados propriamente e, se necessário, reinicializados cada vez que são utilizados? | São inicializados propriamente, mas não reinicializados, pois são temporários. |
| As variáveis são reinicializadas propriamente no código que é executado repetidamente? | Não é necessário. |
| O código compila sem avisos do compilador?| É interpretado, não compilado... |
| Se a sua linguagem usa de declarações implícitas, você compensou pelos problemas que eles causam?| Sim, utilizando de prototype. |

| Outras considerações utilizando dados | Resultado| 
|---------------------------|----------|
| Todas as variáveis tem o menor escopo o possível? | Dentro da mesma herança, sim. |
| As referências para as variáveis estão o mais próxima o possível, tanto de cada referência para uma variável e em tempo total de vida? | Não exatamente, visto a utilização do prototype. |
| As estruturas de controle correspondem aos tipos de dados? | Em sua maioria, sim. |
| Todos os tipos declarados estão sendo usados? | Sim. |
| Todas as variáveis estão afixadas em tempos apropriados, isto é, estão balanceadas entre a flexibilidade de afixação tardia e o aumento de complexidade relacionado a afixação tardia? | Não. |
| Cada variável tem apenas um propósito? | Sim. |
| O significado de cada variável é explícito, sem subentedimentos?| Na maioria da vezes, sim, mas não em casos utilizando prototype. |

##Capítulo 11: Poder na nomeação de variáveis
|Considerações gerais de nomeação | Resultados |
|---------------------------|----------|
| O nome representa totalmente e corretamente o que a variável representa/soluciona? | Sim, na maioria, porém temos problemas como “over” para representar o GameOver. |
| O nome representa um problema do mundo real ao invés de alguma solução específica da linguagem? |Sim | 
| O nome é grande o bastante para que você não tenha que decifrá-lo? | Não o bastante, mas a maioria do código sim.|
| Valores computadorizados, se existirem, estão no final do nome? |Não existem. |
| O nome utiliza contador ou index ao invés de “num”? | Não, utilizando “pos” em alguns lugares. |

| Nomeação de tipos de dados específicos | Resultados |
|---------------------------|----------|
| As variáveis de indexação de laços são relevantes(diferentes de i, j, k ou se o laço é maior de duas linhas, ou está neste)?| Não, a maioria tem nomes como i, j...|
| Todas as variáveis “temporárias” foram renomeadas para algo mais relevante? | Não o bastante, mas alguma sim. |
| As variáveis boolenas estão nomeadas de forma que o seu significado quando Verdeiras está claro? |Sim |
|Os tipos parecidos com enum incluem um prefixo ou sufixo que indica a categoria- por exemplo, Cor para CorVermelho, CorVerde…?| Não. |
| As constantes nomeadas estão nomeadas pelas entidades abstratas que elas representam ou pelos números que elas referem?| Sim, utilizando de prototype. |

| Convenções de Nomeação | Resultados |
|---------------------------|----------|
| A convenção distingue entre dados locais, classes e globais? | Não. |
| A convenção distingue entre tipos nomeados, constantes nomeadas, tipos enumerados e variáveis? | Não. |
| A convenção identifica parâmetros de entrada para as linguagens que não os fazem obrigatórios? | Mais ou menos, com prototype. |
| A convenção é mais compatível o possível com convenções padrões da linguagem?| Sim, na maioria. |
| Os nomes estão formatados para legibilidade?| A maioria, sim. |

| Nomes curtos | Resultados |
|---------------------------|----------|
| O código usa nomes longos(a menos que seja necessário o uso de nomes curtos)?| Não o bastante, só as vezes.|
| O código evita abreviações que poupam apenas um caracter? |Sim. |
| Todas as palavras são abreviadas com consistência? | Sim. |
| Os nomes são pronunciáveis? | Sim. |
| Nomes que podem ser pronunciados errôneamente são evitados? | Sim. |
| Nomes curtos estão documentados em tabelas de tradução? | Não. |

| Problemas comuns: você evitou… | Resultados |
|---------------------------|----------|
|... nomes que podem ser confundidos? | Não o bastante. |
| … nomes com significados semelhantes?| Sim. |
| … nomes que são diferentes por apenas um ou dois caracteres? | Sim. |
| … nomes que tem sons parecidos?| Sim. |
| … nomes que usam numerais? | Sim. |
| … nomes que são escritos errados de forma intencional para fazer eles mais curtos?| Não o bastante. |
| … nomes que são comunmente escritos errado?| Sim. |
| ... nomes que conflitam com padrões de dependências, rotinas ou nomes pré determinados?| Não o bastante. |
| .. nomes totalmente arbitrárias? | Não o bastante, em algumas lugares os nomes são estranhos. |
| … nomes difíceis de ler? | Sim. |

##Capítulo 14: Organização de código 
|Organização de código direto | Resultado |
|---------------------------|----------|
| O código faz dependências entre as asserções óbvias? | Sim, nomeadas. |
| A nomeação de rotinas faz as dependências óbvias? | Sim. |
| Os parâmetros das rotinas fazem as dependências óbvias? | Sim. |
| Os comentários descrevem dependências que seriam confusas de outra maneira? | Sim  |
| As variáveis da casa foram checadas para dependências sequenciais em partes críticas do código? | Sim. |
| O código é lido do topo para o fundo? | Sim, porém tem vários arquivos diferentes de dependências necessárias para o desenvolvimento. |
| As afirmações estão agrupadas? | Não, estão espalhadas em cada função. |
| Afirmações relativamente independentes foram movidas para as suas próprias rotinas? | A grande maioria, sim. |
##Capítulo 32: Código Auto-Documentado

| CHECKLIST: Boas Práticas em Comentários no Código | Resultados |
|---------------------------|----------|
| Uma pessoa que pegar o código imediatamente consegue entendê-lo com facilidade? | Sim |
| Os comentários explicam a intenção do código ou resumem o que ele faz? Ou apenas repetem o código? | Sim, os métodos possuem comentárioa simples w explicam o que ele deverría 	fazer ao ser executado. |
|  Foi utilizado o Processo de Programação com Pseudocódigo para reduzir o processo de comentários? | Não. |
|  Há código complicado que foi reescrito em vez de ter sido comentado? | Não. |
|  Os comentários estão atualizados? | Sim. |
|  Os comentários estão claros e corretos? | Sim. |
|  O estilo de comentário feito permite que ele seja facilmente reescrito? | Sim. |

| Declarações e Parágrafos | Resultado|
|------|-------|
|  O código evita comentários endline? | Sim. |
|  Os comentários focam em “por quê” em vez de “como”? | Os comentários descrevem, em geral, a funcionalidade/objetivo daquele trecho de código. |
|  Os comentários preparam o leitor para o código que virá a seguir? | Sim. |
|  Os os comentários são válidos? A redundância, o exagero e a falta de objetividade foi retirada ou evitada? | Sim, os comentários são objetivos e claros. |
|  Situações inesperadas foram documentadas? | Não. |
|  Abreviações foram evitadas? | Não há abreviações nos comentários do código. |
|  O código que trabalha em torno de algum erro ou falha não documentada, está comentado? | Não há comentários sobre erros ou falhas no código. |


| Declaração de Dados| Resultado|
|------|-------|
|  As unidades de declaração de dados estão comentadas? | Não. |
|  Os intervalos de dados de valores numéricos estão comentados? | Não. |
|  As intenções/significados do código estão comentados? | Em sua maioria, sim. |
|  As limitações de inserção de dados estão comentados? | Não. |
|  Cada variável foi comentada quando foi declarada? | Em sua maioria, não. |
|  Cada variável global foi identificada, assim como cada uso dela, por convenção de nomes ou comentarios? | Sim, todas as variáveis estão identificadas e seguem convenção de nomes, porém não há comentários nelas. |
|  Números mágicos foram substituídos por constantes ou variáveis ou foram apenas documentados? | Sim, foram sobstituídos por variáveis. (??????) |


| Estruturas de Controle | Resultado|
|------|-------|
|  Cada estrutura de controle está comentada? | Em sua maioria, as estruturas de controle estão comentadas. |
|  O final de longas e complexas estruturas de controle estão comentadas ou, quando possível, simplificadas para que não precisem de comentários? | Sim. |


| Rotinas | Resultado|
|------|-------|
|  A proposta de cada rotina está comentada? |  Não há descrição de rotinas. |
|  Cada fato sobre cada rotina está explicito em comentários? |  Não há descrição de rotinas. |

| Arquivos, Classes e Programas | Resultado|
|------|-------|
|  O prgrama tem uma documentação pequena, assim como a descrita no Book Paradigm, que nos dá uma visão geral sobre como o programa está organizado? | Não havia documentação alguma do software, além do documento de requisitos que foi levantado, que apresenta uma visão geral sobre o programa. |
|  A proposta de cada arquivo está descrita? | Não. |
|  O nome do autor, e-mail, e telefone estão descritos? | O código-fonte do projeto está disponível no GitHub do autor, que possui seu nome, email e informações para contato. |

| Classes | Resultado|
|------|-------|
|  As interfaces das classes possuem abstração consistente? | Não há uso de interfaces na aplicação. |
|  A classe está bem nomeada, o seu nome descreve seu objetivo central? | Sim. |
|  A interface das classes torna óbvio como se deve utilizar a classe? | Não há uso de interfaces na aplicação. |
|  A interface da classe deixa abstrato o suficiente a ponto de não ter que pensar muito sobre como os serviços são implementados? Você consegue tratar a classe com textes caixa preta? | Não há uso de interfaces na aplicação. |


| Rotinas | Resultado|
|------|-------|
|  Cada nome das rotinas descreve exatamente o que cada rotina faz? | Não há descrição de rotinas. |
|  Cada rotina descreve uma performance bem definida de uma tarefa? |  Não há descrição de rotinas. |
| Cada rotinas de interface é óbvia e clara? |  Não há descrição de rotinas. |

| Nomes dos Dados | Resultado|
|------|-------|
|  Os tipos de nomes são descritíveis suficiente para ajudar a documentar a declaração dos dados? | Sim. |
| As variáveis são bem nomeadas? | Sim. |
|  As variáveis são usadas somente com o proósito para que foram criadas? | Sim. |
|  Os loops possuem mais variáveis do que “i”, “j”, e ”k”? | Não. |
|  Tipos bem nomeados são usados em vez de variáveis booleanas e bandeiras improvisadas? | Sim, mas há também o uso de variáveis booleanas. |
|  Constantes nomeadas são usadas em vez de números mágicos ou strings mágicas? | Sim.(?????) |
|  Convenções nominais são usadas nos nomes, tipos numerados, nomes de constantes, variáveis locais, variáveis globais e variáveis de classe? | Sim. |

| Organização dos Dados | Resultado|
|------|-------|
|  Variáveis extra são usadas claramente quando necessitadas? | Sim, geralmente foram usadas variáveis locais. |
|  As referẽncias às variáveis está juntas? | Sim. |
| Os tipos de dados são simples suficiente a ponto de minimizar a complexidade? | Sim. |
|  Os dados de acesso complicado são acessados por rotinas de acesso abstrato? |  Não há descrição de rotinas de nenhum tipo. |


| Controle | Resultado|
|------|-------|
| O nome do pacote que possui o código é claro? | Sim. |
| Arquivos com funções relacionadas estão agrupados juntos? | Sim. |
| Grupos de declarações independentes relacionadas estão empacotados em suas próprias rotinas? | Arquivos relacionados estão agrupados juntos, mas não há definição de rotinas. |
| As funções de controle são simples suficientes a ponto de minimizar complexidade? | Sim. |
| Cada loop possui uma única função, como uma rotina bem definida faria? | Sim. |
| Expressões booleanas são simplificadas usando variáveis booleanas adicionais, funções booleanas ou tabelas de decosões? | Não, não há a necessidade de simplificação, uma vez que as expressões booleanas usadas são simples o suficiente. | 

| Layout | Resultado|
|------|-------|
|  O layout do programa mostra sua estrutura lógica? | Não. |

| Design | Resultado|
|------|-------|
|  O código é simples e evita gambiarra? | Sim. |
|  Os detalhes de implementações estão escondidos o máximo possível? | Sim. |
|  O programa é escrito, em termos de domínio do problema, o máximo possível do que em termos de ciências da computação e estruturas de linguagem de programação? | Sim. |

##Checklist 31 - Layout

| Geral | Resultado|
|------|-------|
| A formatação do código foi feita para clarear a estrutura lógica do código ? | Sim, as identações foram utilizadas de uma forma que torna o código mais claro.|
| O esquema de formatação foi usado consistentemente ? | Sim, a formatação do código foi padronizada em todo o código. |
| O esquema de formatação resulta em um código fácil de manter ? | Sim, a formatação está boa, tornando o código mais legível, logo mais fácil de manter. |
| O esquema de formatação melhora a legibilidade do código ? | A formatação do código está ideal e a leitura deste é fácil. |

| Estrutura de controle | Resultado|
|------|-------|
| Os blocos sequenciais são separados por uma linha em branco ? | Sim. |
| Existem expressões complicadas formatadas para melhor legibilidade ? | Não foi encontrada nenhuma expressão complexa. |
| As declarações únicas estão formatados consistentemente ? | Sim. |
| Os case's estão formatados de uma forma consistente com as outras estruturas de controle ? | Não existem cases no código. |
| Os gotos estão formatados de uma forma que o uso deles fica óbvio ? | Não existem gotos no código. |

| Declarações individuais | Resultado|
|------|-------|
| Espaços em branco são usados para fazer expressões lógicas mais legiveis ? | 	Sim, no uso do operador ternário são utilizados espaços em branco para melhorar a legibilidade. |
| Declarações incompletas terminam a linha de uma forma que é obviamente incorreta ? | Não existem declarações incompletas (quebra de linha) no código. |
| Cada linha contêm no máximo uma declaração ? | Sim. |
| Existe no máximo uma declaração de dado por linha ? | Sim, não foi encontrada mais de uma declaração por linha. |

| Comentários | Resultado|
|------|-------|
| Os comentários estão indentados na mesma quantidade de espações que o código que ele descreve ? | Sim |
| O estilo de comentário fácil de manter ? | Sim |

| Funções | Resultado|
|------|-------|
| Os parâmetros de cada função formatados para que o parâmetro seja fácil de ler, modificar e comentar ? | Sim, são seperados por um espaço. |
| Linhas em branco são usadas para separar partes das funções ? | Sim, as funções são organizadas com auxílos de linhas em braco. |

| Classes, arquivos e programas | Resultado|
|------|-------|
| Existe um relacionamento um para um entre classes e arquivos para a maioria das classes e arquivos ? | Sim, não existe mais de um módulo por arquivo |
| Se um arquivo contém múltiplas classes, todas as funções de cada classe estão agrupados e é classe é facilmente identificada ? |	Não existe mais de uma classe por arquivo. |
| As funções dentro do arquivos são separadas por linhas em branco ? | Sim |
| Ao invés de um princípio de organização, as funções são ordenadas alfabeticamente ? | As funções não são ordenadas alfabeticamente. |




