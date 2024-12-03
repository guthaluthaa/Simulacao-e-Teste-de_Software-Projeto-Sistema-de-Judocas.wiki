# CSU01 - Adicionar Aluno

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                           |
|----------|---------------------------------------------------|---------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                           |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 1 - Dados inválidos foram fornecidos |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 2 - Dados obrigatórios não fornecidos |

## Tabela de Decisão

| Cenários           | ID Cenário 1         | ID Cenário 2              | ID Cenário 3              |
|---------------------|----------------------|---------------------------|---------------------------|
| Dados Aluno        | Fornecido           | Fornecido                 | Não Fornecido            |
| Dados Obrigatórios | Fornecido           | Não Fornecido             | Fornecido                |
| Botão "Confirmar Cadastro" | Apertado      | Apertado                  | Apertado                 |
| Pós-Condição       | Aluno Filiado       | Erro: Dados Volta ao início | Erro: Dados Volta ao início |

## Caso de Teste: Adicionar Aluno

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida o cadastro de um aluno no sistema, verificando cenários de sucesso e erros no fornecimento de dados. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Cadastrar Aluno".              |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - A taxa de filiação deve ter sido paga.                                     |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Cadastrar Aluno".                         |
|                      | 2. O Secretário preenche os dados do aluno: nome, CPF, data de nascimento, etc. |
|                      | 3. O Secretário aperta o botão "Confirmar Cadastro".                        |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema confirma o cadastro e exibe o número de filiação do aluno.      |
|                      | - O sistema emite a carteira de filiação.                                   |
|                      | **Cenário 2 (Dados Inválidos):**                                            |
|                      | - O sistema exibe uma mensagem de erro informando que os dados são inválidos e solicita correção. |
|                      | - O sistema retorna à tela de cadastro para correção dos dados.            |
|                      | **Cenário 3 (Dados Obrigatórios Ausentes):**                                |
|                      | - O sistema exibe uma mensagem de erro informando que dados obrigatórios estão ausentes e solicita que sejam preenchidos. |
|                      | - O sistema retorna à tela de cadastro para preenchimento dos dados obrigatórios. |
| **Critérios de Sucesso** | - O sistema deve validar todos os campos obrigatórios corretamente.      |
|                      | - Em caso de sucesso, o aluno deve ser cadastrado, e a carteira deve ser emitida. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir a correção sem perder os dados já preenchidos. |


# CSU02 - Buscar Aluno

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                      |
|----------|---------------------------------------------------|----------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                      |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo - Aluno não encontrado |

## Tabela de Decisão

| Cenários           | ID Cenário 1         | ID Cenário 2              |
|---------------------|----------------------|---------------------------|
| Busca Aluno        | Válido              | Inválido                 |
| Botão "Busca"      | Apertado            | Apertado                 |
| Pós-Condição       | Lista de Alunos Exibida | Erro: Nenhum Aluno Encontrado |

## Caso de Teste: Buscar Aluno

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de buscar alunos cadastrados no sistema, verificando cenários de sucesso e falha ao encontrar o aluno. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Pesquisar Aluno".              |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - Deve haver alunos cadastrados no sistema para busca.                      |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Pesquisar Aluno".                         |
|                      | 2. O Secretário insere os dados para busca, como nome ou número de registro. |
|                      | 3. O Secretário aperta o botão "Buscar".                                     |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema exibe a lista de alunos correspondentes aos critérios de busca.  |
|                      | **Cenário 2 (Falha):**                                                      |
|                      | - O sistema exibe uma mensagem informando que nenhum aluno foi encontrado.  |
|                      | - O sistema permite realizar nova busca com critérios diferentes.           |
| **Critérios de Sucesso** | - O sistema deve buscar e exibir alunos corretamente quando os dados fornecidos forem válidos. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir nova busca. |


# CSU03 - Atualizar Aluno

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 1 - O Secretário não sabe o número de registro do Aluno |
| Cenário 3| Fluxo Principal                                   | Fluxo Alternativo 2 - Dados inválidos foram fornecidos |
| Cenário 4| Fluxo Principal                                   | Fluxo Alternativo 3 - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão

| Cenários           | ID Cenário 1         | ID Cenário 2             | ID Cenário 3             |
|---------------------|----------------------|--------------------------|--------------------------|
| Número Registro    | Fornecido           | Não Fornecido            | Fornecido               |
| Novos Dados        | Válido              | Indiferente              | Incompleto              |
| Atualizar Dados    | Válido              | Indiferente              | Válido                  |
| Pós-Condição       | Dados atualizado    | Erro: Nº de Registro inválido. Volta início | Erro: Novos Dados Incompletos. Volta início |

## Caso de Teste: Atualizar Aluno

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de atualização dos dados de um aluno, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Atualizar Aluno".              |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - O número de registro do aluno deve estar disponível (exceto para o fluxo alternativo 1). |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Atualizar Aluno".                         |
|                      | 2. O Secretário insere os dados necessários, como o número de registro ou outras informações identificadoras. |
|                      | 3. O Secretário fornece os novos dados do aluno.                            |
|                      | 4. O Secretário confirma a atualização clicando em "Atualizar Dados".        |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema confirma que os dados do aluno foram atualizados com sucesso.    |
|                      | **Cenário 2 (Erro: Número de Registro Não Fornecido):**                     |
|                      | - O sistema exibe uma mensagem de erro informando que o número de registro é obrigatório. |
|                      | - O sistema permite retornar para corrigir a informação.                   |
|                      | **Cenário 3 (Erro: Dados Inválidos):**                                      |
|                      | - O sistema exibe uma mensagem de erro informando que os dados fornecidos são inválidos. |
|                      | - O sistema permite retornar para corrigir os dados.                       |
|                      | **Cenário 4 (Erro: Dados Obrigatórios Não Fornecidos):**                    |
|                      | - O sistema exibe uma mensagem de erro informando que campos obrigatórios não foram preenchidos. |
|                      | - O sistema permite retornar para preencher os campos necessários.          |
| **Critérios de Sucesso** | - O sistema deve validar corretamente o número de registro e os novos dados fornecidos. |
|                      | - Em caso de sucesso, os dados do aluno devem ser atualizados no sistema.    |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir a correção das informações. |


# CSU04 - Adicionar Professor

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 1 - O sistema não encontra nenhum professor |
| Cenário 3| Fluxo Principal                                   | Fluxo Alternativo 2 - Dados inválidos foram fornecidos |
| Cenário 4| Fluxo Principal                                   | Fluxo Alternativo 3 - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão

| Cenários              | ID Cenário 1         | ID Cenário 2             | ID Cenário 3              | ID Cenário 4              |
|------------------------|----------------------|--------------------------|---------------------------|---------------------------|
| Registro do Professor | fornecido           | não encontrado           | fornecido                | fornecido                |
| Dados Fornecidos      | válidos             | indiferente              | inválidos                | incompletos              |
| Confirmação Cadastro  | Confirmar           | Confirmar                | Confirmar                | Confirmar                |
| Pós-Condição          | Professor registrado com sucesso | Erro: Retornar para Busca | Erro: Voltar para correção dos dados | Erro: inserir dados faltantes |

## Caso de Teste: Adicionar Professor

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de cadastro de professores no sistema, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Cadastrar Professor".          |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - O professor deve estar autorizado pela Federação para ministrar aulas de Judô. |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Cadastrar Professor".                     |
|                      | 2. O Secretário insere os dados do professor (nome, CPF, etc.).              |
|                      | 3. O Secretário aperta o botão "Confirmar Cadastro".                        |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema confirma o cadastro do professor e informa o número de filiação. |
|                      | **Cenário 2 (Erro: Professor Não Encontrado):**                             |
|                      | - O sistema exibe uma mensagem informando que o professor não foi encontrado. |
|                      | - O sistema permite retornar para realizar nova busca.                      |
|                      | **Cenário 3 (Erro: Dados Inválidos):**                                      |
|                      | - O sistema exibe uma mensagem de erro informando que os dados fornecidos são inválidos. |
|                      | - O sistema permite retornar para corrigir os dados.                       |
|                      | **Cenário 4 (Erro: Dados Obrigatórios Não Fornecidos):**                    |
|                      | - O sistema exibe uma mensagem de erro informando que campos obrigatórios não foram preenchidos. |
|                      | - O sistema permite retornar para preencher os campos necessários.          |
| **Critérios de Sucesso** | - O sistema deve validar corretamente os dados fornecidos para o cadastro do professor. |
|                      | - Em caso de sucesso, o professor deve ser cadastrado e o número de filiação gerado. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir correções. |


# CSU05 - Buscar Professor

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo - O sistema informa que nenhum professor foi encontrado |

## Tabela de Decisão

| Cenários           | ID Cenário 1         | ID Cenário 2             |
|---------------------|----------------------|--------------------------|
| Dados fornecidos   | válidos              | inválidos                |
| Busca realizada    | Sucesso             | falha                   |
| Pós-Condição       | Lista de possíveis professores retornada | Nenhum professor encontrado |

## Caso de Teste: Buscar Professor

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de busca por professores cadastrados no sistema, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Pesquisar Professor".          |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - Deve haver professores cadastrados no sistema para a busca.               |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Pesquisar Professor".                     |
|                      | 2. O Secretário insere os dados para a busca (nome, CPF, etc.).              |
|                      | 3. O Secretário aperta o botão "Buscar".                                     |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema retorna uma lista de possíveis professores correspondentes aos critérios de busca. |
|                      | **Cenário 2 (Falha):**                                                      |
|                      | - O sistema exibe uma mensagem informando que nenhum professor foi encontrado com os dados fornecidos. |
|                      | - O sistema permite realizar nova busca com critérios diferentes.           |
| **Critérios de Sucesso** | - O sistema deve buscar e exibir corretamente os professores correspondentes aos dados fornecidos. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir novas tentativas de busca. |


# CSU06 - Atualizar Professor

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 1 - O secretário não sabe o número de registro do professor |
| Cenário 3| Fluxo Principal                                   | Fluxo Alternativo 2 - Dados inválidos foram fornecidos |
| Cenário 4| Fluxo Principal                                   | Fluxo Alternativo 3 - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão

| Cenários               | ID Cenário 1         | ID Cenário 2             | ID Cenário 3              | ID Cenário 4              |
|-------------------------|----------------------|--------------------------|---------------------------|---------------------------|
| Número de registro     | fornecido           | não fornecido            | fornecido                | fornecido                |
| Novos Dados            | válidos             | indiferente              | inválidos                | incompletos              |
| Confirmação Atualização | Pressionado         | Pressionado              | Pressionado              | Pressionado              |
| Pós-Condição           | Dados atualizados   | Lista de possíveis professores exibida | Erro: Professor não encontrado. Buscar professor pela lista exibida | Erro: dados faltantes |

## Caso de Teste: Atualizar Professor

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de atualização de dados de um professor no sistema, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Atualizar Professor".          |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - O número de registro do professor deve estar disponível (exceto no fluxo alternativo 1). |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Atualizar Professor".                     |
|                      | 2. O Secretário insere o número de registro do professor, se disponível.     |
|                      | 3. O Secretário preenche os novos dados necessários.                        |
|                      | 4. O Secretário confirma a atualização clicando no botão "Atualizar Dados". |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema confirma que os dados do professor foram atualizados com sucesso. |
|                      | **Cenário 2 (Erro: Número de Registro Não Fornecido):**                     |
|                      | - O sistema exibe uma lista de possíveis professores para selecionar.       |
|                      | **Cenário 3 (Erro: Dados Inválidos):**                                      |
|                      | - O sistema exibe uma mensagem de erro informando que os dados fornecidos são inválidos. |
|                      | - O sistema permite retornar para corrigir os dados.                       |
|                      | **Cenário 4 (Erro: Dados Obrigatórios Não Fornecidos):**                    |
|                      | - O sistema exibe uma mensagem de erro informando que campos obrigatórios não foram preenchidos. |
|                      | - O sistema permite retornar para preencher os campos necessários.          |
| **Critérios de Sucesso** | - O sistema deve validar corretamente o número de registro e os novos dados fornecidos. |
|                      | - Em caso de sucesso, os dados do professor devem ser atualizados no sistema. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir correções. |


# CSU07 - Adicionar Entidade

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 1 - Dados inválidos foram fornecidos |
| Cenário 3| Fluxo Principal                                   | Fluxo Alternativo 2 - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão

| Cenários              | ID Cenário 1         | ID Cenário 2             | ID Cenário 3              |
|------------------------|----------------------|--------------------------|---------------------------|
| Dados fornecidos      | válidos             | inválidos                | incompletos              |
| Confirmação Cadastro  | Pressionado         | Pressionado              | Pressionado              |
| Pós-Condição          | Entidade registrada | Erro: dados inválidos. corrigir dados | Erro: dados inválidos. inserir dados novamente |

## Caso de Teste: Adicionar Entidade

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de cadastro de entidades no sistema, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Cadastrar Entidade".           |
|                      | - O Secretário deve estar autenticado no sistema.                           |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Cadastrar Entidade".                      |
|                      | 2. O Secretário insere os dados necessários (nome da entidade, localização, etc.). |
|                      | 3. O Secretário confirma o cadastro clicando no botão "Confirmar Cadastro".  |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema confirma o cadastro da entidade com sucesso.                    |
|                      | **Cenário 2 (Erro: Dados Inválidos):**                                      |
|                      | - O sistema exibe uma mensagem informando que os dados fornecidos são inválidos. |
|                      | - O sistema permite corrigir os dados e tentar novamente.                   |
|                      | **Cenário 3 (Erro: Dados Obrigatórios Não Fornecidos):**                    |
|                      | - O sistema exibe uma mensagem informando que campos obrigatórios não foram preenchidos. |
|                      | - O sistema permite inserir os dados ausentes e tentar novamente.           |
| **Critérios de Sucesso** | - O sistema deve validar corretamente os dados fornecidos para o cadastro da entidade. |
|                      | - Em caso de sucesso, a entidade deve ser registrada no sistema.            |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir correções. |


# CSU08 - Buscar Entidade

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo - O sistema informa que nenhuma entidade foi encontrada |

## Tabela de Decisão

| Cenários              | ID Cenário 1         | ID Cenário 2             |
|------------------------|----------------------|--------------------------|
| Dados fornecidos      | válidos             | inválidos                |
| Pós-Condição          | lista de possíveis entidades retornada | Erro: nenhuma entidade encontrada |

## Caso de Teste: Buscar Entidade

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de busca por entidades cadastradas no sistema, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Pesquisar Entidade".           |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - Deve haver entidades cadastradas no sistema para busca.                   |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Pesquisar Entidade".                      |
|                      | 2. O Secretário insere os dados necessários para a busca (nome, localização, etc.). |
|                      | 3. O Secretário aperta o botão "Buscar".                                     |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema retorna uma lista de possíveis entidades correspondentes aos critérios de busca. |
|                      | **Cenário 2 (Falha):**                                                      |
|                      | - O sistema exibe uma mensagem informando que nenhuma entidade foi encontrada com os dados fornecidos. |
|                      | - O sistema permite realizar uma nova busca com critérios diferentes.       |
| **Critérios de Sucesso** | - O sistema deve buscar e exibir corretamente as entidades correspondentes aos dados fornecidos. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir novas tentativas de busca. |


# CSU09 - Atualizar Entidade

## Tabela Cenário

| Cenário  | Fluxo Principal                                   | Fluxo Alternativo                                |
|----------|---------------------------------------------------|-------------------------------------------------|
| Cenário 1| Fluxo Principal                                   | -                                               |
| Cenário 2| Fluxo Principal                                   | Fluxo Alternativo 1 - O secretário não sabe o número de registro do professor |
| Cenário 3| Fluxo Principal                                   | Fluxo Alternativo 2 - Dados inválidos foram fornecidos |
| Cenário 4| Fluxo Principal                                   | Fluxo Alternativo 3 - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão

| Cenários              | ID Cenário 1         | ID Cenário 2             | ID Cenário 3              | ID Cenário 4              |
|------------------------|----------------------|--------------------------|---------------------------|---------------------------|
| Número de registro     | fornecido           | não fornecido            | fornecido                | fornecido                |
| Novos Dados fornecidos | válidos             | indiferente              | inválidos                | incompletos              |
| Atualizar Dados        | Pressionado         | Pressionado              | Pressionado              | Pressionado              |
| Pós-Condição           | Dados atualizados   | Erro: número de registro não fornecido. Lista de possíveis entidades exibida | Erro: novos dados inválidos. Corrigir dados | Erro: novos dados incompletos. Incluir dados faltantes |

## Caso de Teste: Atualizar Entidade

| **Campo**           | **Descrição**                                                                 |
|----------------------|-------------------------------------------------------------------------------|
| **Descrição**        | Valida a funcionalidade de atualização de dados de uma entidade no sistema, verificando cenários de sucesso e falha. |
| **Pré-Condições**    | - O sistema deve estar iniciado e na tela de "Atualizar Entidade".           |
|                      | - O Secretário deve estar autenticado no sistema.                           |
|                      | - O número de registro da entidade deve estar disponível (exceto no fluxo alternativo 1). |
| **Ações do Usuário** | 1. O Secretário seleciona a opção "Atualizar Entidade".                      |
|                      | 2. O Secretário insere o número de registro da entidade, se disponível.      |
|                      | 3. O Secretário preenche os novos dados necessários para atualização.        |
|                      | 4. O Secretário confirma a atualização clicando no botão "Atualizar Dados".  |
| **Pós-Condições**    | **Cenário 1 (Sucesso):**                                                    |
|                      | - O sistema confirma que os dados da entidade foram atualizados com sucesso. |
|                      | **Cenário 2 (Erro: Número de Registro Não Fornecido):**                     |
|                      | - O sistema exibe uma lista de possíveis entidades para seleção.            |
|                      | **Cenário 3 (Erro: Dados Inválidos):**                                      |
|                      | - O sistema exibe uma mensagem de erro informando que os dados fornecidos são inválidos. |
|                      | - O sistema permite corrigir os dados e tentar novamente.                   |
|                      | **Cenário 4 (Erro: Dados Obrigatórios Não Fornecidos):**                    |
|                      | - O sistema exibe uma mensagem informando que campos obrigatórios não foram preenchidos. |
|                      | - O sistema permite inserir os dados ausentes e tentar novamente.           |
| **Critérios de Sucesso** | - O sistema deve validar corretamente o número de registro e os novos dados fornecidos para a entidade. |
|                      | - Em caso de sucesso, os dados da entidade devem ser atualizados no sistema. |
|                      | - Em caso de erro, o sistema deve exibir mensagens claras e permitir correções. |
