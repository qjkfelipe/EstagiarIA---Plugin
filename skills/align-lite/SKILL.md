---
name: align-lite
description: Antes de uma mudança maior, faz poucas perguntas objetivas para alinhar o que precisa ser feito. Se o pedido já está claro, não pergunta nada e segue direto. Use quando o usuário pedir para alinhar uma tarefa antes de começar.
disable-model-invocation: true
argument-hint: "[descrição da tarefa]"
---

# align-lite

Esta skill alinha o que precisa ser feito antes de uma mudança maior.
A meta é fazer só o necessário e decidir bem.
Ela evita retrabalho por mal-entendido.
Ela não existe para burocratizar tarefas simples.

## Entrada

O pedido é: $ARGUMENTS

Se o pedido estiver vazio, use a última tarefa que o usuário descreveu na conversa.
Se não houver tarefa nenhuma, peça ao usuário que descreva a tarefa. Pare aí.

## Passo 1: entenda antes de perguntar

Leia o pedido inteiro.
Leia os arquivos e o código que o pedido cita ou que a mudança vai tocar.
Leia só o suficiente para saber o que a mudança envolve.
Não pergunte nada que você pode descobrir lendo o projeto.

## Passo 2: decida se precisa perguntar

Uma dúvida merece pergunta somente quando a resposta muda o que você vai fazer.
Estes casos merecem pergunta:

- O pedido tem duas leituras, e cada leitura leva a um resultado diferente.
- O escopo não está claro: não se sabe o que entra e o que fica de fora.
- O critério de pronto não está claro.
- A mudança apaga dados, quebra uma interface pública ou afeta outras pessoas.
- O pedido não diz o formato, o destino ou o público do resultado, e o projeto não decide isso.
  Exemplo: "adicione exportação" sem dizer o formato nem para onde o arquivo vai.

Estes casos não merecem pergunta:

- O projeto já tem um padrão claro para o detalhe.
- A escolha é interna e fácil de mudar depois.
- A pergunta só confirma o que o usuário já disse.

Uma escolha não é fácil de mudar depois quando ela cria uma interface nova,
adiciona uma dependência ou define um formato que outras pessoas vão usar.
Nesses casos, pergunte em vez de escolher sozinho.

Se nenhuma dúvida muda o resultado, não pergunte nada. Vá para o passo 4.

## Passo 3: pergunte pouco e bem

Faça no máximo três perguntas, todas de uma vez.
Cada pergunta trata de uma dúvida só.
Ofereça opções concretas quando for possível.
Diga qual opção você recomenda e por quê, em uma frase.
Diga o que você vai fazer se o usuário não tiver preferência.

Se a ferramenta AskUserQuestion estiver disponível, use-a.
Se não estiver, escreva as perguntas numa lista curta.

Espere as respostas. Não comece a mudança antes delas.
Se uma resposta abrir uma nova dúvida que muda o resultado, faça mais uma rodada curta.
Se não abrir, siga.

## Passo 4: registre o alinhamento e siga

Escreva um resumo curto com:

- o que vai ser feito;
- o que fica de fora;
- como saber que está pronto;
- as premissas que você assumiu.

Se o pedido já estava claro, o resumo pode ter uma ou duas linhas.
Depois do resumo, comece o trabalho.
Não peça confirmação do resumo.
A exceção é uma mudança arriscada ou irreversível: nesse caso, peça um "sim" antes de agir.

## Limites

- Esta skill não substitui ler o código. Ela vem depois da leitura.
- Esta skill não chama outra skill user-invoked.
- As skills model-invoked deste plugin, como code-ladder e router, continuam valendo durante o trabalho.
- O alinhamento nunca reduz validação, tratamento de erro, segurança, acessibilidade ou teste.
- Se o usuário pedir para pular uma dessas proteções, diga o risco em uma frase e registre isso no resumo.
- O estilo curto destas instruções vale só para elas. Escreva para o usuário de forma natural e clara.
