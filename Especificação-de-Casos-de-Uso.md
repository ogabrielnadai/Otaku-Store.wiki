
# Histórico de Versão

| Data | Descrição | Nome |
| ------------- | ------------- |------------- |
| 03/09/2019  | Criação do Documento  | Gabriel de Nadai |

***

## Indice
* [UC01 - Cadastrar-se na Otaku Store](#1-uc01---cadastrar-se-na-otaku-store)
* [UC02 - Visualizar o descobrir](#2-uc02---visualizar-o-descobrir)
* [UC03 - Visualizar o menu de configurações](#3-uc03---visualizar-o-menu-de-configura%C3%A7%C3%B5es)

## 1. UC01 - Cadastrar-se na Otaku Store
[Voltar ao Índice](#indice)

### 1.1 Descrição
* Este caso de uso refere-se à criação uma conta pessoal por cada visitante.

### 1.2 Ator Principal
* Visitante

### 1.3 Pré-condições
* Possuir o link da aplicação Otaku Store instalada
* Conexão estável com a internet

### 1.4 Pós-condições
* Criação de conta pessoal por conta do visitante no Otaku Store

### 1.5 Fluxo de Eventos
### 1.5.1 Fluxo principal
1. Visitante acessa o aplicativo do Otaku Store
1. Visitante clica no menu ícone "Eu"
1. Visitante clica em "Entrar ou cadastrar"
1. Visitante clica em "Quero me cadastrar"
1. Visitante clica em "Entrar com o Facebook"[FA01] [FA02]
1. Visitante é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é cadastrado no Otaku Store_
1. Visitante realiza login no Facebook
1. Visitante permite o Otaku Store utilizar suas informações do Facebook
1. Visitante é redirecionado para seu perfil

### 1.5.3 Fluxo Alternativo FA02: Entrar com email
1. Visitante preenche os campos: nome, telefone, email e senha. [FE01]
1. Visitante clica em "Criar conta".
1. Visitante recebe mensagem de criação de conta no Otaku Store em seu email.
1. Visitante é redirecionado para o seu perfil.

### 1.5.4 Fluxo de Exceção FE01: Campos preenchidos incorretamente
1. Visitante preenche os campos de forma incorreta
1. O campo é limpo
1. Volta para os passos 1 do [FA01] ou 2 do [FA02].

## 2. UC02 - Visualizar o descobrir
[Voltar ao Índice](#indice)

### 2.1 Descrição
* Este caso de uso refere-se ao acesso do filtro descobrir pelo visitante ou usuário.

### 2.2 Ator Principal
* Visitante/usuário

### 2.3 Pré-condições
* Possuir o link da aplicação Otaku Store instalada
* Conexão estável com a internet

### 2.4 Pós-condições
* Visualização da lista sugerida pelo Otaku Store com o filtro descobrir

### 2.5 Fluxo de Eventos
### 2.5.1 Fluxo principal
1. Visitante acessa o link da Otaku Store
1. Visitante clica no menu ícone "Descobrir"
1. Visitante é redirecionado para lista sugerida pelo Otaku Store com o filtro descobrir[FE01]

### 2.5.2 Fluxo de Exceção FE01: Lista sugerida pelo Otaku Store não é mostrada corretamente
1. Visitante recarrega a página.
1. Volta para o passo 2 do fluxo principal

## 3. UC03 - Visualizar o menu de configurações
[Voltar ao Índice](#indice)

### 3.1 Descrição
* Este caso de uso refere-se ao acesso do menu de configurações pelo visitante ou usuário.

### 3.2 Ator Principal
* Visitante/usuário

### 3.3 Pré-condições
* Possuir o link da aplicação Otaku Store instalada
* Conexão estável com a internet

### 3.4 Pós-condições
* Visualização do menu de configurações pessoais

### 3.5 Fluxo de Eventos
### 3.5.1 Fluxo principal
1. Visitante ou usuário acessa o aplicativo do Otaku Store
1. Visitante ou usuário clica no ícone "Eu"
1. Visitante ou usuário [FE01]
1. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.
1. Menu de configurações é acessado com sucesso

### 3.5.2 Fluxo de Exceção FE01: Menu de configurações não é carregado
1. Visitante recarrega a página.
1. Volta para o passo 2 do fluxo principal

` Análise e Projeto de Sistemas 2019/2 - Grupo OtakuStore `
