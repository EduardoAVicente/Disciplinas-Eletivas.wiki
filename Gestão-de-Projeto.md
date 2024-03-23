## 1. Definição de Projeto

### 1. Defina a área de domínio do seu projeto 

O projeto concentra-se na esfera da educação, mais precisamente no contexto do
novo ensino médio brasileiro e nos testes eletivos correlatos.


### 2. Justifique a escolha do projeto

[A implementação do Novo Ensino Médio brasileiro](https://www.totvs.com/blog/instituicao-de-ensino/novo-ensino-medio/) representa uma significativa
transformação na estrutura educacional nacional, introduzindo testes eletivos para
personalizar o percurso curricular dos estudantes. Este projeto de engenharia de
software visa otimizar a aplicação desses testes, visando garantir uma experiência
satisfatória tanto para alunos quanto para professores.


### 3. Pesquisa de reuso: apresenta o estudo de produtos de software, que já estão disponíveis no mercado e que poderiam ser usados como referência para o desenvolvimento do seu produto de software.

No âmbito da psicologia educacional, diversos softwares exploram personalidades e
preferências. O Sistema de Avaliação de [Tipos Psicológicos de Myers-Briggs (MBTI)](http://pepsic.bvsalud.org/scielo.php?script=sci_arttext&pid=S1677-04712016000100006)
é amplamente utilizado para identificar preferências psicológicas individuais, o que
poderia ser adaptado para sugerir áreas de interesse aos alunos. Além disso,
ferramentas como o [StrengthsFinder](https://www.gallup.com/cliftonstrengths/pt/254042/strengthsfinder.aspx) e o [VIA Survey of Characters](https://www.viacharacter.org/about) fornecem dados
sobre as competências e preferências dos estudantes, facilitando a seleção de
disciplinas eletivas alinhadas às suas características. A integração dessas
ferramentas de análise psicológica ao processo de seleção de disciplinas eletivas
pode ajudar os alunos a fazer escolhas mais alinhadas às suas características
individuais.


### - Níveis de reuso


#### Uso de Frameworks e Bibliotecas

Utilização de frameworks e bibliotecas de código aberto, como Django ou Ruby on Rails, para gerenciar a lógica de aplicação e comunicação com o banco de dados.

#### Personalização de Componentes Existentes

Adaptação de componentes já existentes às necessidades específicas do projeto, como a personalização de um sistema de questionários para o teste de eletivas.

#### Integração de APIs

Incorporação de APIs de serviços externos, como uma API de análise de personalidade, para agregar funcionalidades adicionais ao teste de eletivas.

#### Desenvolvimento de Funcionalidades Específicas

Criação de novos componentes ou funcionalidades para atender a requisitos específicos que não são atendidos por soluções existentes.

#### Customização da Interface do Usuário

Ajuste significativo da interface do usuário para garantir uma experiência alinhada aos objetivos e à identidade visual do teste de eletivas.

### - Técnicas de reuso

#### Padrões de Projeto e Padrões de Arquitetura

Utilizaremos padrões de projeto como o MVC (Model-View-Controller) para separar a lógica de negócios da apresentação e da manipulação de dados. Isso facilitaria a manutenção e a extensibilidade do sistema.

Aplicar também padrões arquiteturais como a arquitetura em camadas, onde teríamos camadas distintas para a interface do usuário, lógica de aplicação e acesso a dados. Isso permitiria que cada camada fosse modificada ou substituída independentemente das outras.

#### Linhas de Produto de Software

Poderemos ter diferentes versões do software adaptadas para diferentes escolas. Essas versões compartilham uma base comum de funcionalidades, como questionários, análise de resultados e relatórios, mas seriam personalizadas para atender às aulas eletivas específicas de cada escola.

#### Desenvolvimento Baseado em Componentes

Usando componentes reutilizáveis para funcionalidades comuns, como a interface de usuário para responder aos questionários, algoritmos de análise de resultados e geradores de relatórios. Esses componentes poderiam ser facilmente integrados em diferentes partes do sistema e até mesmo compartilhados com outros projetos relacionados.

#### Orientação a Serviço

Poderemos disponibilizar funcionalidades do programa de teste como serviços independentes e interoperáveis. Por exemplo, poderíamos oferecer um serviço para realizar a análise de resultados dos testes de eletivas, que poderia ser acessado por diferentes clientes, como aplicativos móveis, sites ou sistemas de gerenciamento educacional. Isso promoveria a reutilização da lógica de negócios e a interoperabilidade entre sistemas diferentes.

## 2. Canvas

![8ceed2e4-766c-447b-a147-91da188fe4b4](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/16eb1127-cb5b-4db0-a163-9c137f012931)


## 3. Escopo

### 3.1. Requisitos do usuário


| ID | Descrição de Histórias                                         | Funcionalidades               |
|----|----------------------------------------------------------------|-------------------------------|
| H1 | Como aluno eu posso logar para visualizar meus resultados     | Efetuar Login (F1 e F4)      |
| H2 | Como Instituição eu posso inserir novas eletivas              | Cadastrar disciplinas eletivas (F2) |
| H3 | Como aluno eu posso realizar o quiz para eletivas e obter como resultado as áreas recomendadas | Realizar teste (F2 e F3) |


### 3.2. Critérios de aceite:


#### Para H1:

- O aluno coloca login e senha e pode entrar no sistema
- O aluno logado pode visualizar seu último resultado
- Caso o aluno não esteja cadastrado ele não poderá entrar no sistema
- Caso o aluno não esteja cadastrado ele poderá fazer o cadastro
- Caso o aluno não esteja logado não poderá visualizar teste
- Caso o aluno não esteja logado não poderá realizar teste

#### Para H2:

- A instituição pode entrar no sistema de cadastro de eletivas
- A instituição pode cadastrar e validar as eletivas

#### Para H3:

- O aluno pode realizar o quiz de eletivas
- O aluno recebe seu resultado no final
- O aluno pode tentar novamente 

### 3.3. Backlog

| ID | Funcionalidades               | Prioridade |
|----|-------------------------------|------------|
| F1 | Efetuar Login                 | Muito Alta |
| F2 | Calcular resultado            | Muito Alta |
| F3 | Realizar teste                | Alta       |
| F4 | Cadastrar aluno               | Alta       |
| F5 | Cadastrar disciplinas eletivas | Alta      |

