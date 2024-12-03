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
