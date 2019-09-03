# Histórico de Versão

| Data | Descrição | Nome |
| ------------- | ------------- |------------- |
| 02/09/2019  | Criação do Documento  | Gabriel de Nadai |

***


### Índice

* [Requisitos funcionais e não funcionais](#requisitos-funcionais-e-n%C3%A3o-funcionais)
* [Projeto de Software](#projeto-de-software)
* [Objetivos do projeto](#objetivos-do-projeto)
* [Princípios de Projeto](#princ%C3%ADpios-de-projeto)
* [Conceitos de projeto](#conceitos-de-projeto)
* [Metodologias de projeto](#metodologias-de-projeto)
* [Princípios de projetos](#princ%C3%ADpios-de-projetos)

# Visão geral - Análise e Projeto de Sistemas

Análise e projetos de sistemas fazem parte da engenharia de software. Ambas são disciplinas de modelagem, a análise antecede o projeto e  deve certificar que conhece os requisitos funcionais e não funcionais do sistema.

## Requisitos funcionais e não funcionais
Requisitos funcionais especificam as funcionalidades e serviços do sistemas. Ex.: Cadastrar um cliente, pesquisar um produto pelo nome,

Requisitos não funcionais (atributos de qualidade) especificam as propriedades e restrições do sistema, precisa ser realizado para que o software atenda seu propósito. Os requisitos não funcionais podem ser mais críticos que os requisitos funcionais. Ex.: Compatibilidade com outras verões do sistema, O sistema deverá suportar uma carga máxima de 1000 usuários simultâneos, Apenas usuários com privilégio x poderão realizar operações y.

## Projeto de Software
Segundo Pressman, projeto é a representação significativa de alguma coisa que será construída.

O projeto de software é o artefato que faz a conexão entre o mundo real e o mundo da máquina. No mundo real temos problemas que serão solucionados desenvolvendo software.

A etapa do projeto de software sucede a fase de análise e tem um impacto muito grande na operação e manutenção do software que às vezes passam despercebidos, podendo ser beneficiadas ou prejudicadas pelo condução do projeto.

A operação de software envolve toda infraestrutura necessária para o software estar sempre disponível e em execução. O analista é responsável pelos requisitos dos clientes, o projetista tem que garantir que os requisitos sejam implementado de forma correta, completa e todos aceitos pelo cliente.

## Objetivos do projeto
* Definir um modelo implementável que atenda os requisitos especificados
* Garantir que os requisitos sejam satisfeitos
* Modelo de Análise x Modelo de Projeto
* Descreve o problema x Descreve a solução
* Conceitual x Físico
* Suporta diversos projetos x especifica uma implementação
* Pouco forma, pouco detalhado x muito forma, muito detalhado
* Atividades mais importantes do projeto
* Projeto da arquitetura do sistema: permite fazer decomposição do sistema em componentes, em partes menores e a definição da interface entre eles;
* Projeto das interfaces do sistema: interface com usuário e outros sistemas
* Projeto detalhado comportamental: definir o comportamento do sistema projetando cada um de seus objetos e suas interações. Também a elaboração da persistência dos dados;
* Documentação do projeto
* Avaliação do projeto
* Considerar a qualidade do projeto é muito importante. Ao avaliar o projeto estamos verificando se o projeto satisfaz os requisitos do cliente. É importante verificar se os requisitos foram considerados, como o projeto atende e satisfaz cada um deles. Cabe a avaliação do projeto também determinar se o projeto pode ser entendido por quem implementa e realiza os testes do sistema.

## Princípios de Projeto
É sempre melhor utilizar padrões do que reinventar a roda, pois apresentam ótimas soluções aos problemas que sempre aparecem para o engenheiro de software.

Temos certeza que o software vai mudar e evoluir, o projeto precisa ser estruturado para adaptar mudanças.

## Conceitos de projeto
### Abstração
Permite concentrar o problema generalizado sem considerar detalhes. Cada passo no processo de desenvolvimento é um refinamento que vai acrescentando mais detalhes até chegar no nível de código.

### Refinamento
Conceito complementar a Abstração, é a elaboração em maior detalhes.

### Modularização
Sistemas divididos em partes (componentes), permite um sistema complexo possa ser compreendido.

### Ocultação de informações
cada modulo deve conter decisões de projetos e ocultadas dos outros módulos que farão uso. Os módulos comunicam entre si par obter as informações necessárias.

## Metodologias de projeto
Cada uma das metodologias adotam um conceito e cada uma possuem uma característica diferente para o projeto.

Existem projetos derivados a partir das responsabilidades, a partir dos conceitos de domínio, a partir dos contratos, derivados a partir dos problemas e derivados a partir dos testes.

Responsability-driven design
* Domain-driven design
* Design by contract
* Problem-oriented software engineering
* Test-driven development

## Princípios de projetos
As características que devem ser evitadas nos projetos são:

* Rididez – Indica que o projeto é difícil de mudar, ou seja, muito acoplado, cada mudança afeta muitas partes do sistema.
* Fragilidade – Quando uma mudança é feita, ouras partes do sistema não relacionadas, param de funcionar
* Imobilidade – A Reutilização de parte do projeto torna-se difícil em outra aplicação ou contexto.
* Viscosidade – Fazer coisas corretas é mais difícil do que coisas erradas
* Complexabilidade desnecessária – O sistema contém uma instrutora que não acrescenta valor
* Repetição desnecessário – O sistema possui repetições que não podem ser unificadas em uma única abstração
* Opacidade – A intenção do projeto é difícil de ler e intender


### UML (Unified Modeling Language)
Nas etapas de análise e projeto são produzidos comumente os seguintes diagramas:

* Etapa de Análise
* Diagrama de Casos de Uso
* Fluxo de Caso de Uso
* Diagrama de Classes
* Etapa Análise, Projeto
* Diagrama de Sequência de Sistema
* Etapa de Projeto
* Diagrama de Sequência Detalhado (Projeto comportamental detalhado)
* Diagrama de Componentes (Projeto Arquitetural)
* Diagrama de Implantação (Projeto Arquitetural)


Fonte:
> http://www.dsc.ufcg.edu.br/~jacques/cursos/proj/gerenciadesenv/naofuncionais.htm
Wilson de Pádua Paula Filho Engenharia de Software: Fundamentos, Métodos e Padrões. Rio de Janeiro: LTC,   2003. Segunda Edição

` Análise e Projeto de Sistemas 2019/2 - Grupo OtakuStore `
