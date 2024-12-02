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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |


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

## Casos de Teste

| Caso de Teste       | Descrição           | Pré-Condições            | Ações do Usuário          | Pós-Condições            | Critério de Sucesso      |
|---------------------|---------------------|--------------------------|---------------------------|--------------------------|--------------------------|
| **[Preencher aqui]**| **[Preencher aqui]**| **[Preencher aqui]**    | **[Preencher aqui]**     | **[Preencher aqui]**     | **[Preencher aqui]**     |

