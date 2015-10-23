
#Documento de Checklists para identificação dos artefatos disponíveis em um software. #

* Daniel de Oliveira Vasconcelos
* Gabriela Aimée
* Rafael Canêdo Mereb
* Yuri Matheus Dias Pereira

#Nome do Projeto: 2048 #

- Link para o projeto no GitHub(original): https://github.com/gabrielecirulli/2048
- Link para o fork do projeto onde poderemos atualizar sem problemas: https://github.com/Yuri-M-Dias/2048

### Requisitos ###
- [ ] Diagrama de Caso de Uso
- [ ] Documento de Especificação dos requisitos
- [ ] Definições de uma metodologia ágil de desenvolvimento.

### Aquitetura ###
- [ ] Diagrama de Classes
- [ ] Diagrama de Componentes

### Construção ###
- [ ] Código fonte
- [ ] Documentação do código, com todas as funções/classes com um documento descritivo.

### Verificação e Validação ###
- [ ] Documento especificando os casos de teste para os casos de uso especificados.
- [ ] Códigos de testes unitários e/ou de integração automatizados.
- [ ] Relatórios de testes manuais/automatizados e de usabilidade.

## Implementações futuras
* Sistema de pontuação bônus 
* Tempo de jogo (Maior pontuação no tempo x)
* Screenshots compartilhadas em mais redes sociais (atualmente a integração é somente com o Twitter).

## Resultados das Avaliações ##
<!--Avaliações realizadas utilizando os checklists do Capítulo 03 do livro Code Complete.-->

**Checklist de Requisitos Funcionais** | ** Resultados**
---------------------------------------------------|--------------------
❑ Todas as entradas para o sistema são especificadas, incluindo a sua origem, precisão,
intervalo de valores, e frequência? | --
❑  Todas as saídas a partir do sistema são especificadas, incluindo o seu destino,
precisão, faixa de valores, freqüência e formato? | --
❑  Todos os formatos de saída são especificados para páginas da Web, relatórios e assim por diante? | --
❑  Todo hardware externo e interfaces de software são especificados? | --
❑  São todas as interfaces de comunicação externas especificadas, incluindo o “aperto de mão” (handshaking), verificação de erros, e protocolos de comunicação? | --
❑  Todas as tarefas que o usuário deseja executar são especificadas? | --
❑ Os dados que são utilizados em cada tarefa e os dados resultantes de cada tarefa são  especificados? | --

**Checklist de Requisitos Não-Funcionais** | **Resultados**
---------------------------------------------------------|--------------------
❑ O nível de segurança é especificado? | --
❑  A confiabilidade é especificada, incluindo as consequências do fracasso de software, a informação vital que precisa ser protegido contra falhas, e a estratégia para detecção e recuperação de erros? | --
❑ O mínimo de memória da máquina e espaço livre em disco é especificado? | --
❑  A manutenibilidade do sistema foi especificada, incluindo a sua capacidade de se adaptar às mudanças na funcionalidade específica, as mudanças no ambiente operacional, e mudanças em suas interfaces com outro software? | --
❑  A definição de sucesso foi definida? E a definição de falha? | --

**Checklist de Qualidade dos Requisitos** | **Resultados**
-------------------------------------------------------|-------------------- 
❑  Os requisitos são escritos na linguagem do usuário? O usuário pensa da mesma forma? | --
❑  Cada requisito evita conflitos com outros requisitos? | --
❑  Os requisitos contribuem para a especificação de design? | --
❑ Os requisitos estão em um nível consistente de detalhamento? Algum requisito deveria ser mais detalhado? Algum requisito deveria ser menos detalhado? | --
❑  Os requisitos estão suficientemente claros para serem entregues a outra equipe de construção e continuarem sendo compreendidos? Os desenvolvedores pensam dessa maneira? | --
❑ Cada item é relevante para o problema e sua solução? Cada item pode ser rastreado até a origem do problema? | --
❑  Todo requisito é testável? Será possível a partir dos testes determinar qual(is) requisito(s) foi(foram) satisfeito(s)? | --

**Checklist de Completude dos Requisitos** | **Resultados**
----------------------------------------------------------|-------------------- 
❑  Onde a informação não está disponível antes do início da construção, as áreas de incompletude estão especificadas? | --
❑  Os requisitos estão completos no sentido que se o produto satisfaz cada requisito, ele será aceitável? | --
❑  Você está confortável com os requisitos elicitados? Você eliminou requisitos impossíveis de implementar e incluiu apenas os que satisfazem seu cliente ou seu chefe? | --

**Checklist de Arquitetura** | **Resultados**
------------------------------------|----------------
❑  A organização global do programa é clara, incluindo uma boa visão geral da arquitetura e justificativa? | --
❑ Os principais blocos de construção são bem definidos, incluindo suas áreas de responsabilidade e suas interfaces com outros blocos de construção? | --
❑ São todas as funções listadas nos requisitos cobertas de forma sensata pela construção? | --
❑ As classes mais críticas são descritas e justificadas? | --
❑ São todas as regras de negócio identificadas e seu impacto sobre o sistema
descrito? | --
❑ Há uma estratégia para o design da interface do usuário descrita? | --
❑ A interface do usuário é modularizada para que as mudanças nela não afetarem o resto
do programa? | --
❑ Há uma estratégia de internacionalização / localização descrita? | --
❑ Há uma estratégia coerente de gestão de erros fornecidos? | --
❑ Tem viabilidade técnica de todas as partes do sistema foi estabelecido? | --
❑ Há uma abordagem para overengineering especificado? | --
❑ A arquitetura descreve como códigos reutilizados serão feitos em conformidade
para outros objetivos da arquitectura? | --
❑ A arquitetura foi projetada para acomodar as mudanças prováveis?  | --
❑ A arquitetura aborda todos os requisitos? | --
❑ Há alguma parte da arquitetura pouco especificada ou muito detalhada?  | --
❑ A arquitetura contempla todos os conceitos de forma conjunta? | --
❑ O projeto é independente da máquina e da linguagem que vão ser usadas para implementá-lo? | --
❑ As motivações para todas as principais decisões são previstas pela arquitetura?  | --
❑ Você, como um programador que irá implementar o sistema, está confortável com a arquitetura?  | --

**Checklist de Pré-requisitos do Projeto** | **Resultados**
--------------------------------------------------------------|-----------------
❑ Você identificou o tipo de projeto de software que você está trabalhando e o abordou de forma adequada?  | --
❑ As exigências e os requisitos estão suficientemente bem definidos e estáveis o suficiente para começar a construção?  | --
❑ A arquitetura está suficientemente bem definido para começar a construção? | --
❑ Existem outros riscos únicos para seu projeto em particular que foram abordados, tais que a construção não esteja exposta a mais riscos do que o necessário? | --

**Checklist de Construção** | **Resultados**
--------------------------------|-----------------

❑ Você definiu o quanto projeto será reutilizado e quanto será feito no teclado, enquanto o código está sendo escrito?  | --
❑ Você definiu convenções para nomes, comentários e layout? | --
❑ Você definiu práticas de codificação específicas que estão implicadas pela arquitetura, por exemplo, como as condições de erro serão tratadas, como a segurança será tratados, convenções que será usado para interfaces de classe, que padrões será aplicada ao código reutilizados, quanto a considerar o desempenho enquanto codificação, e assim por diante? | --
❑ Você identificou a sua localização na onda tecnologica e ajustou a sua abordagem a ela ou se limitou escolhendo a tecnologia primeiro?  | --
❑ Você definiu um procedimento de integração, isto é, você já definiu as etapas específicas de um programador deve passar antes de verificar o código?  | --
❑  Programadores trabalharão em pares ou individualmente, ou alguma combinação dos dois?  | --

**Checklist de Garantia de qualidade** | **Resultados**
--------------------------------------------------|---------------
❑ Programadores vão escrever casos de teste para o seu código antes de escrever o código
em si?  | --
❑ Programadores vão escrever testes de unidade para o seu código, independentemente de
eles escrevê-los primeiro ou o último? | --
- [ ] Os programadores irão percorrer o código no depurador antes de dar check-in nos itens? | --
- [ ] Os programadores irão testar a integração do código antes de dar check-in? | --
❑ Os programadores irão ver ou inspecionar o código de outro? | --
❑ Você selecionou uma ferramenta de controle de versão? | --
❑  Você selecionou uma versão de idioma ou compilador? | --
❑  Você selecionou um quadro, como J2EE ou Microsoft .NET ou explicitamente decidiu não usar um framework? | --
❑ Você já decidiu se permitirá o uso de recursos de linguagem fora do padrão? | --
❑  Você identificou e adquiriu outras ferramentas que você estará usando-editor, refatoração
ferramenta, depurador, framework de teste, verificador de sintaxe, e assim por diante? | --

