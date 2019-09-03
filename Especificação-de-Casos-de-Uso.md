# Histórico de Versão

| Data | Descrição | Nome |
| ------------- | ------------- |------------- |
| 03/09/2019  | Criação do Documento  | Gabriel de Nadai |

***

## Indice

<!-- toc -->

## 1 UC01 - Cadastrar-se na Otaku Store
[Voltar ao Índice](#indice)

### 1.1 Descrição
* Este caso de uso refere-se à criação uma conta pessoal por cada visitante.

### 1.2 Ator Principal
* Visitante

### 1.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet

### 1.4 Pós-condições
* Criação de conta pessoal por conta do visitante no Otaku Store

### 1.5 Fluxo de Eventos
#### 1.5.1 Fluxo principal
1. Visitante acessa a aplicação Otaku Store
1. Visitante clica no menu ícone "Eu"
1. Visitante clica em "Entrar ou cadastrar"
1. Visitante clica em "Quero me cadastrar"
1. Visitante clica em "Entrar com o Facebook"[FA01] [FA02]
1. Visitante é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é cadastrado na Otaku Store_
1. Visitante realiza login no Facebook
1. Visitante permite o Otaku Store utilizar suas informações do Facebook
1. Visitante é redirecionado para seu perfil

#### 1.5.3 Fluxo Alternativo FA02: Entrar com email
1. Visitante preenche os campos: nome, telefone, email e senha. [FE01]
1. Visitante clica em "Criar conta".
1. Visitante recebe mensagem de criação de conta no Otaku Store em seu email.
1. Visitante é redirecionado para o seu perfil.

#### 1.5.4 Fluxo de Exceção FE01: Campos preenchidos incorretamente
1. Visitante preenche os campos de forma incorreta
1. O campo é limpo
1. Volta para os passos 1 do [FA01] ou 2 do [FA02].

## 2 UC02 - Visualizar o descobrir
[Voltar ao Índice](#indice)

### 2.1 Descrição
* Este caso de uso refere-se ao acesso do filtro descobrir pelo visitante ou usuário.

### 2.2 Ator Principal
* Visitante/usuário

### 2.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet

### 2.4 Pós-condições
* Visualização da lista sugerida pelo Otaku Store com o filtro descobrir

### 2.5 Fluxo de Eventos
#### 2.5.1 Fluxo principal
1. Visitante acessa a aplicação Otaku Store
1. Visitante clica no menu ícone "Descobrir"
1. Visitante é redirecionado para lista sugerida pelo Otaku Store com o filtro descobrir[FE01]

#### 2.5.2 Fluxo de Exceção FE01: Lista sugerida pelo Otaku Store não é mostrada corretamente
1. Visitante recarrega a aplicação.
1. Volta para o passo 2 do fluxo principal

## 3 UC03 - Visualizar o menu de configurações
[Voltar ao Índice](#indice)

### 3.1 Descrição
* Este caso de uso refere-se ao acesso do menu de configurações pelo visitante ou usuário.

### 3.2 Ator Principal
* Visitante/usuário

### 3.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet

### 3.4 Pós-condições
* Visualização do menu de configurações pessoais

### 3.5 Fluxo de Eventos
#### 3.5.1 Fluxo principal
1. Visitante ou usuário acessa a aplicação Otaku Store
1. Visitante ou usuário clica no ícone "Eu"
1. Visitante ou usuário [FE01]
1. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.
1. Menu de configurações é acessado com sucesso

#### 3.5.2 Fluxo de Exceção FE01: Menu de configurações não é carregado
1. Visitante recarrega a aplicação
1. Volta para o passo 2 do fluxo principal

## 4 UC04 - Buscar Banca ou Mangá
[Voltar ao Índice](#indice)

### 4.1 Descrição
* Este caso de uso refere-se a busca de Banca ou mangá pelo visitante ou usuário.

### 4.2 Ator Principal
* Visitante/usuário

### 4.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet

### 4.4 Pós-condições:
* Visualização das bancas ou mangás pesquisados
* Fluxo de Eventos

### 4.5.1 Fluxo principal
1. Visitante ou usuário acessa a aplicação Otaku Store
1. Visitante ou usuário acessa o campo de pesquisa
1. Visitante ou usuário insere palavras-chave de sua pesquisa[FA01]
1. Visitante ou usuário visualiza a Banca ou mangá resultante ou da pesquisa[FE01]

#### 4.5.2 Fluxo de Exceção FE01: Banca ou mangá não existente
1. Visitante ou usuário recebe mensagem da inexistência da banca ou mangá.
1. Volta para o passo 2 do fluxo principal

#### 4.5.3 Fluxo Alternativo FA01: O visitante ou usuário desiste da pesquisa
1. Visitante ou usuário não confirma a pesquisa de banca ou mangá.
1. A banca ou mangá não é pesquisado

## 5 UC05 - Configurar outras notificações
[Voltar ao Índice](#indice)

### 5.1 Descrição
* Este caso de uso refere-se a configuração de outra notificação pelo usuário.

### 5.2 Ator Principal
* usuário

### 5.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet
* Possuir conta no Otaku Store

### 5.4 Pós-condições
* Configurações de outras notificações por parte do usuário

### 5.5 Fluxo de Eventos
#### 5.5.1 Fluxo principal
1. Visitante ou usuário acessa a aplicação Otaku Store
1. Visitante ou usuário clica no ícone "Eu"
1. Visitante ou usuário [FE01]
1. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.
1. Usuário clica em "notificações"
1. Usuário ativa ou desativa as "notificações"

## 6 UC06 - Visualizar avaliações de bancas
[Voltar ao Índice](#indice)

### 6.1 Descrição
* Permite que o usuário e/ou visitante possa visualizar todas as avaliações que já foram feitas

### 6.2 Ator Principal
* Usuários e Visitantes

### 6.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet
* Perfil da banca existir no aplicativo
* Usuário ou visitante ter visualizado perfil da banca

### 6.4 Pós-condições
* Avaliações da banca são mostradas na tela

### 6.5 Fluxo de Eventos
#### 6.5.1 Fluxo principal
1. O Usuário e/ou visitante abre a aplicação
1. O Usuário e/ou visitante seleciona a banca
1. O Usuário e/ou visitante acessa a aba de avaliações da banca
1. As avaliações feitas são mostradas para o usuário e/ou visitante

#### 6.5.2 Fluxo Alternativo FA01: Acessar Carrinho
1. O usuário e/ou visitante clica no ícone do carrinho.
1. O usuário e/ou visitante sai da página com avaliações.

#### 6.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
1. O usuário e/ou visitante clica no ícone para voltar à página anterior.
1. O usuário e/ou visitante retorna a página com a lista de bancas.

## 7 UC07 - Sugerir restaurante (via configurações do perfil)
[Voltar ao Índice](#indice)

### 7.1 Descrição
* Permite que o usuário possa sugerir novas  bancas pré-selecionados pelo aplicativo por meio de votação ou sugerindo uma nova banca não citada pelo aplicativo

### 7.2 Ator Principal
* Usuários

### 7.3 Pré-condições
* Usuário estar logado no sistema.
* O Usuário deve entrar na aba do perfil.
* O Usuário deve entrar nas de configurações.

### 7.4 Pós-condições
* O aplicativo retorna uma mensagem de confirmação da sugestão

### 7.5 Fluxo de Eventos
#### 7.5.1 Fluxo principal
1. O usuário acessa a página de perfil.
1. O usuário acessa as configurações.
1. O usuário clica em sugerir bancas.
1. O usuário vota em uma banca sugerida pelo aplicativo.
1. O usuário sugere uma nova banca informando email, nome do estabelecimento e contato

#### 7.5.2 Fluxo Alternativo FA01: Busca restaurante
1. O usuário busca uma banca para votar.
1. O usuário vota na banca buscada.

#### 7.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
1. O usuário clica no ícone para voltar à página anterior.
1. O usuário retorna a página de configurações..

` Análise e Projeto de Sistemas 2019/2 - Grupo OtakuStore `
