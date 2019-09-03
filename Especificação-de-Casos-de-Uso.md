| Data | Descrição | Nome |
| ------------- | ------------- |------------- |
| 02/09/2019  | Criação do Documento  | Gabriel de Nadai |

### Banca
[[https://github.com/GabJango/Otaku-Store/blob/master/casos_de_uso/Caso_de_uso_banca.png|alt=Banca]]

### Visitante
[[https://github.com/GabJango/Otaku-Store/blob/master/casos_de_uso/Caso_de_uso_visitante.png|alt=Visitante]]

### Usuário
[[https://github.com/GabJango/Otaku-Store/blob/master/casos_de_uso/Caso_de_uso_usuario.png|alt=Usuario]]

## 1.0 UC01 - Cadastrar-se na Otaku Store

### 1.1 Descrição
Este caso de uso refere-se à criação uma conta pessoal por cada visitante.

### 1.2 Ator Principal
Visitante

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

# 2 UC02 - Visualizar o descobrir
Voltar ao Índice

## 2.1 Descrição
Este caso de uso refere-se ao acesso do filtro descobrir pelo visitante ou usuário.

## 2.2 Ator Principal
 Visitante/usuário

## 2.3 Pré-condições
Possuir o link da aplicação Otaku Store instalada
Conexão estável com a internet
## 2.4 Pós-condições
Visualização da lista sugerida pelo Otaku Store com o filtro descobrir
## 2.5 Fluxo de Eventos
## 2.5.1 Fluxo principal
Visitante acessa o link da Otaku Store
Visitante clica no menu ícone "Descobrir"
Visitante é redirecionado para lista sugerida pelo Otaku Store com o filtro descobrir[FE01]

## 2.5.2 Fluxo de Exceção FE01: Lista sugerida pelo Otaku Store não é mostrada corretamente
Visitante recarrega a página.
Volta para o passo 2 do fluxo principal


` Análise e Projeto de Sistemas 2019/2 - Grupo OtakuStore `
