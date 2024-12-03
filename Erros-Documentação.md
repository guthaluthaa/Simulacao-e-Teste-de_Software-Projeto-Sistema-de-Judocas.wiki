## Erros: Arquivo "Especificação de Requisitos SRS"

No arquivo "Especificação de Requisitos SRS", alguns erros foram encontrados, são eles:

- Erro de Digitação e Gramática: por exemplo, há a palavra "prosposto", que deveria ser "proposto";

- Falta de Detalhes nos Riscos: por exemplo, o risco da "migração de dados" não detalha como conflitos serão resolvidos, deixando ambígua a estratégia de mitigação.

- Requisitos Não-Funcionais: genérica e não detalha métricas concretas de desempenho, usabilidade ou confiabilidade.

- Confusão no Escopo: "outras entidades" são mencionadas, além de academias oferecem prática de Judô, mas não define quais são essas entidades ou se terão tratamento específico no sistema.


## Erros: Arquivo "Formulário de Casos de Uso"

No arquivo "Formulário de Casos de Uso", alguns erros foram encontrados, são eles:

- Erro de Digitação e Gramática: por exemplo, há a palavra "necessecita", que deveria ser "necessita";

- Redundância no Fluxo Alternativo: Vários fluxos alternativos terminam com "Retorna para o passo 3", mas não justificam adequadamente por que o retorno é ao passo específico.

- Falta de Pós-Condições: Alguns casos de uso, como "Buscar Aluno" e "Buscar Professor", não detalham as pós-condições esperadas, como a exibição de resultados ou feedback ao usuário.

- Inconsistências no Uso de Termos: Algumas vezes, o "Número de Registro" é citado como obrigatório, mas em outros fluxos ele é opcional, sem explicação clara.

- Falta de Validação no Trigger: O trigger "Atualização de professor" não menciona como o sistema notifica mudanças ao Secretário, deixando lacunas no processo.


## Erros: Arquivo "Diagramas de Classe - Caso de Uso - Colaboração - Modelo de Domínio"

No arquivo "Diagramas de Classe - Caso de Uso - Colaboração - Modelo de Domínio", alguns erros foram encontrados dentre os diagramas nele presentes.

No Diagrama de Classe, alguns erros foram encontrados, são eles:

- Falta de Herança: A decisão de usar agregação em vez de herança entre "Aluno" e "Professor" é questionável, pois ambos compartilham atributos comuns. Isso pode dificultar a manutenção e a escalabilidade do sistema.


No Diagrama de Colaboração, alguns erros foram encontrados, são eles:

- Generalização Inadequada: O comentário "os outros casos de uso são semelhantes" generaliza demais, sem especificar as mudanças entre os casos de uso.


No Diagrama de Casos de Uso, alguns erros foram encontrados, são eles:

- Ausência de Relação Entre Atores e Casos de Uso: Não há uma explicação clara das associações entre o ator "Secretário" e os casos de uso. Isso compromete a rastreabilidade dos requisitos.


No Modelo de Domínio, alguns erros foram encontrados, são eles:

- Ambiguidade em Relacionamentos: A descrição "um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma" não está representada visualmente no modelo.