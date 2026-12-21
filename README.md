# EstagiarIA---Plugin

**lean-skills**

Uma família pequena de skills componíveis para Claude Code.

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
  align-lite/SKILL.md  user-invoked
  code-ladder/SKILL.md model-invoked
  router/SKILL.md      model-invoked
```

## As três skills

### align-lite (user-invoked)

Você chama com `/align-lite` antes de uma mudança maior.
A skill faz poucas perguntas objetivas para alinhar o escopo.
Se o pedido já está claro, ela não pergunta nada e segue.
O objetivo é evitar retrabalho por mal-entendido, não burocratizar tarefas simples.

`disable-model-invocation: true` garante que só o usuário a dispara.

### code-ladder (model-invoked)

O modelo usa esta skill antes de escrever código.
Ela só roda depois de entender o problema e ler o código real que a mudança toca.
Ela pede o método que não erra em silêncio, como o parser da linguagem em vez de
busca de texto. Depois percorre a escada e para no primeiro degrau que resolve:

1. Isso precisa existir?
2. Já existe algo assim neste projeto?
3. A biblioteca padrão da linguagem resolve?
4. Um recurso nativo da plataforma resolve?
5. Uma dependência já instalada resolve?
6. Dá para fazer em poucas linhas, com clareza?
7. Só então, o mínimo necessário, com teste se houver lógica com ramificação.

`user-invocable: false` tira a skill do menu `/`; o modelo a usa pelo `description`.

### router (model-invoked)

O modelo usa esta skill quando a tarefa tem trabalho mecânico: linter,
formatador, testes, contagens, conversões, extração de dados.

- **Execução direta**: um comando ou script curto que já resume o resultado.
- **Conferência na medida do risco**: leve por padrão. Um segundo método
  independente só quando a tarefa grava ou apaga dados, ou quando o método tem
  uma armadilha conhecida.

O que exige julgamento (design, segurança, interpretação) o modelo pensa com cuidado.

Uma versão anterior delegava o trabalho mecânico a um subagente num modelo mais
barato. Em cinco rodadas de testes, sempre com exercícios novos, a delegação
nunca compensou: o modelo principal resolvia cada caso com um comando ou um
script, mais rápido e sem erro. Por isso o subagente saiu do plugin.

## Como se combinam

```
usuário ──/align-lite──► escopo alinhado (ou nenhuma pergunta, se já claro)
                              │
                              ▼
                  modelo principal entende e lê o código
                              │
            ┌─────────────────┴─────────────────┐
            ▼                                   ▼
       code-ladder                            router
  (escolhe a solução mais          (executa o mecânico direto;
   simples que resolve)             confere na medida do risco)
                              │
                              ▼
            modelo principal revisa e decide o resultado final
```

Regra de composição: uma skill user-invoked nunca chama outra skill user-invoked.
`align-lite` pode levar o modelo a usar `code-ladder` e `router`, que são model-invoked.
