
# Gerência de Requisitos

## 1	Motivação e Propósito do Sistema 
A Moulin Surf School é uma escola de surf que possui uma cantina, atualmente não existe um controle automatizado do fluxo de caixa, provocando lacunas nas informações de entrada de caixa. O cliente deseja um sistema que auxilie no controle do fluxo de caixa e que fornece estatísticas das vendas efetuadas.

## 2	Personas
descrever os personas de tal forma que descreva as necessidades do usuário pelo sistema.

## 3	Minimundo 
A Moulin surf school deseja uma sistema de informação para gerenciar a cantina da escola. 
O sistema deve permitir que o vendedor cadastre, visualize, altere e remova os produtos do banco de dados. Os produtos vendidos são divididos em categorias como: bebidas, lanches e gelados. Sobre os produtos deseja-se saber: preço de custo, preço de venda, fornecedor e categoria. Cada alimento tem seu próprio preço. A escola deseja registrar o fluxo de caixa da cantina. Sobre a venda deseja-se saber: vendedor, produtos, preço total, data e horário.  O sistema deve apresentar relatório de venda de produtos com valor, descrição dos produtos, data e nome do vendedor. 

## 4	Requisitos de Usuários
### 4.1	Requisitos Funcionais (Histórias de Usuário)

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | Eu, como vendedor, quero fazer o controle de vendas pelo celular para que eu tenha maior mobilidade.  | Should | 2 |
| RF02 | Eu, como administrador, desejo saber o fluxo de caixa de determinado período | Must | 3 |
| RF04 | Eu, como administrador, desejo ter acesso à relatórios sobre produtos mais vendidos | Must |  |
| RF03 | Eu, como vendedor, desejo um sistema que calcule o preço total da venda e o troco do cliente para maior agilidade na venda. | Must |  | 

### 4.2	Requisitos Não Funcionais

| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | Deve ser possível utilizar o sistema mesmo sem conexão com a internet | Must |  Acessibilidade | Funcionalidade |
| RNF02 |A entrada de dados para efetuar o cadastro de um produto deverá ser realizada em no máximo 30 segundos | Should | Facilidade de Operação | Funcionalidade |
| RNF03 |O tempo de resposta de cadastro deve ser de no máximo de 3 segundos | Should | Eficiência de Tempo | Funcionalidade |
| RNF04 | O sistema deve registrar o nome do vendedor em cada venda | Must| Não Repúdio| Funcionalidade |
| RNF05 | O sistema deve apresentar o valor total da venda em no máximo 0,5 segundos | Should | Eficincia de Tempo | Funcionalidade |
| RNF06 | O sistema deve ser capaz de armazenar o histórico dos preços dos produtos | Must | Não Repúdio| Funcionalidade |
| RNF07 |O sistema deve ser capaz de operar em múltiplas plataformas (Android, Windows) | Should | Adaptabilidade | Funcionalidade |
| RNF08 | O sistema deve controlar o acesso às funcionalidades. Funcionalidades de atendimento a clientes devem ser restritas a vendedores. Funcionalidades de controle de caixa devem ser restritas a administradores.  | Must | Segurança de Acesso | Sistema|

### 4.3	Regras de Negócio

| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | Uma reserva expira quando passadas mais do que 24h de sua comunicação para o cliente. | Must |
| RN02 | Clientes em atraso não podem efetuar nem locações nem reservas. | Should |
