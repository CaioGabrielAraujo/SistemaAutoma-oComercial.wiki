# Sumário

1. Introdução
   * 1.1 Estrutura do Documento

2. Descrição do Contexto de Negócio
   * 2.1 Oportunidade de Negócio
   * 2.2 Problemas
   * 2.3 Melhorias no processo

3. Descrição dos envolvidos
   * 3.1 Envolvidos
   * 3.2 Papéis no sistema

4. Perspectiva do produto
   * 4.1 Descrição do produto
   * 4.2 Benefícios do produto

5. Matriz de rastreabilidade

6. Características do produto
   * 6.1 Features
   * 6.2 Requisitos Funcionais
   * 6.3 Requisitos Não Funcionais
   * 6.4 Dependências

________________________________________________________

# 1. Introdução
Este documento tem como objetivo descrever as necessidades em relação ao desenvolvimento do sistema de automação comercial para uma empresa de tecidos. Neste documento também serão evidenciadas todas as principais características e finalidades para o desenvolvimento do sistema, assim como os problemas envolvidos.

## 1.1 Estrutura do Documento

* Introdução: Fornece uma visão geral do conteúdo do documento;

* Descrição do Contexto de Negócio: Descreve o contexto de negócio atual e sua problemática;

* Descrição dos Envolvidos: Descreve os envolvidos no contexto de negócio e da solução proposta;

* Perspectivas do Produto: Resume e organiza os principais benefícios e recursos que o produto oferece; e levadas em consideração durante todo o projeto de construção da solução de softwares;

# 2. Descrição do Contexto de Negócio

## 2.1 Oportunidade de Negócio
Há uma grande oportunidade de expansão do software e aplicação em empresas que necessitam de controle de estoque. Controlando entradas e saídas de estoque de pequenas empresas.

## 2.2 Problemas
|  Tipo       | Descrição |
|    ----------  | -------- |                           
| Problema   | Falta de controle de entrada e saída de mercadorias da empresa, ou quando feita é de uma maneira considerada arcaica. |
|  Impacto   | Movimentação/Controle de mercadorias dentro de uma empresa.|        
|  Solução   | Desenvolvimento de um Software capaz de ter controle de entrada e saída de mercadorias do estoque. |

## 2.3 Melhorias no Processo
O processo adotado por algumas empresas é considerado arcaico. pois o controle de estoque quando feito é em tabelas de papel, ou as vezes nenhuma  forma de controle é adotada. Com a utilização da aplicação  poderá ter um maior controle. Assim como  fazer-se previsão de compras de mercadorias quando necessária.

# 3. Descrição dos envolvidos
## 3.1  Envolvidos

| Nome     | Descrição         | Responsabilidades
| ------------- | ------------- | ---------- | 
| Professor   | Avaliador   |Avaliação do desenvolvimento e produto final . | 
| Alunos de Desenvolvimento de Software  | Desenvolvimento | Desenvolvimento da documentação necessária, elaboração e implementação da aplicação.|  
| Funcionário   | Utilização do sistema | Inserção e retirada de produtos do sistema, quando o mesmo é feito no estoque. | 

## 3.2 Papéis no Sistema
 | Nome     | Descrição         | Responsabilidades
| ------------- | ------------- | ---------- | 
| Funcionário   | Utilização do sistema | Inserção e retirada de produtos do sistema, quando o mesmo é feito no estoque. | 
| Gerente   | Utilização do sistema | Inserção e retirada de produtos do sistema, quando o mesmo é feito no estoque, cadastro de novos funcionários. | 
 

# 4 Perspectiva do Produto
## 4.1 Descrição do Produto
Inventory Control  é um software produzido em JAVA WEB que tem a finalidade de ajudar donos de estabelecimentos comerciais a fazer um controle de estoque para suas empresas. Um produto de fácil uso e com funções necessárias para tal ação.

## 4.2 Benefícios do Produto
Sendo uma bela ajuda para controle de estoque, evitando perdas , compras de mercadorias desnecessárias, controle de quem e quando foi retirado tal objeto do estoque, dificultando assim eventuais "roubos de mercadorias". Facilidade para o dono da empresa, e uma grande economia de tempo em relação a se fazer um inventario a mão, 
trazendo assim uma economia de capital, onde "tempo é dinheiro".

## 5 Matriz de rastreabilidade
Matriz de rastreabilidade serve para documentar os requisitos, sua origem e ainda definir como os requisitos se associam a outros componentes do sistema. No nosso caso, com quais Features elas estão associadas.
Os requisitos serão nomeados de acordo com os identificadores acrescido de um código número crescente de no mínimo dois dígitos.

● Features: 
(código Features) + (código numérico).
Exemplo: FE01.

● User Stories:
(código Features) + (código User Stories)+(código numérico)
Exemplo: F01US01.

# 6 Características do produto

Com o propósito destinado à compreensão do problema e à definição do que será feito, neste tópico são identificadas as características funcionais e não funcionais do sistema. Os requisitos funcionais descrevem as funcionalidades do produto. Já os requisitos não funcionais descrevem as restrições do produto.

## 6.1 Features
|  Identificador       | Feature |
|    ----------  | -------- |                           
|  FE01 |  Gerenciar usuário |
|  FE02 |  Gerenciar produto |
|  FE03 |  Gerenciar venda |
|  FE04 |  Autenticação |

## 6.2 Requisitos Funcionais
|  Identificador       | Descrição |
|    ----------  | -------- |                           
| FE01RF01 |  O sistema deve permitir o cadastro de um funcionário da loja, feito por um administrador  |
| FE02RF02 |  O sistema deve permitir o cadastro das categorias de um produto |
| FE02RF03 |  O sistema deve permitir o cadastro de um produto, especificando sua categoria  |
| FE02RF04 |  O sistema deve permitir a visualização dos produtos, separados por sua categoria |
| FE02RF05 |  O sistema deve permitir uma atualização de um determinado produto|
| FE02RF06 |  O sistema deve permitir a exclusão de um determinado produto  |
| FE01RF07 |  O sistema deve permitir excluir e editar um funcionário.|
| FE02RF08 |  O sistema deve permitir visualizar a movimentação do estoque por cada funcionário. |
| FE04RF09 |  O sistema deve permitir a autenticação do usuário.. |
| FE03RF10 |  O sistema deve permitir que o funcionário efetue uma venda | 


## 6.3 Requisitos Não Funcionais
|  Identificador       | Descrição |
|    ----------  | -------- |                           
|  RNF01 |  É preciso um administrador previamente cadastrado para efetuar cadastro de novos usuários/funcionários.|
|  RNF02 |  É necessário uma conexão de rede com o servidor onde está o Banco de Dados |
|  RNF03 |  Para efetuar o cadastro de algum produto o funcionário/ gerente deve estar logado. |
|  RNF04 |  Para visualização de itens é necessário estar logado, ou como funcionário ou como administrador.|



## 6.4 Dependências

![](http://i.imgur.com/7tDOpe2.png?1)
