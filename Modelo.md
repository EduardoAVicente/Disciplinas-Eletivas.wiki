
## As Is

![AsIs drawio](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/d231c2b2-91f5-4708-ab79-fa17c1b050c8)

## To Be

### Efetuar Login

![image](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/e2d14a8d-328e-4eff-a83c-a66a433b0ac0)

### Cadastrar Disciplinas Eletivas

![image](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/7af9f56f-f7ca-4eb7-a213-e8d96b5dace5)

### Realizar Teste

![image](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/026291ea-af5e-44ee-b61d-de819706a6a7)

## Detalhamento de Tarefa

### Efetuar Login

| Nome                      | Identificar-se   |
|---------------------------|------------------|
| Dados de entrada:     | Dados pessoais do aluno |
| Detalhamento:         | O aluno irá inserir seus dados pessoais e enviar para o sistema |
| Dados de saída:       | Dados de login do aluno |


| Nome                      | Buscar Login do Aluno   |
|---------------------------|-------------------------|
| Dados de entrada:     | Dados de Login do Aluno |
| Detalhamento:         | O sistema irá verificar se o Aluno está cadastrado no sistema |
| Dados de saída:       | Se o aluno está cadastrado ou não |

| Nome                    | Cadastrar Aluno                          |
|-------------------------|------------------------------------------|
| Dados de entrada:   | Dados pessoais do Aluno                 |
| Detalhamento:       | Caso o aluno não possua cadastro no Sistema, o mesmo irá enviar a mensagem para inserção e esperar retorno |
| Dados de saída:     | O cadastro do Aluno criado              |

| Nome                    | Inserir Aluno                            |
|-------------------------|------------------------------------------|
| Dados de entrada:   | Mensagem para inserção                  |
| Detalhamento:       | O Sistema irá realizar o cadastro dos dados pessoais no banco de dados |
| Dados de saída:     | Mensagem de aluno inserido no Sistema   |

| Nome                        | Aprovar Login do Aluno                   |
|-----------------------------|------------------------------------------|
| Dados de entrada:       | Dados pessoais do aluno                 |
| Detalhamento:           | O sistema irá liberar o acesso para o aluno |
| Dados de saída:         |                                          |


### Cadastrar Disciplinas Eletivas

| Nome                      | Aprovar Disciplinas Eletivas   |
|---------------------------|---------------------------------|
| Dados de entrada:     | Recebe todas as disciplinas cadastradas |
| Detalhamento:         | Os administradores aprovam as disciplinas que estejam nos conformes |
| Dados de saída:       | Lista de disciplinas aprovadas |


| Nome                        | Inserir Disciplinas Eletivas   |
|-----------------------------|---------------------------------|
| Dados de entrada:       | Lista de disciplinas aprovadas |
| Detalhamento:           | O sistema recebe a lista, salva as disciplinas aprovadas no banco de dados e configura o algoritmo<br> de calcular resultado com as novas disciplinas |
| Dados de saída:         |                                 |


### Realizar Teste

| Nome                      | Preencher quiz   |
|---------------------------|------------------|
| Dados de entrada:     |                  |
| Detalhamento:         | O aluno efetua o quiz ao finalizar é gerado um formulário que é enviado para o sistema |
| Dados de saída:       | Formulário com respostas do aluno |

| Nome                      | Calcular resultados   |
|---------------------------|-----------------------|
| Dados de entrada:     | Formulário com as respostas do aluno |
| Detalhamento:         | O sistema aplicará um algoritmo de árvore binária direcionando para as áreas com mais proximidade das respostas |
| Dados de saída:       | Mensagem com áreas de afinidade do aluno |

| Nome                      | Receber resultados   |
|---------------------------|----------------------|
| Dados de entrada:     | Mensagem com áreas de afinidade do aluno |
| Detalhamento:         | O aluno recebe seu resultado e o sistema pergunta se gostaria de fazer o teste novamente,<br> caso sim o aluno é direcionado para o teste caso não o aluno finaliza |
| Dados de saída:       |                        |


## Diagrama de Casos de Uso


**V1:**

![image](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/02cedae2-5ef7-4cc0-adbe-5328f8f59820)


**V2:**

![e84050b5-0f73-49c7-8e00-04e6abf00540](https://github.com/EduardoAVicente/Disciplinas-Eletivas/assets/97367813/9d0699a6-1ff7-4928-b377-ac388ec04b1c)

## Especificações de casos de uso

| Identificação       |  Efetuar Login                                            |
|---------------------|----------------------------------------------------------------|
| Função              | Este caso de uso descreve o processo de login e cadastro do Aluno |
| Atores              | Aluno                                                          |
| Prioridade          | Baixa                                                          |
| Pré-condição        | Estar com a página de login aberta                             |
| Pós-condição        | Após esta etapa o usuário irá ter acesso aos recursos disponíveis após o login |
| Fluxo principal     | 1. O Aluno deve identificar-se<br>2. O sistema irá verificar se o Aluno está cadastrado no sistema<br>3. Confirmando a presença da credencial do Aluno em sua base de dados, o sistema irá aprovar o login |
| Fluxo de exceção    | - Caso as credenciais não existam:<br>&nbsp;&nbsp;&nbsp;1. O sistema irá direcionar o Aluno para a página onde ele deverá dar as informações cadastrais<br>&nbsp;&nbsp;&nbsp;2. O Aluno irá preencher o formulário de cadastro<br>&nbsp;&nbsp;&nbsp;3. O sistema irá cadastrar o Aluno |


Identificação |  Cadastrar disciplinas eletivas
-- | --
Função | Este caso de uso descreve o processo de cadastro de uma disciplina eletiva
Atores | Instituição de Ensino, administrador
Prioridade | Média
Pré-condição | O administrador deve estar logado no sistema
Pós-condição | A disciplina eletiva será cadastrada
Fluxo principal | 1. A instituição de ensino envia a disciplina eletiva aos administradores<br> 2. Os administradores verificam se o teste vocacional segue as normas e padrões <br>3. As disciplinas eletivas são aprovadas e o sistema adiciona à base de dados
Fluxo de exceção | -  Caso o formulário não esteja nos padrões: <br>1. Os administradores irão retornar a disciplina eletiva para a instituição de ensino



Identificação |  Realizar teste
-- | --
Função | Este caso de uso descreve o processo do aluno fazer o teste de eletivas
Atores | Aluno
Prioridade | Alta
Pré-condição | Estar logado
Pós-condição | Após esta etapa o aluno irá ter acesso ao resultado do teste
Fluxo principal | 1. O Aluno irá preencher o quiz seguindo as perguntas. <br> 2. O Aluno envia ao finalizar o teste.<br> 3. O Sistema calcula o resultado usando algoritmos de ramificação. <br> 5. O Sistema envia o resultado para o aluno.
Fluxo de exceção | -  Caso o Aluno queira testar novamente:<br> 1. Ao receber o resultado o Aluno seleciona testar novamente. <br> 2. O sistema direciona para a página de teste.<br> 3. O aluno realiza o teste novamente


## Requisitos Não Funcionais
**Segurança:**

Criptografia de senha em MD5

Prevenção de ataques de força bruta

Controle de acesso para administradores

Validação de dados do formulário de disciplina

Proteção contra acesso não autorizado aos resultados

**Usabilidade:**

Interface de login simples e intuitiva

Interface de cadastro de disciplina simples e intuitiva

Interface de teste simples e intuitiva

Mensagens de erro claras e objetivas

Instruções claras e objetivas

**Acessibilidade:**

Compatibilidade com leitores de tela

Contraste de cores adequado

**Manutenabilidade:**

Código do sistema modular e bem documentado

Fácil de testar e corrigir bugs


## Operações Candidatas

### To Be
| **Processo To Be: Efetuar Login**  |
|----------------------|
|- Efetuar Login <br> - Buscar Login do Aluno   <br> - Aprovar Login do Aluno <br> - Inserir Aluno|

| **Processo To Be: Cadastrar Disciplinas Eletivas**  |
|----------------------|
|- Inserir Disciplinas Eletivas|

| **Processo To Be: Realizar Teste**  |
|----------------------|
|- Calcular resultados|


### Casos de Uso

| **Caso de Uso: Efetuar Login: Fluxo Principal**  |
|----------------------|
|- Verifica cadastro do Aluno|

| **Caso de Uso: Efetuar Login: Fluxo Exceção**  |
|----------------------|
|- Cadastrar Aluno|

| **Caso de Uso: Cadastrar disciplinas eletivas: Fluxo Principal**  |
|----------------------|
|- Cadastro de eletiva|

| **Caso de Uso: Realizar teste: Fluxo Principal**  |
|----------------------|
|- Computar teste <br> - Envio de Resultado|