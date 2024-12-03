# 1 - buscar( ) da classe AlunoBuscarView

## Código
![image](https://github.com/user-attachments/assets/415f0550-5c0e-4cd6-b605-766f89496e61)

Código: https://github.com/guthaluthaa/Simulacao-e-Teste-de_Software-Projeto-Sistema-de-Judocas/blob/564f9415b23548ff1727891398ccb6655854042b/src/main/java/org/fpij/jitakyoei/view/AlunoBuscarView.java#L55-L74

## Grafo de fluxo
![image](https://github.com/user-attachments/assets/b88b5508-dd0d-454c-b71c-05a022053171)

Complexidade Ciclomática = 4

### Descrição dos Nós

1. **Nó 1**: Representa a inicialização do objeto `Filiado filiado = new Filiado();`.

2. **Nó 2**: Refere-se à condição `if (campoBusca.getNome() != null && !campoBusca.getNome().trim().equals(""))`. Se verdadeira, segue para o próximo passo.

3. **Nó 3**: Representa o comando `filiado.setNome(campoBusca.getNome());`, onde o nome é atribuído ao objeto `filiado`.

4. **Nó 4**: Corresponde à verificação da segunda condição `if (campoBusca.getRegistroFpij() != null && !campoBusca.getRegistroFpij().trim().equals(""))`.

5. **Nó 5**: Refere-se ao bloco `try`, onde ocorre a tentativa de converter `campoBusca.getRegistroFpij()` para número com `Long.parseLong`.

6. **Nó 6**: Corresponde ao bloco `catch (Exception e)`, onde, se houver uma exceção, uma mensagem é exibida ao usuário, e o método retorna, encerrando o fluxo.

7. **Nó 7**: Representa o trecho de código onde:
   - Um novo objeto `Aluno` é criado.
   - O objeto `filiado` é atribuído ao `Aluno`.
   - A busca de alunos é realizada (`facade.searchAluno`).
   - O resultado da busca é atribuído a `alunoList`.

8. **Nó F (Final)**: Finaliza o método.
---

## Casos de Teste
### Casos de Teste para o Método `buscar()`

**Teste 1: Campo de nome preenchido e válido**  
**Entrada**: `campoBusca.getNome() = "João"`, `campoBusca.getRegistroFpij() = null`  
**Caminho**: I → 1 → 2 (verdadeiro) → 3 (nome setado) → 4 (falso) → 7 → F  
**Verificação**: O método atribui o nome "João" ao objeto `filiado` e executa a busca normalmente.

---

**Teste 2: Campo de registro preenchido e válido**  
**Entrada**: `campoBusca.getNome() = null`, `campoBusca.getRegistroFpij() = "123456"`  
**Caminho**: I → 1 → 2 (falso) → 4 (verdadeiro) → 5 (try bem-sucedido) → 7 → F  
**Verificação**: O método converte o registro `123456` para `Long` e o atribui ao objeto `filiado`, executando a busca normalmente.

---

**Teste 3: Nome e registro válidos preenchidos**  
**Entrada**: `campoBusca.getNome() = "Maria"`, `campoBusca.getRegistroFpij() = "789101"`  
**Caminho**: I → 1 → 2 (verdadeiro) → 3 (nome setado) → 4 (verdadeiro) → 5 (try bem-sucedido) → 7 → F  
**Verificação**: O método atribui o nome "Maria" e o registro `789101` ao objeto `filiado`, executando a busca normalmente.

---

**Teste 4: Registro inválido (caracteres não numéricos)**  
**Entrada**: `campoBusca.getNome() = null`, `campoBusca.getRegistroFpij() = "ABC123"`  
**Caminho**: I → 1 → 2 (falso) → 4 (verdadeiro) → 5 (try falha) → 6 (catch executado) → F  
**Verificação**: Uma mensagem é exibida: `Nº de Registro inválido! No registro só pode haver números.` O método retorna sem executar a busca.

---

**Teste 5: Nome e registro preenchidos com espaços em branco**  
**Entrada**: `campoBusca.getNome() = "  "`, `campoBusca.getRegistroFpij() = "   "`  
**Caminho**: I → 1 → 2 (falso) → 4 (falso) → 7 → F  
**Verificação**: Nenhum valor é atribuído ao objeto `filiado`. O método executa a busca normalmente.

---

**Teste 6: Nome e registro válidos com espaços adicionais**  
**Entrada**: `campoBusca.getNome() = "  João  "`, `campoBusca.getRegistroFpij() = " 123 "`  
**Caminho**: I → 1 → 2 (verdadeiro) → 3 (nome setado) → 4 (verdadeiro) → 5 (try bem-sucedido) → 7 → F  
**Verificação**: O método remove os espaços extras e atribui o nome "João" e o registro `123` ao objeto `filiado`, executando a busca normalmente.

---

**Teste 7: Registro preenchido com número decimal**  
**Entrada**: `campoBusca.getNome() = null`, `campoBusca.getRegistroFpij() = "123.45"`  
**Caminho**: I → 1 → 2 (falso) → 4 (verdadeiro) → 5 (try falha) → 6 (catch executado) → F  
**Verificação**: Uma mensagem é exibida: `Nº de Registro inválido! No registro só pode haver números.` O método retorna sem executar a busca.






# 2 - setAlunoList( ) da classe AlunoBuscarView

## Código
![image](https://github.com/user-attachments/assets/eeafc846-d833-44a4-ad26-9c3de32de07e)

Código: https://github.com/guthaluthaa/Simulacao-e-Teste-de_Software-Projeto-Sistema-de-Judocas/blob/06742e75dc7e7f339e122304b083eccfe7b2179f/src/main/java/org/fpij/jitakyoei/view/AlunoBuscarView.java#L76-L90

## Grafo de fluxo
![image](https://github.com/user-attachments/assets/494a6b19-f0cc-49d6-9f29-056fdb2999cb)

Complexidade Ciclomática = 3

### Descrição dos Nós

### Nós do Método `setAlunoList()`

1. **Nó 1**: `Object[][] data = new Object[alunoList.size()][4];`  
   Inicialização da matriz de dados.

2. **Nó 2**: `for (int i = 0; i < alunoList.size(); i++) {`  
   Início do loop para iterar sobre os elementos da lista.

3. **Nó 3**: `try {`  
   Início do bloco `try` para tratar exceções durante as atribuições.

4. **Nó 4**:  
   Atribuições de valores ao array `data`:
   ```java
   data[i][0] = alunoList.get(i).getFiliado().getId();
   data[i][1] = alunoList.get(i).getFiliado().getNome();
   data[i][2] = alunoList.get(i).getProfessor().getFiliado().getNome();
   data[i][3] = alunoList.get(i).getEntidade().getNome();

5. **Nó 5**:  
` } catch (Exception e) {
    e.printStackTrace();
  }`

6. **Nó 6**:  
  Volta para o início do laço for após completar a iteração.

7. **Nó 7**: 
`
alunoTableModel.setDataVector(data, new String[] { "Resistro", "Nome", "Professor", "Entidade" });
`
---

## Casos de Teste
### Casos de Teste para o Método `setAlunoList()`

**Teste 1: Lista vazia**  
**Entrada**: `alunoList = []`  
**Caminho**: 1 → 2 (laço não executado) → 7 → F  
**Verificação**: O método configura um array vazio no modelo da tabela sem gerar exceções.

---

**Teste 2: Lista com elementos válidos**  
**Entrada**: `alunoList` contém objetos válidos onde `getFiliado`, `getProfessor`, e `getEntidade` não são `null`.  
**Caminho**: 1 → 2 → 3 → 4 (valores atribuídos com sucesso) → 6 → 2 (próxima iteração) → 7 → F  
**Verificação**: O método preenche corretamente os dados no array `data` e configura o modelo da tabela sem gerar exceções.

---

**Teste 3: Exceção ao acessar dados de um elemento**  
**Entrada**: `alunoList` contém um elemento com `getFiliado` ou `getEntidade` igual a `null`.  
**Caminho**: 1 → 2 → 3 → 5 (exceção capturada) → 6 → 2 (próxima iteração) → 7 → F  
**Verificação**: O método captura a exceção, exibe o stack trace e continua processando os outros elementos da lista.

---

**Teste 4: Mistura de elementos válidos e inválidos na lista**  
**Entrada**: `alunoList` contém elementos onde alguns são válidos e outros possuem propriedades `null`.  
**Caminho**: 1 → 2 → 3 → 4 (elemento válido processado) → 6 → 2 → 3 → 5 (exceção capturada para elemento inválido) → 6 → 2 → 7 → F  
**Verificação**: O método processa os elementos válidos, captura exceções para os inválidos, exibe o stack trace e configura os dados no modelo da tabela para os elementos válidos.

---

**Teste 5: Lista com um único elemento válido**  
**Entrada**: `alunoList` contém um único elemento com todas as propriedades preenchidas corretamente.  
**Caminho**: 1 → 2 → 3 → 4 (valores atribuídos com sucesso) → 6 → 7 → F  
**Verificação**: O método preenche o array `data` com os valores do único elemento e configura o modelo da tabela corretamente.

---

**Teste 6: Lista com um único elemento inválido**  
**Entrada**: `alunoList` contém um único elemento com `getFiliado` ou `getProfessor` igual a `null`.  
**Caminho**: 1 → 2 → 3 → 5 (exceção capturada) → 6 → 7 → F  
**Verificação**: O método captura a exceção, exibe o stack trace e configura um array vazio no modelo da tabela.






# 3 - list( ) da classe DAOImpl

## Código
![image](https://github.com/user-attachments/assets/ac39e283-bef2-4d06-8dd5-7a99bfd7a19f)

Código: https://github.com/guthaluthaa/Simulacao-e-Teste-de_Software-Projeto-Sistema-de-Judocas/blob/564f9415b23548ff1727891398ccb6655854042b/src/main/java/org/fpij/jitakyoei/model/dao/DAOImpl.java#L57-L64

## Grafo de fluxo
![image](https://github.com/user-attachments/assets/76bcf2c7-141a-4068-92a1-6d2cab6b3869)

Complexidade Ciclomática = 2

### Descrição dos Nós

### Nós do Método `setAlunoList()`

1. **Nó 1**:    Criação da lista `objects` e a inicialização do conjunto de resultados `result`:
   ```java
   List<E> objects = new ArrayList<E>();
   ObjectSet<E> result = db.queryByExample(clazz);

2. **Nó 2**: Verificação da condição no loop while:
   `while (result.hasNext()) {`

3. **Nó 3**: Corpo do loop, adicionando o próximo elemento ao objeto objects:
   `objects.add((E) result.next());`

4. **Nó 4**:  
   Finalização do método, retornando a lista objects:
   `return objects;`

---

## Casos de Teste

### Casos de Teste para o Método `list()`

**Teste 1: `result` vazio**  
**Entrada**: Nenhum objeto correspondente encontrado por `db.queryByExample(clazz)`.  
**Caminho**: 1 → 2 (falso) → 4 → F  
**Verificação**: O método retorna uma lista vazia sem erros.

---

**Teste 2: `result` com um elemento**  
**Entrada**: `db.queryByExample(clazz)` retorna um conjunto com um único objeto.  
**Caminho**: 1 → 2 (verdadeiro) → 3 → 2 (falso) → 4 → F  
**Verificação**: O método retorna uma lista com um único elemento correspondente.

---

**Teste 3: `result` com múltiplos elementos**  
**Entrada**: `db.queryByExample(clazz)` retorna um conjunto com vários objetos.  
**Caminho**: 1 → 2 (verdadeiro) → 3 → 2 (verdadeiro) → 3 … (repetição até esgotar os elementos) → 2 (falso) → 4 → F  
**Verificação**: O método retorna uma lista contendo todos os elementos correspondentes.

---

**Teste 4: Exceção ao adicionar elementos**  
**Entrada**: Uma exceção ocorre durante a chamada de `result.next()`.  
**Caminho**: 1 → 2 (verdadeiro) → 3 (exceção ocorre).  
**Verificação**: O método lança uma exceção e não retorna nenhum resultado.

---


