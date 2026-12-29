# EstagiarIA

Plugin **lean-skills**: uma estagiária cuidadosa para o Claude Code.

> Pergunta em vez de chutar, usa o que a casa já tem, não mexe no que não pediram,
> só diz "pronto" depois de testar e conta o que não conferiu.

| Você quer | Digite |
|---|---|
| que ela trabalhe com cuidado na sessão inteira | `/lean-skills:estagiaria` |
| alinhar uma mudança maior antes de começar | `/lean-skills:align-lite` |
| conferir o trabalho pronto contra o seu pedido | `/lean-skills:review-lite` |

## Instalação

### Pelo chat, em qualquer versão do Claude Code

Cole esta mensagem no chat e aprove o comando quando o Claude pedir:

```text
Instale o plugin lean-skills: rode `claude plugin install lean-skills --marketplace qjkfelipe/EstagiarIA---Plugin`. Se o comando `claude` não existir, use o executável indicado na variável de ambiente CLAUDE_CODE_EXECPATH.
```

A segunda frase serve para o aplicativo de desktop, onde o comando `claude` pode não
estar disponível no terminal.

### Pelo chat, com o Claude Code aberto no terminal

```text
/plugin install lean-skills --marketplace qjkfelipe/EstagiarIA---Plugin
```

### Direto no terminal, sem abrir o Claude Code

```text
claude plugin install lean-skills --marketplace qjkfelipe/EstagiarIA---Plugin
```

### Depois de instalar

1. Abra uma conversa nova. No terminal, `/reload-plugins` também serve.
2. Digite `/lean-skills` e veja se os três comandos aparecem.

O plugin fica disponível em todos os seus projetos. Ele só tem instruções em texto:
não inclui hooks, servidores nem programas. Você precisa do Git instalado e do Claude
Code 2.1.292 ou mais novo.

### Atualizar e remover

```text
claude plugin marketplace update lean-skills-marketplace
claude plugin update lean-skills@lean-skills-marketplace
```

```text
claude plugin uninstall lean-skills@lean-skills-marketplace
claude plugin marketplace remove lean-skills-marketplace
```

## As funções

### `/lean-skills:estagiaria`: trabalhar com cuidado

Liga o modo de trabalho da estagiária. Você pode chamar com uma tarefa ou sem nada.
O Claude também pode ligar sozinho quando a tarefa envolve código.

```text
/lean-skills:estagiaria crie um script que soma as vendas por loja; vou rodar todo mês
```

O que ela faz:

- **Pergunta antes de chutar.** Se falta uma regra, um valor, um formato ou um destino
  que muda o resultado, ela faz até três perguntas de uma vez, com uma recomendação em
  cada uma. O que o projeto já responde, ela não pergunta.
- **Escolhe a solução mais simples que atende ao pedido inteiro.** A ordem é: não
  escrever nada, o que já existe no projeto, a biblioteca padrão, um recurso nativo da
  plataforma, uma dependência já instalada, poucas linhas claras, o mínimo de código novo.
- **Faz só o que foi pedido.** Se o mesmo erro se repete em outro lugar pela mesma causa,
  ela corrige lá também e avisa. Se acha um erro de outra causa, conta e não mexe.
- **Pede licença para dependência nova.** Só adiciona com o seu "sim".
- **Protege código que roda de novo.** Quando os dados novos deixam de ser como o código
  supõe, ele deve parar com erro claro, em vez de dar um número errado sem aviso.
- **Testa e presta contas.** Escreve testes, atualiza o README do projeto quando a
  mudança pede e termina dizendo o que ficou de fora e o que não conferiu.

Para desligar, escreva `pare a estagiaria`.

**Dica:** se o código vai rodar mais de uma vez, diga isso no pedido. A proteção dos
dados novos depende de ela saber.

### `/lean-skills:align-lite`: alinhar antes de começar

Use antes de uma mudança maior ou quando o pedido ainda está vago. Só você chama.

```text
/lean-skills:align-lite adicione exportação ao relatório de clientes
```

O que ela faz:

1. Lê o pedido e o código que ele toca.
2. Pergunta só o que muda o resultado: no máximo três perguntas, com opções e uma
   recomendação. Se o pedido já está claro, não pergunta nada.
3. Escreve um resumo curto: o que vai ser feito, o que fica de fora, como saber que está
   pronto e o que foi assumido.
4. Começa o trabalho. Só pede confirmação se a mudança for arriscada ou irreversível.

### `/lean-skills:review-lite`: conferir o trabalho pronto

Use quando a mudança estiver pronta. Só você chama.

```text
/lean-skills:review-lite
/lean-skills:review-lite o pedido era: exportar os clientes ativos em CSV
```

Sem texto, ela revisa as mudanças sem commit. Se não houver nenhuma, revisa os commits do
branch. Ela procura, nesta ordem:

1. **Faltou:** o que você pediu e não foi feito.
2. **Quebrou:** um bug ou algo que parou de funcionar.
3. **Perdeu proteção:** validação, tratamento de erro, segurança, acessibilidade ou teste
   que sumiu ou que falta.
4. **Sobrou:** o que ninguém pediu.

Cada problema vem com o arquivo, a linha, a prova e a correção sugerida. O que ela não
conseguiu provar aparece como "não confirmado". Ela não muda nada sem você pedir.

**Dica:** para uma revisão mais imparcial, chame em uma conversa nova e escreva o pedido
original junto.

## Um dia de uso

```text
/lean-skills:align-lite   →  escopo combinado
        ↓
estagiaria                →  faz, testa e conta o que não conferiu
        ↓
/lean-skills:review-lite  →  lista de problemas, só quando você chama
```

Você não precisa usar as três. Em tarefas pequenas, a `estagiaria` basta.

## O que os testes mostraram

Foram testes pequenos, em projetos criados para isso, com uma execução por caso.

- **Pedidos vagos:** o Haiku sem as regras inventou uma regra de desconto e implementou.
  Com elas, perguntou. O Opus perguntou nos dois casos.
- **Código que roda todo mês:** com a regra dos dados novos, o Haiku pegou 6 de 8 mudanças
  perigosas nos dados, contra 3 de 8 sem ela. O Opus pegou 8 de 8 nos dois casos.
- **Revisão:** a `review-lite` achou os 8 problemas plantados, e um simples "revise a
  mudança" com o pedido junto também achou. O que ela acrescenta é o formato, a prova e a
  comparação com o pedido.

O maior ganho apareceu no Haiku. As skills foram testadas como texto; notebooks, PySpark
e Databricks ainda não foram testados.

## Princípios

- A meta de cada skill é **fazer só o necessário e decidir bem**. Economia de tokens é
  uma consequência, nunca uma instrução dada ao modelo.
- Nenhuma skill corta validação, tratamento de erro, segurança, acessibilidade ou teste
  para parecer econômica.
- Uma skill que só o usuário chama nunca chama outra do mesmo tipo.

## Para quem desenvolve

```text
.claude-plugin/
  plugin.json            metadados do plugin
  marketplace.json       catálogo usado na instalação
skills/
  estagiaria/SKILL.md    o modelo ou você pode chamar
  align-lite/SKILL.md    só você pode chamar
  review-lite/SKILL.md   só você pode chamar
```

- **Testar sem instalar:** na pasta do repositório, `claude --plugin-dir .`
- **Validar:** `claude plugin validate .`
- **Publicar uma mudança:** suba a `version` em `plugin.json` e em `marketplace.json`.
  Com a mesma versão, quem já instalou não recebe a mudança.
