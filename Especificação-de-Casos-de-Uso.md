# Histórico de Versão

| Data | Descrição | Nome |
| ------------- | ------------- |------------- |
| 03/09/2019  | Criação do Documento  | Gabriel de Nadai |
| 03/09/2019  | Atualização e adição de dos casos de uso Visitante/restaurante/usuário  | Gabriel de Nadai |

***

## Indice

<!-- - [1 UC01 - Cadastrar-se na Otaku Store](#1-uc01---cadastrar-se-na-otaku-store) -->
- [1 UC01 - Visualizar o descobrir](#1-uc01---visualizar-o-descobrir)
<!-- - [3 UC03 - Visualizar o menu de configurações](#3-uc03---visualizar-o-menu-de-configura%C3%A7%C3%B5es) -->
- [2 UC02 - Buscar Banca ou Mangá](#2-uc02---buscar-banca-ou-mang%C3%A1)
<!-- - [5 UC05 - Configurar outras notificações](#5-uc05---configurar-outras-notifica%C3%A7%C3%B5es) -->
- [3 UC03 - Visualizar avaliações de bancas](#3-uc03---visualizar-avalia%C3%A7%C3%B5es-de-bancas)
<!-- - [7 UC07 - Adicionar um banca aos favoritos](#7-uc07---adicionar-um-banca-aos-favoritos) -->
- [4 UC04 - Trocar endereço](#4-uc04---trocar-endere%C3%A7o)
- [5 UC05 - Adicionar um mangá ao carrinho](#5-uc05---adicionar-um-mang%C3%A1-ao-carrinho)
- [6 UC06 - Realizar Pedido](#6-uc16---realizar-pedido)
<!-- - [11 UC11 - Realizar Pagamento](#11-uc11---realizar-pagamento) -->
<!-- - [12 UC12 - Deslogar da aplicação Otaku Store](#12-uc12---deslogar-da-aplica%C3%A7%C3%A3o-otaku-store) -->
- [7 UC07 - Visualizar histórico de pedidos](#7-uc07---visualizar-hist%C3%B3rico-de-pedidos)
<!-- - [14 UC14 - Efetuar login no Otaku Store](#14-uc14---efetuar-login-no-otaku-store) -->
<!-- - [15 UC15 - Acessar Perfil de Usuário](#15-uc15---acessar-perfil-de-usu%C3%A1rio) -->
- [8 UC08- Visualizar Perfil de banca](#8-uc08---visualizar-perfil-de-banca)
<!-- - [17 UC17 - Acessar Termos de Uso da Otaku Store](#17-uc17---acessar-termos-de-uso-da-otaku-store) -->
- [9 UC09 - Acessar Informações de contato do Otaku Store](#9-u09---acessar-informa%C3%A7%C3%B5es-de-contato-do-otaku-store)
- [10 UC10 - Visualizar lista de bancas](#10-uc10---visualizar-lista-de-bancas)
<!-- - [20 UC20 - Alterar Dados pessoais](#20-uc20---alterar-dados-pessoais) -->
<!-- - [21 UC21 - Inserir CPF/CNPJ](#21-uc21---inserir-cpfcnpj) -->
- [11 UC11 - Visualizar Resumo do pedido](#11-uc11---visualizar-resumo-do-pedido)
- [12 UC12 - Visualizar lista de mangás](#12-uc12---visualizar-lista-de-mang%C3%A1s)

<!-- ## 1 UC01 - Cadastrar-se na Otaku Store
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
1. Volta para os passos 1 do [FA01] ou 2 do [FA02]. -->

## 1 UC01 - Visualizar o descobrir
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

<!-- ## 3 UC03 - Visualizar o menu de configurações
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
1. Volta para o passo 2 do fluxo principal -->

## 2 UC02 - Buscar Banca ou Mangá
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

<!-- ## 5 UC05 - Configurar outras notificações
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
1. Usuário ativa ou desativa as "notificações" -->

## 3 UC03 - Visualizar avaliações de bancas
[Voltar ao Índice](#indice)

### 6.1 Descrição
* Permite que o usuário e/ou visitante possa visualizar todas as avaliações que já foram feitas

### 6.2 Ator Principal
* Usuários e Visitantes

### 6.3 Pré-condições
* Possuir o link da aplicação Otaku Store
* Conexão estável com a internet
* Perfil da banca existir na aplicação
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


<!-- ## 7 UC07 - Adicionar um banca aos favoritos
[Voltar ao Índice](#indice)

### 7.1 Descrição
* Permite que o usuário adicione um banca à sua lista de favoritos.

### 7.2 Ator Principal
* Usuário

### 7.3 Pré-condições
1. Usuário deve iniciar a aplicacão.
1. Usuário deve estar cadastrado no sistema.
1. Usuário deve estar logado no sistema.
1. O Usuário deve estar na página da banca que deseja favoritar.

### 7.4 Pós-condições
* Banca adicionada à lista de favoritos.

### 7.5 Fluxo de Eventos
#### 7.5.1 Fluxo principal
1. O usuário inicia aplicação.
1. O usuário busca o banca desejada.
1. O usuário acessa a página da banca que deseja favoritar.
1. O usuário clica no botão "Favoritar banca", que possui a forma de um coração.
1. A banca é adicionada à lista de favoritos do usuário.

#### 7.5.2 Fluxo Alternativo FA01: Selecionar banca na lista
1. O usuário visualiza a lista de bancas próximas.
1. O usuário acessa a página da banca que deseja favoritar.
1. O usuário clica no botão "Favoritar banca", que possui a forma de um coração.
1. A banca é adicionada à lista de favoritos do usuário. -->

## 4 UC04 - Trocar endereço
[Voltar ao Índice](#indice)

### 8.1 Descrição
* Este caso de uso refere-se à trocar a localização atual do visitante ou usuário.

### 8.2 Ator Principal
* Visitante ou Usuário.

### 8.3 Pré-condições
* Acessar a aplicação Otaku Store.
* Conexão estável com a internet.

### 8.4 Pós-condições
* Sistema respondendo coerentemente com a localização inserida.

### 8.5 Fluxo de Eventos
#### 8.5.1 Fluxo principal
1. Visitante ou usuário acessa a aplicação Otaku Store
1. Visitante ou usuário clica no ícone "TROCAR"
1. Visitante ou usuário seleciona a opção “Usar minha localização”
1. Localização é trocada usando GPS do aparelho

#### 8.5.2 Fluxo Alternativo FA01: Inserir endereço manualmente
1. Visitante ou usuário seleciona a opção "Inserir endereço".
1. Visitante ou usuário coloca seu CEP para ajudar, ou vai diretamente preencher os campos: estado, cidade, endereço, número.
1. Visitante ou usuário seleciona o endereço sugerido pela aplicação.
1. Localização é trocada.

#### 8.5.3 Fluxo Alternativo FA02: Utilizar últimos endereços utilizados
1. Visitante ou usuário seleciona dentre os endereços listados na tabela “Últimos endereços usados”
1. Localização é trocada.


## 5 UC05 - Adicionar um mangá ao carrinho
[Voltar ao Índice](#indice)

### 9.1 Descrição
* Após a escolha do mangá desejado o usuário/visitante envia-o para o carrinho.

### 9.2 Ator Principal
* Usuário/visitante

### 9.3 Pré-condições
* Acessar a aplicação Otaku Store.
* Conexão estável com a internet.

### 9.4 Pós-condições
* Adição dos mangás no carrinho.

### 9.5 Fluxo de Eventos
#### 9.5.1 Fluxo principal
1. Visitante/usuário acessa a aplicação da Otaku Store.
1. Visitante/usuário visualiza a lista de bancas.
1. Visitante/usuário seleciona um banca desejada.
1. Visitante/usuário visualiza a lista dos mangás banca.
1. Visitante/usuário seleciona mangá desejado.
1. Visitante/usuário visualiza o mangá e o valor total.
1. Visitante/usuário seleciona o botão “adicionar ao carrinho”.
1. Visitante/usuário é encaminhado para a página do carrinho.
1. Visitante/usuário visualiza todos os mangás escolhidos.
1. Visitante/usuário visualiza o valor total com a taxa de entrega.

#### 9.5.2 Fluxo Alternativo FA01: Adicionar mais itens ao carrinho
1. Visitante/usuário após já terem escolhido o primeiro mangá, clica no botão “Adicionar mais itens”.
1. Visitante/usuário seleciona outra banca ou mangá.
1. Visitante/usuário visualiza o mangá e o valor total.
1. Visitante/usuário seleciona o botão “adicionar ao carrinho”.
1. Visitante/usuário visualiza todos os mangás escolhidos.
1. Visitante/usuário visualiza o valor total com a taxa de entrega.

#### 9.5.3 Fluxo Alternativo FA02: Altera quantidade dos mangás
1. Visitante/usuário enviar o mangá desejado ao carrinho.
1. Visitante/usuário seleciona o botão de “+”, para adicionar mais um mangá do mesmo, ou clica no botão de “-”, para retirar o mangá.
1. O valor total dos mangás é alterado automaticamente.

## 6 UC06 - Realizar Pedido
[Voltar ao Índice](#indice)

### 10.1 Descrição
* Concluir as etapas de escolha de banca e de mangá, assim como o realizar pagamento.

### 10.2 Ator Principal
* Usuários

### 10.3 Pré-condições
* Usuário estar logado no sistema.
* Adicionar mangá ao carrinho

### 10.4 Pós-condições
* Entrega do mangá pedido realizado pelo entregador.

### 10.5 Fluxo de Eventos
#### 10.5.1 Fluxo principal
1. O usuário seleciona o mangá.
1. O usuário adiciona o mangá ao carrinho.
1. O usuário escolhe a forma de pagamento.
1. O usuário finaliza o pagamento.
1. A aplicação apresenta status do pedido.

#### 10.5.2 Fluxo Alternativo FA01: Adicionar comentário ao pedido
1. O usuário adiciona comentário ao pedido.
1. Voltar para o passo [FP04].

#### 10.5.3 Fluxo de Exceção FE01: banca fechado
1. O usuário escolhe o banca fora do horário de funcionamento.
1. A aplicação avisa ao usuário que a banca está fora do horário de funcionamento.

<!-- ## 11 UC11 - Realizar Pagamento
[Voltar ao Índice](#indice)

### 11.1 Descrição
* O usuário realiza o pagamento dos mangás que estão no carrinho.

### 11.2 Ator Principal
* Usuários

### 11.3 Pré-condições
* Possuir mangá no carrinho.

### 11.4 Pós-condições
* Pagamento ter sido realizado com sucesso.

### 11.5 Fluxo de Eventos
#### 11.5.1 Fluxo principal
1. O usuário escolhe a forma de pagamento.
1. O Usuário insere os dados necessários da forma escolhida para o pagamento.
1. O pagamento é processado.
1. A aplicação informa a aceitação da forma de pagamento.

#### 11.5.2 Fluxo Alternativo FA01: Cancela o pedido
1. O usuário desiste do pagamento do pedido.
1. O usuário remove os pedidos do carrinho.

#### 11.5.3 Fluxo de Exceção FE01: Pagamento não autorizado
1. A aplicação retorna uma mensagem para escolha de outra forma de pagamento
1. O usuário retorna à página anterior para escolha de outra forma de pagamento.

## 12 UC12 - Deslogar da aplicação Otaku Store
[Voltar ao índice](#Índice)

### 12.1 Descrição
*	Esse caso de uso se refere ao encerramento da sessão do usuário na aplicação do Otaku Store.

### 12.2 Ator Principal
* Usuário.

### 12.3 Pré-condições
* Acessar a aplicação Otaku Store.
* Conexão estável com a internet.
* Usuário estar logado no sistema.

### 12.4 Pós-condições
* Usuário possui sua sessão encerrada na aplicação.

### 12.5 Fluxo de Eventos
#### 12.5.1 Fluxo Principal
1. Usuário acessa o menu de configurações, clicando em sua foto ou avatar.
1. Usuário seleciona a aba "configurações".
1. Usuário clica em "sair".
1. A aplicação redireciona o usuário para o menu de configurações com a sessão encerrada.

#### 12.5.2 Fluxo Alternativo [FA01] - Cancelar o encerramento de sessão
1. Usuário desiste de encerrar a sessão.
1. Usuário continua logado na aplicação.

#### 12.5.2 Fluxo de Exceção [FE01] - Falta de conexão com internet
1. A aplicação retorna uma mensagem de erro.
1. Usuário tem sua sessão encerrada pela aplicação. -->

## 7 UC07 - Visualizar histórico de pedidos
[Voltar ao Índice](#indice)

### 13.1 Descrição
* Esse caso de uso se refere ao encerramento da sessão do usuário na aplicação do Otaku Store.

### 13.2 Ator Principal
* Usuário.

### 13.3 Pré-condições
* Acessar a aplicação Otaku Store.
* Conexão estável com a internet.
* Usuário estar logado no sistema.

### 13.4 Pós-condições
* Usuário possui sua sessão encerrada na aplicação.

### 13.5 Fluxo de Eventos
#### 13.5.1 Fluxo Principal
1. Usuário acessa o menu de configurações, clicando em sua foto ou avatar.
1. Usuário seleciona a aba "pedidos".
1. A aplicação redireciona o usuário para uma página com todos os seus pedidos.

#### 13.5.2 Fluxo Alternativo [FA01] - Usuário não possui nenhum pedido realizado
1. Usuário acessa o histórico de pedidos.
1. A aplicação envia mensagem informando que o usuário não possui pedidos.


<!-- ## 14 UC14 - Efetuar login no Otaku Store
[Voltar ao Índice](#indice)

### 14.1 Descrição
* Este caso de uso trata do acesso do usuário à sua conta pessoal, criada por ele por meio do cadastro.

### 14.2 Ator Principal
* Usuário

### 14.3 Pré-condições
* Acessar a aplicação Otaku Store.
* Conexão estável com a internet.

### 14.4 Pós-condições
* Acesso do usuário à sua conta pessoal no Otaku Store.

### 14.5 Fluxo de Eventos
#### 14.5.1 Fluxo Principal
1. Usuário acessa a aplicacão Otaku Store.
1. Usuário acessa aba de “Perfil”.
1. Usuário clica em "Entrar ou cadastrar".
1. Usuário clica em "Entrar com o Facebook".
1. Usuário é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é logado no Otaku Store_.
1. Usuário realiza login no Facebook.
1. Usuário permite a Otaku Store utilizar suas informações do Facebook.
1. Usuário é redirecionado para seu perfil.

#### 14.5.2 Fluxo Alternativo [FA01] - Entrar com número de celular
1. Usuário clica no botão "Entrar com o Número do Celular".
1. Usuário é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.
1. Usuário recebe uma sms no número de celular informado com um código de login.
1. Usuário é redirecionado para uma aba no Otaku Store para inserir o código recebido.
1. Usuário é redirecionado para o seu perfil.

#### 14.5.3 Fluxo Alternativo [FA02] - Entrar com email
1. Visitante preenche os campos: email e senha.
1. Visitante clica em “Login”.
1. Visitante é redirecionado para o seu perfil.

#### 14.5.4 Fluxo de Exceção [FE01] - Email não cadastrado
1. O sistema mostra mensagem de email/senha incorretos.
Os campos são limpos.
1. Volta para o passo 1 do FA02.

#### 14.5.5 Fluxo de Exceção [FE02] - Senha incorreta
1. O sistema mostra mensagem de email/senha incorretos.
1. Os campos são limpos.
1. Volta para o passo 1 do FA02.

## 15 UC15 - Acessar Perfil de Usuário
[Voltar ao Índice](#indice)

### 15.1 Descrição
* Este caso de uso destina-se à visualização e edição de dados pessoais pelo usuário.

### 15.2 Ator Principal
* Usuário

### 15.3 Pré-condições
* Acessar a aplicação Otaku Store.
* Conexão estável com a internet.

### 15.4 Pós-condições
* Dados pessoais são visualizados e alterados.

### 15.5 Fluxo de Eventos
#### 15.5.1 Fluxo Principal
1. Usuário acessa a aplicacão Otaku Store.
1. Usuário acessa aba de “Perfil”.
1. Usuário visualiza suas informações.

#### 15.5.2 Fluxo Alternativo FA01: Editar dados pessoais
1. Usuário acessa as configurações.
1. Usuário edita dados pessoais.
1. Sistema altera dados pessoais do usuário.

#### 15.5.3 Fluxo Alternativo FA02: Editar dados pessoais
1. Usuário visualiza o histórico da avaliações feitas por ele.

#### 15.5.4 Fluxo de Exceção [FE01] - Dados inseridos de forma incorreta
1. O sistema mostra mensagem de dados incorretos.
1. Os campos são limpos.
1. Volta para o passo 1 do fluxo principal. -->

## 8 UC08- Visualizar Perfil de banca
[Voltar ao Índice](#indice)

### 16.1 Descrição
* Visualização da lista de mangás da banca escolhida.

### 16.2 Ator Principal
* Usuários/Visitantes

### 16.3 Pré-condições
* bancas nas proximidades terem sido listadas

### 16.4 Pós-condições
* Perfil de banca ser acessado.
* lista de mangás ser apresentado na tela.

### 16.5 Fluxo de Eventos
#### 16.5.1 Fluxo principal
1. O usuário/visitante abre a aplicação.
1. O Usuário/visitante visualiza lista de bancas.
1. O Usuário/visitante seleciona um banca.
1. Perfil de banca é acessado.
1. Lista dos mangás é mostrada na tela.

#### 16.5.2 Fluxo Alternativo FA01: Visualizar avaliações
1. Usuário/visitante seleciona aba de avaliações da banca.

#### 16.5.3 Fluxo Alternativo FA02: Visualizar Informações
1. Usuário/visitante seleciona aba de informações da banca.

#### 16.5.4 Fluxo de Exceção FE01: Erro na apresentação do Perfil das bancas
1. A aplicação retorna uma mensagem de erro.
1. Usuário/visitante retorna para a lista de bancas.
1. Voltar para passo [FP03].

<!-- ## 17 UC17 - Acessar Termos de Uso da Otaku Store
[Voltar ao Índice](#indice)

### 17.1 Descrição
* A aplicação deve disponibilizar as informações de termos e condições da aplicação.

### 17.2 Ator Principal
* Usuários/Visitantes

### 17.3 Pré-condições
* Acesso à internet

### 17.4 Pós-condições
* Termos e condições mostrado na tela

### 17.5 Fluxo de Eventos
#### 17.5.1 Fluxo principal
1. O usuário/visitante abre a aplicação.
1. O Usuário/visitante acessa as configurações.
1. O Usuário/visitante seleciona a opção "termos de uso"[FA01].
1. Termos e condições são exibidas na tela.

#### 17.5.2 Fluxo Alternativo FA01: Acessar outras opções.
1. Usuário/visitante seleciona seleciona outra opção nas
 configurações.

#### 17.5.3 Fluxo de Exceção FE01: Acesso aos termos de uso sem internet.
1. A aplicação retorna uma mensagem de erro.
1. Usuário/visitante retorna para as configurações -->

## 9 UC09 - Acessar Informações de contato do Otaku Store
[Voltar ao Índice](#indice)

### 18.1 Descrição
* A aplicação deve disponibilizar acesso para contato com o Otaku Store.

### 18.2 Ator Principal
* Usuários/Visitantes

### 18.3 Pré-condições
* Acesso à internet
* e-mail válido
* Número de telefone

### 18.4 Pós-condições
* Solicitação enviada com sucesso

### 18.5 Fluxo de Eventos
#### 18.5.1 Fluxo principal
1. O usuário/visitante abre a aplicação.
1. O Usuário/visitante acessa as configurações.
1. O Usuário/visitante seleciona a opção "Fale conosco"[FA01].
1. O Usuário/visitante seleciona se o assunto é sobre o cliente ou Bancas.
1. O Usuário/visitante seleciona para enviar uma nova solicitação[FA02].
1. O Usuário/visitante insere seus dados junto com sua solicitação para o Otaku Store.

#### 18.5.2 Fluxo Alternativo FA01: Acessar outras opções.
1. Usuário/visitante seleciona seleciona outra opção nas
 configurações.

#### 18.5.3 Fluxo Alternativo FA02: Acessar dúvidas com respostas pré definidas.
1. Usuário/visitante seleciona seleciona dúvidas mais comuns com respostas já definidas.

#### 18.5.3 Fluxo de Exceção FE01: Acesso aos termos de uso sem internet.
1. A aplicação retorna uma mensagem de erro.
1. Usuário/visitante retorna para as configurações.

## 10 UC10 - Visualizar lista de bancas
[Voltar ao Índice](#indice)

### 19.1 Descrição
* A aplicação deve disponibilizar uma lista de Bancas disponíveis, informando se esse está aberto.

### 19.2 Ator Principal
* Usuários/Visitantes.

### 19.3 Pré-condições
* Acesso à internet.

### 19.4 Pós-condições
* Lista de bancas é visualizada com sucesso.

### 19.5 Fluxo de Eventos
#### 19.5.1 Fluxo principal
1. O usuário/visitante abre a aplicação.
1. O usuário/visitante abre a lista de bancas.
1. Lista de bancas é visualizada, com diferenciação de bancas abertas e fechadas.

#### 19.5.3 Fluxo de Exceção FE01: Acesso a lista sem internet
1. A aplicação retorna uma mensagem de erro.
1. Usuário/visitante se mantém no menu inicial da aplicação.

<!-- ## 20 UC20 - Alterar Dados pessoais
[Voltar ao Índice](#indice)

### 20.1 Descrição
* A aplicação oferece a possibilidade de o usuário poder alterar seus dados cadastrais.

### 20.2 Ator Principal
* Usuários

### 20.3 Pré-condições
* Acesso à internet
* Cadastro na aplicação

### 20.4 Pós-condições
* Dados cadastrais alterados com sucesso

### 20.5 Fluxo de Eventos
#### 20.5.1 Fluxo principal
1. O usuário abre a aplicação.
1. O usuário faz login na aplicação.[FE01]
1. O usuário acessa as configurações.
1. O usuário acessa "editar dados".
1. O usuário altera seus dados cadastrados.

#### 20.5.2 Fluxo de Exceção FE01: Usuário não possui cadastro.
1. A aplicação retorna uma mensagem de erro.
1. A aplicação retorna a página anterior.

## 21 UC21 - Inserir CPF/CNPJ
[Voltar ao Índice](#indice)

### 21.1 Descrição
* a aplicação deve disponibilizar a opção de inserir o CPF/CNPJ do usuário.

### 21.2 Ator Principal
* Usuários

### 21.3 Pré-condições
* Acesso à internet
* Possuir cadastro na aplicação
* possuir CPF/CNPJ

### 21.4 Pós-condições
* CPF/CNPJ inserido na nota fiscal do pedido

### 21.5 Fluxo de Eventos
#### 21.5.1 Fluxo principal
1. O usuário abre a aplicação.
1. O usuário faz login na aplicação.
1. O usuário seleciona o pedido desejado.
1. a aplicação exibe o resumo do pedido.
1. O usuário seleciona a opção de escolha de pagamento.
1. O usuário insere o seu CPF/CNPJ no campo devido.[FA01][FE01]

#### 21.5.2 Fluxo Alternativo FA01: cancelar.
1. Usuário seleciona a opção de cancelar a inserção do dado.
1. A aplicação retorna a página de pagamento

#### 21.5.3 Fluxo de Exceção FE01: CPF/CNPJ inválidos.
1. A aplicação retorna uma mensagem informando CPF/CNPJ inaválido.
1. Usuário retorna a página de pagamento. -->

## 11 UC11 - Visualizar Resumo do pedido
[Voltar ao Índice](#indice)

### 22.1 Descrição
* a aplicação informa no carrinho o resumo do pedido que o usuário está fazendo.

### 22.2 Ator Principal
* Usuário/visitante

### 22.3 Pré-condições
* Acesso à internet
* Ter escolhido os mangás

### 22.4 Pós-condições
* Resumo do pedido mostrado na tela

### 22.5 Fluxo de Eventos
#### 22.5.1 Fluxo principal
1. O usuário/visitante abre a aplicação.
1. O usuário/visitante seleciona o banca.
1. O usuário/visitante seleciona os mangás da banca.
1. Os mangás escolhidos são colocados no carrinho.
1. O usuário/visitante seleciona o carrinho.
1. A aplicação exibe o resumo do pedido.[FA01][FA02]

#### 22.5.2 Fluxo Alternativo FA01: Adicionar mais itens.
1. O usuário/visitante seleciona a opção de adicionar mais itens ao carrinho.
1. a aplicação retorna a página de mangás da banca escolhida.

#### 22.5.3 Fluxo Alternativo FA02: Aumentar/diminui a quantidade do pedido.
1. Usuário/visitante seleciona o ícone para aumentar ou diminuir a quantidade do pedido.
1. O quantidade do pedido é alterado.
1. O preço do pedido é alterado.

## 12 UC12 - Visualizar lista de mangás
[Voltar ao Índice](#indice)

### 23.1 Descrição
* A aplicação deve exibir a lista de todos os mangás das bancas cadastradas.

### 23.2 Ator Principal
* Usuários/visitante

### 23.3 Pré-condições
* Acesso à internet

### 23.4 Pós-condições
* Lista com todos os mangás da banca selecionado.

### 23.5 Fluxo de Eventos
#### 23.5.1 Fluxo principal
1. O usuário/visitante abre a aplicação.
1. O usuário/visitante seleciona o banca.
1. A aplicação exibe a lista dos mangás da banca.[FA01][FA02]

#### 23.5.2 Fluxo Alternativo FA01: Aba avaliações.
1. Usuário/visitante seleciona a aba de Avaliações da banca.
1. A aplicação exibe uma lista com as avaliações feitas pelos os usuários da banca

#### 23.5.3 Fluxo Alternativo FA02: Aba informações.
1. O usuário seleciona a aba informações.
1. A aplicação exibe informações das bancas inseridas pela própria banca.

` Análise e Projeto de Sistemas 2019/2 - Grupo OtakuStore `
