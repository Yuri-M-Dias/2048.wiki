Documento de Arquitetura - 2048
============================
1.Introdução
------------------
### 1.1 Definições, Acrônimos e Abreviações
**Padrões de Projeto** – Padrões a nível de componentes, utilizados para solucionar problemas recorrentes de design detalhado de software.
**Protótipos** - JavaScript não é uma linguagem orientada a objetos, utilizando de protótipos no lugar, que dão uma funcionalidade extremamente semelhante a uma abordagem orientada a objetos normal.

2.Metas e Restrições da Arquitetura
-----------------------------------------
Para implementação do software, é necessário um servidor web rodando e de um navegador web atualizado, com capacidades
Está previsto o uso do sistema para os navegadores **Mozilla firefox**, **Google chrome** e **Opera**, utilizando o protocolo HTTP e a porta padrão 80.
Tem-se os seguintes requisitos não funcionais e concerns:
* **Usabilidade**: Bom uso de Affordances e interface minimalista);
* **Performance**: O sistema não deve travar ou fechar com frequência; tempo de resposta máximo de 0,1 segundo;
* **Manutenibilidade**: Documentação fácil de ser entendida do código-fonte.

3.Visão de Casos de Uso
---------------------------
A visão de casos de uso se encontra representada em um Diagrama de Casos de Uso, disponivel para visualização no link a seguir.
[Diagrama de Casos de Uso](https://github.com/Yuri-M-Dias/2048/blob/master/diagrams/Casos%20de%20Uso%202048.png)

4.Visão Lógica e de Implementação 
-------------------------------------
Para a implementação, utilizamos de uma divisão básica em arquivos, que também podem ser definidos por funções/protótipos, com simples dependências entre eles. A lógica do que cada função deve fazer está separada dentro da própria função utilizando de protótipos, e utilizando de função parecidas como objetos para fazer operações em função que ele depende.
A visão lógica da arquitetura se encontra representada em um diagrama de relacionamentos. Porém, é necessário ressaltar que em JavaScript não utiliza de uma orientação a objetos rígida como em linguagens Orientadas a Objetos, sendo que no JavaScript temos os “prototypes”, que permitem utilizar de funções para simular uma orientação a objetos. A visualização está disposta no link a seguir:
[Diagrama de Relacionamentos](https://github.com/Yuri-M-Dias/2048/blob/master/diagrams/Diagrama%20de%20Relacionamentos%20-%202048.png)


5.Qualidade e Padrões
--------------------------
Seguiremos o padrão original, utilizando de CamelCase para cada variável/classe/protótipo que seja utilizado em outros lugares, e a notação de “_” para separar o nome dos arquivos utilizados. O restante dessas informações está no [Documento de Convenção de Nomes](https://github.com/Yuri-M-Dias/2048/wiki/Conven%C3%A7%C3%A3o-de-Nomes).

