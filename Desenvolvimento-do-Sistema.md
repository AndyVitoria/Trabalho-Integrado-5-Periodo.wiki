## 1.    Análise de Sistemas:
### 1.1  Subsistemas
inserir diagrama dos subsistemas UML
### 1.2  Modelagem de Casos de uso 
inserir diagramas dos Casos de Uso (UML) e descrever brevemente.<br>
Diagrama de Caso de Uso do Subsistema controleProduto:
![Alt text](https://github.com/andrebvitoria/Trabalho-Integrado-5-Periodo/blob/master/Imagens/Diagrama%20de%20Caso%20de%20Uso/controleProduto.png?raw=true "Caso de Uso")
Diagrama de Caso de Uso do Subsistema controEscola:
![Alt text](https://github.com/andrebvitoria/Trabalho-Integrado-5-Periodo/blob/master/Imagens/Diagrama%20de%20Caso%20de%20Uso/controleEscola.png?raw=true "Caso de Uso")

### 1.3  Modelagem Estrutural (Modelo Conceitual)
** ATENÇO: USAR Notação Entidade-Relacionamentos se estiver fazendo BD2 e o diagrama de classes se estiver fazendo Projeto de Sistemas**
![Alt text](https://github.com/andrebvitoria/Trabalho-Integrado-5-Periodo/blob/master/Modelos/Modelo%20Conceitual%20-%20Moulin.jpg?raw=true "Modelo Conceitual")
### 1.4  Modelagem Comportamental
inserir principais diagramas comportamentais da análise (principalmente, estados)
### 1.5  Dicionário de Dados
[classe/entidade]: [descrição da classe]
    
    EXEMPLO:
    CLIENTE: classe/entidade que representa as informações relativas ao cliente<br>
    CPF: atributo que representa o número de Cadastro de Pessoa Física para cada cliente da empresa.<br>
    
## 2.    Projeto de Sistemas:
### 2.1  Projeto Arquitetural 
#### 2.1.1   Plataforma de Implementação e Tecnologias
O sistema em questão trata-se de um Sistema de Informação e apresenta as seguintes características: <br>
- Há apenas um computador desktop para a escola inteira, portanto o sistema deve ser responsivo para ser acessado pelo celular;<br>
- O sistema envolve um grande fluxo de dados e a sua gerência e persistência deve ser feita usando um banco de dados;<br>
- Está integrado com outros sistemas em um mesmo banco de dados; <br><br>
Levando-se em consideração essas características, decidiu-se implementar o sistema para a cantina, a loja e gerenciamento de aulas usando as linguagens de programação Python e linguagens de desenvolvimento web HTML5 e CSS3, o banco de dados relacional PostgreSQL e o framework de desenvolvimento Django.

#### 2.1.2   Atributos de Qualidade e Táticas
 CATEGORIAS | RNF'S | TÁTICAS | 
| --- | --- | --- |
| Facilidade de Operação | RNF01| Prover ao usuário a capacidade de entrar com comandos que permitam operar o sistema de modo mais eficiente. Para tal, as interfaces do sistema devem permitir, sempre que possível, a entrada por meio de seleção ao invés da digitação de campos. | 
| Não Repúdio | RNF02 | O sistema gerará logs de evento, portanto sempre que um vendedor realizar uma venda será gerado um log armazenando o autor do evento.| 
| Segurança de Acesso | RNF07 | Identificar usuários usando login e autenticá-los por meio de senha.<br>Autorizar usuários, criando os seguintes grupos: (i) Vendedor – acesso às funcionalidades do controle de vendas e CRUD (Criar, Ler, Atualizar, Deletar) de produtos; (ii) Administrador – Todas as funcionalidades do Vendedor e visualização de estatísticas de vendas. | 
| Adaptabilidade| RNF06 | O sistema será web e responsivo, ficando disponível em computadores, tablets e smartphones.|
|Não Repúdio| RNF05 | O sistema possuirá uma tabela contendo o id do produto, o valor, e intervalo temporal deste valor no banco de dados.|
| Eficiência de Tempo | RNF02, RNF04 | Na implementação do código será feita otimizações se necessário. |


#### 2.1.3   Arquitetura de Software
A arquitetura de software que iremos utilizar é uma variação da arquitetura MVC(Model, View, Controller) Conhecida como MTV(Model, Template, View) implementada pelo Django. Neste modelo o Django executa a função do controller citada anteriormente no modelo MVC. Inicialmente, três partições principais foram definidas, procurando-se preservar a divisão em subsistemas realizada na fase de análise: ControleEstoque, ControleEscola e ControleFincanceiro. Cada uma dessas partições, por sua vez, está organizada em três camadas, a saber: Camada de Interface com o Usuário (ciu), Camada de Lógica de Negócio (cln) e Camada de Gerência de Dados (cgd).

No projeto da camada de interface com o usuário temos dois pacotes responsáveis pela leitura das solicitações do usuário e outro com os Templates para exibição do retorno do sistema para o usuário. Na camada de Lógica de negócio teremos o pacote View que irá fazer o processamento das solicitações e na camada de Gerenciamento de dados, o pacote Models fica responsável pela  persistência dos dados. O mesmo modelo foi aplicado para todos os subsistemas. A escolha do modelo foi natural, considerando-se que este é nossa primeira aplicação WEB e que o Django já implementa o modelo MTV nativamente, nossa escolha de arquitetura foi baseada na tecnologia escolhida e na modularidade que ela proporciona tendo em mente a expansão do sistema no futuro.

![Alt text](https://github.com/andrebvitoria/Trabalho-Integrado-5-Periodo/blob/master/Imagens/estrutura.png
 "Arquitetura de Software")

apresentar diagrama UML da arquitetura do sistema. justificar as decisões tomadas.

### 2.2. Projeto Detalhado
OBS: repetir as seções abaixo para cada subsistema
#### 2.2.1.   Projeto da Lógica de Negócio
##### Projeto do Domínio
apresentar diagrama de classes do domínio
##### Projeto da Aplicação
apresentar diagramas de sequência e mapeamento dos casos de uso para classes
#### 2.2.2.  Projeto da Interface com Usuário
##### Projeto da Visão
apresentar protótipos de telas e diagramas de classes UML (caso realizado)<br>
O protótipo pode ser visualizado [aqui](https://drive.google.com/file/d/0B8zQrHUSJzz2RTZ4ZmtycURySG8/view?usp=sharing).

![Alt text](https://github.com/andrebvitoria/Trabalho-Integrado-5-Periodo/blob/master/Imagens/tela_inicial.png?raw=true "Tela inicial")
##### Projeto da Interação Humana
apresentar diagrama de classes da IU com controladores e diagrama de sequências. Apresentar diagrama com estados de navegação.
#### 2.2.3.  Projeto da Persistência de Dados
apresentar classes de acesso ao banco de dados. apresentar diagramas de sequência.

#### 2.4.   Padrões
##### Padrões Arquiteturais
##### Padrões de Projeto

No diagrama abaixo é destacado o padrão de projeto método fábrica que foi utilizado para melhorar a coesão e diminiuir o acoplamento entre as clases do sistema. O pode-se notar a classe FabricaDeFormatos cria os objetos FormatoPng, FormatoJpeg e FormatoGif tirando a dependencia entre a classes Main e essas classes. Vale ressaltar que o padrão utiliza um Interface Formato para diminiuir o acoplamento entre as classes.

![Alt text](https://github.com/felipefo/poo2/blob/master/Padroes_de_Projeto/Cria%C3%A7%C3%A3o/metodo_fabrica/ImagemMetodoFabrica/padrao_metodo_fabrica_conversao_imagem.png)


O padrão foi utilizado para resolver o problema de .....

O padrão foi utilizado para resolver o problema de .....


## 3.    Banco de Dados (BD)


### 3.1 Decisões do Projeto 
    [atributo]: [descrição da decisão]
    
    EXEMPLO:
    a) Campo endereço: em nosso projeto optamos por um campo multivalorado e composto, pois a empresa 
    pode possuir para cada departamento mais de uma localização... 
    b) justifique!


### 3.2	Modelo Lógico<br>
### 3.3	MODELO FÍSICO<br>
### 3.4	INSERT APLICADO NAS TABELAS DO BANCO DE DADOS<br>
#### 3.4.1 DETALHAMENTO DAS INFORMAÇÕES
        Detalhamento sobre as informações e processo de obtenção ou geração dos dados.
        Referenciar todas as fontes referentes a:
        a) obtenção dos dados
        b) obtenção de códigos reutilizados
        c) fontes de estudo para desenvolvimento do projeto
        
#### 3.4.2 INCLUSÃO DO SCRIPT PARA CRIAÇÃO DE TABELAS E INSERÇÃO DOS DADOS (ARQUIVO ÚNICO COM):
        a) inclusão das instruções para criação das tabelas e estruturas de amazenamento do BD
        b) inclusão das instruções de inserção dos dados nas referidas tabelas
        c) inclusão das instruções para execução de outros procedimentos necessários

### 3.5	TABELAS E PRINCIPAIS CONSULTAS<br>
#### 3.5.1	GERACAO DE DADOS (MÍNIMO DE 1,5 MILHÃO DE REGISTROS PARA PRINCIPAL RELAÇAO)<br>
    Data de Entrega: (Data a ser definida)
<br>
OBS: Incluir para os tópicos 9.2 e 9.3 as instruções SQL + imagens (print da tela) mostrando os resultados.<br>

#### 3.5.2	SELECT DAS TABELAS COM PRIMEIROS 10 REGISTROS INSERIDOS<br> 
    Data de Entrega: (Data a ser definida)
<br>

#### 3.5.3	SELECT DAS VISÕES COM PRIMEIROS 10 REGISTROS DA VIEW<br>
        a) Descrição da view sobre que grupos de usuários (operacional/estratégico) <br>
        e necessidade ela contempla.
        b) Descrição das permissões de acesso e usuários correlacionados (após definição <br>
        destas características)
    Data de Entrega: (Data a ser definida)
<br>

#### 3.5.4	LISTA DE CODIGOS DAS FUNÇÕES, ASSERÇOES E TRIGGERS<br>
        Detalhamento sobre funcionalidade de cada código.
        a) Objetivo
        b) Código do objeto (função/trigger/asserção)
        c) exemplo de dados para aplicação
        d) resultados em forma de tabela/imagem
<br>

#### 3.5.5	Administração do banco de dados<br>
        Descrição detalhada sobre como serão executadas no banco de dados as <br>
        seguintes atividades.
        a) Segurança e autorização de acesso:
        b) Estimativas de aquisição de recursos para armazenamento e processamento da informação
        c) Planejamento de rotinas de manutenção e monitoramento do banco
        d) Plano com frequencia de análises visando otimização de performance
<br>

#### 3.5.6	Backup do Banco de Dados<br>
        Detalhamento do backup.
        a) Tempo
        b) Tamanho
        c) Teste de restauração (backup)
        d) Tempo para restauração
        e) Teste de restauração (script sql)
        f) Tempo para restauração (script sql)
<br>

#### 3.5.7	APLICAÇAO DE ÍNDICES E TESTES DE PERFORMANCE<br>
    a) Lista de índices, tipos de índices com explicação de porque foram implementados
    b) Performance esperada VS Resultados obtidos
    c) Tabela de resultados comparando velocidades antes e depois da aplicação dos índices.
<br>
    Data de Entrega: (Data a ser definida)
<br>  
 
#### 3.5.8	ANÁLISE DOS DADOS COM ORANGE<br>    
    a) aplicação de algoritmos e interpretação dos resultados
<br>
    Data de Entrega: (Data a ser definida)
<br>

### 3.6	ATUALIZAÇÃO DA DOCUMENTAÇÃO/ SLIDES E ENTREGA FINAL<br>
<br>
    Data de Entrega: (Data a ser definida)
<br>

### 3.7	DIFICULDADES ENCONTRADAS PELO GRUPO<br>  
