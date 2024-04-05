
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


