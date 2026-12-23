# EstagiarIA---Plugin

**lean-skills**

Uma estagiária cuidadosa para o Claude Code, em uma família pequena de skills componíveis.

> Pergunta em vez de chutar, usa o que a casa já tem, não mexe no que não pediram,
> só diz "pronto" depois de testar e conta o que não conferiu.

| Você quer | Use |
|---|---|
| que ela trabalhe com cuidado na sessão inteira | `/estagiaria` (o modelo também pode ligar sozinho) |
| alinhar uma mudança maior antes de começar | `/align-lite` |
| conferir o trabalho pronto contra o seu pedido | `/review-lite` |

Cada skill tem um propósito único. A meta de cada uma é **fazer só o necessário e
decidir bem**. Economia de tokens é uma consequência, medida depois. Ela nunca é
uma instrução dada ao modelo.

Nenhuma skill deste plugin corta validação, tratamento de erro, segurança,
acessibilidade ou teste para parecer econômica.

## Estrutura

```
.claude-plugin/
  plugin.json          metadados do plugin
  marketplace.json     catálogo para distribuição via marketplace
skills/
  estagiaria/SKILL.md  model-invoked, e você também pode chamar
  align-lite/SKILL.md  user-invoked
  review-lite/SKILL.md user-invoked
```

## As três skills

### estagiaria (model-invoked, e você também pode chamar)

O modelo usa esta skill em tarefas de código. Você também pode ligá-la com
`/estagiaria`. Ela vale para a sessão, até você dizer "pare a estagiaria".

- **Antes de começar**: lê o código e pergunta só o que muda o resultado e o
  projeto não responde, com uma recomendação em cada pergunta.
- **Ao escrever**: usa a primeira opção que resolve, nesta ordem: não escrever
  nada, o que já existe no projeto, a biblioteca padrão, um recurso nativo, uma
  dependência já instalada, poucas linhas claras, o mínimo de código novo.
- **Escopo**: corrige a causa uma vez, e também onde a mesma causa se repete.
  Um erro de outra causa ela conta, mas não conserta.
- **Código que roda de novo**: para com erro claro quando os dados novos deixam
  de ser como o código supõe, em vez de dar um número errado calado.
- **Antes de entregar**: testa, atualiza o README quando a mudança pede e conta
  o que não conferiu.

Ela substitui as skills `code-ladder` e `router`, com as mesmas ideias em um
texto bem mais curto. Nos testes, o texto curto acertou o mesmo que os dois. A
personagem não mudou o resultado; ela está aqui para deixar claro o papel do plugin.

### align-lite (user-invoked)

Você chama com `/align-lite` antes de uma mudança maior.
A skill faz poucas perguntas objetivas para alinhar o escopo.
Se o pedido já está claro, ela não pergunta nada e segue.
O objetivo é evitar retrabalho por mal-entendido, não burocratizar tarefas simples.

`disable-model-invocation: true` garante que só o usuário a dispara.

### review-lite (user-invoked)

Você chama com `/review-lite` quando uma mudança está pronta.
A skill compara a mudança com o que você pediu e aponta, com prova:

- o que faltou;
- o que quebrou;
- a validação, o tratamento de erro ou o teste que se perdeu;
- o que sobrou, ou seja, o que ninguém pediu.

Ela não corrige nada sem você pedir. Os testes e o linter continuam rodando
durante o trabalho, com ou sem revisão.

## Como se combinam

```
usuário ──/align-lite──► escopo alinhado (ou nenhuma pergunta, se já claro)
                              │
                              ▼
                         estagiaria
     (lê, pergunta só o que falta, faz o pedido, testa, conta o que não conferiu)
                              │
                              ▼
usuário ──/review-lite──► lista de problemas confirmados (só quando você chama)
```

Regra de composição: uma skill user-invoked nunca chama outra skill user-invoked.
`align-lite` e `review-lite` podem levar o modelo a usar `estagiaria`, porque o
modelo também pode usá-la sozinho.
