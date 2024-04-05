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

