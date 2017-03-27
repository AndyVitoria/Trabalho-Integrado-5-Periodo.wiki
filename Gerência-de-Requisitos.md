
# Gerência de Requisitos

## 1	Motivação e Propósito do Sistema  
Com sede em Jacaraípe na praia do Solemar a escola Moulin Surf School foi fundada em março de 2006 pelo recém formado professor de educação física Juliano Moulin, irmão do surfista profissional Leandro Moulin. A escola trabalha a prática do surf com pessoas de todas a idades.
Essa escola conta com uma cantina e uma loja, que atualmente não possuem um controle automatizado do fluxo de caixa, provocando lacunas nas informações de entrada e saída de itens. Além disso, a escola também oferece o serviço de aulas de surfe e treinamento funcional.
O cliente deseja um sistema que auxilie no controle do fluxo de caixa, tanto para a cantina quanto para a loja; controle de agendamento e pagamento de aulas de surfe assim como as  funcionais  e que ofereça estatísticas de negócio, gerando um melhor entendimento para tomadas de decisão futuras. 

## 2	Personas
* João tem 23 anos, estuda muito e queria relaxar nos fins de semana. Daí ele teve  ideia de fazer aulas de surfe. Pesquisou na internet e encontrou o site da escola Moulin e agendou a sua aula ali mesmo. Mas dois dias antes, desistiu porque tinha prova na segunda feira e precisava estudar. Então entrou no site novamente e cancelou sua aula, liberando o horário para outro aluno <br>
* Kamila tem 16 anos e está naquela fase radical da vida. Então resolveu aprender a surfar. Ela pesquisou na internet sobre escolas de surfe e encontrou a Moulin Surf School. Os pais ficaram um pouco receosos de deixá-la ir, então ela aproveitou as informações da maré que continham no site e mostrou aos pais, tentando convencê-los de que estaria tudo tranquilo. Vendo a insegurança deles, Kamila resolveu ligar para a escola e pegar as informações por telefone, o que deixou os pais mais tranquilos. Assim, ela entrou no site novamente e pôde confirmar a sua aula para o próximo fim de semana, no horário da maré mais baixa.<br>
* Alberto tem 40 anos, é medico e ama surfar apos o trabalho. O problema é que ele não tem como levar a prancha de surfe para o trabalho. Próximo do local onde ele surfa tem uma escola chamada Moulin, lá eles oferecem um o serviço de guarderia. Alberto resolve contratar esse serviço, com sua vida corrida no trabalho nem percebe que faltam apenas 3 dias pro serviço terminar. Recebe uma notificação por e-mail sobre a validade da guardaria e no dia seguindo renova seu serviço.<br> 

## 3	Minimundo 
 A Moulin surf school deseja uma sistema de informação para gerenciar a cantina da escola. O sistema deve permitir que o vendedor cadastre, visualize, altere e remova os produtos do banco de dados. Os produtos vendidos são divididos em categorias como: bebidas, lanches e gelados. Sobre os produtos deseja-se saber: preço de custo, preço de venda, fornecedor e categoria. Cada alimento tem seu próprio preço. A escola deseja registrar o fluxo de caixa da cantina. Sobre a venda deseja-se saber: vendedor, produtos, preço total, data e horário. O sistema deve apresentar relatório de venda de produtos com valor, descrição dos produtos, data e nome do vendedor.<br>
A escola também deseja um sistema para ter o controle dos itens da sua loja. Os produtos podem estar em diferentes grupos, tais como: camisas, pranchas, itens de mergulho e etc. Dos grupos, deseja-se saber: nome, lucro e desconto. De cada produto deseja-se saber: nome, quantidade, preço de venda e custo. Dos produtos em estoque, deseja-se saber: nome, tipo e quantidade.<br>
A escola possui vários clientes, de cada cliente deseja-se saber: nome, cpf, e-mail, se possui vínculo com outros serviços da escola. Das vendas, deseja-se saber: data, cliente, e vendedor. Dos funcionários deseja-se saber: nome, cpf. Além disso, o produto também tem uma movimentação. Dessa movimentação deseja-se saber: se o produto foi devolvido, se possui desconto e o valor.<br>
Para gerenciamento de aulas, a escola também deseja um sistema. Das aulas de surfe, deseja-se saber: valor da aula, se é avulsa ou pacote; um pacote contém três aulas de uma hora e meia; o cliente\aluno deverá realizar todas as aulas dentro do período de quarenta dias. Do treinamento funcional, deseja-se saber: valor da aula e histórico de aulas realizadas. O pagamento das aulas é feito em dinheiro, sendo que para as aulas de surfe é realizado no momento da aula e para o treinamento funcional, é mensal. <br>
Em relação às aulas, também deseja-se saber: quem são os alunos, histórico financeiro para futuras promoções e se esse aluno faz uso de outros serviços, tais como: guarderia, manutenção, treinamento funcional e\ou aulas de surfe. A escola também possui um guarderia, onde os alunos\clientes pagam uma mensalidade para deixarem sua prancha na escola. Dela deseja-se saber: quem deixou a prancha, qual prancha, quantidade e valor. Além disso, eles contam com o serviço de aluguel de pranchas que pode ser realizado por pessoas que já fizeram, no mínimo, três aulas de surfe e\ou que já possuem experiência prévia com surfe. Dos professores que dão aula, deseja-se saber: nome, cpf, data e hora da aula e pagamento.

## 4	Requisitos de Usuários
### 4.1	Requisitos Funcionais (Histórias de Usuário)

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | Eu, como vendedor, quero fazer o controle de vendas pelo celular para que eu tenha maior mobilidade.  | Should | 2 |
| RF02 | Eu, como administrador, desejo saber o fluxo de caixa de determinado período | Must | 3 |
| RF04 | Eu, como administrador, desejo ter acesso à relatórios sobre produtos mais vendidos | Must |  |
| RF03 | Eu, como vendedor, desejo um sistema que calcule o preço total da venda e o troco do cliente para maior agilidade na venda. | Must |  |
| RF04 | Eu, como vendedor, desejo um sistema que calcule o preço total da venda e o troco do cliente para maior agilidade na venda. | Must |  | 
| RF05 | Eu, como vendedor, desejo registrar minhas vendas para ter controle do estoque | Must |  |
| RF06 | Eu, como Administrador, desejo registrar a compra de produtos para ter controle do estoque | Must |  |
| RF07 | Eu, como Administrador, desejo poder cadastrar novos produtos para tê los registrado no sistema | Must |  |
| RF08 | Eu, como Administrador, desejo saber o valor de custo e venda de cada produto cadastrado na loja.| Must |  |
| RF09 | Eu, como vendedor, desejo dar desconto nas minhas vendas para poder fornecer um valor diferenciado. | Must |  |
| RF10 | Eu, Como Administrador desejo cadastrar os alunos, que frequentam a escola de surf para controle | Must |  |
| RF11 | Eu, como Administrador, desejo registrar a presença dos alunos ao iniciar uma aula para controle de frequência. | Must |  |
| RF12 | Eu, como Administrador, desejo Ranquear os alunos por níveis para saber qual prancha indicar ao aluno. | Must |  |
| RF13 | Eu, como Administrador, desejo registrar as informações de cada aula para gerenciamento e controle de alunos e professores. | Must |  |
| RF14 | Eu, como Administrador, desejo registrar a aquisição de aula (avulsa)  para controle financeiro. | Must |  |
| RF15 | Eu, como Administrador, desejo registrar a aquisição de pacotes de aulas para controle do período de validade e financeiro. | Must |  |
| RF16 | Eu, como Administrador, desejo registrar a compra de um pacote de treinamento funcional para controle do período de validade e financeiro | Must |  |
| RF17 | Eu, como Administrador, desejo registrar a compra de uma aula de treinamento funcional (avulso) para controle financeiro | Must |  |
| RF18 | Eu, como aluno, desejo marcar uma aula pelo sistema para melhorar minha comunicação com a escola. | Must |  |
 

### 4.2	Requisitos Não Funcionais

| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | Deve ser possível utilizar o sistema mesmo sem conexão com a internet | Must |  Acessibilidade | Funcionalidade |
| RNF02 |A entrada de dados para efetuar o cadastro de um produto deverá ser realizada em no máximo 30 segundos | Should | Facilidade de Operação | Funcionalidade |
| RNF03 |O tempo de resposta de cadastro deve ser de no máximo de 3 segundos | Should | Eficiência de Tempo | Funcionalidade |
| RNF04 | O sistema deve registrar o nome do vendedor em cada venda | Must| Não Repúdio| Funcionalidade |
| RNF05 | O sistema deve apresentar o valor total da venda em no máximo 0,5 segundos | Should | Eficincia de Tempo | Funcionalidade |
| RNF06 | O sistema deve ser capaz de armazenar o histórico dos preços dos produtos | Must | Não Repúdio| Funcionalidade |
| RNF07 |O sistema deve ser capaz de operar em múltiplas plataformas  | Should | Adaptabilidade | Funcionalidade |
| RNF08 | O sistema deve controlar o acesso às funcionalidades. Funcionalidades de atendimento a clientes devem ser restritas a vendedores. Funcionalidades de controle de caixa devem ser restritas a administradores.  | Must | Segurança de Acesso | Sistema|

### 4.3	Regras de Negócio

| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | O sistema deve permitir que sejam dados descontos em produtos e serviços| Should |
| RN02 | O sistema deve dar baixa no estoque sempre que um produto for vendido. | Should |
| RN03 | O sistema deve alimentar o estoque sempre que for registrada uma entrada de produtos.| Should |
| RN04 | A contratação das aulas de treinamento funcional tem validade de 1 mês. | Must |
| RN05 | A contratação do pacote de aulas de surf tem validade de 1 mês.| Should |

