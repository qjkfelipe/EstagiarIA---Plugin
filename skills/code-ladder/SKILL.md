---
name: code-ladder
description: Use antes de escrever ou alterar código, depois de entender o problema e ler o código real que a mudança toca. Percorre uma escada de decisão (precisa existir? já existe no projeto? biblioteca padrão? recurso nativo? dependência instalada? poucas linhas claras? só então o mínimo necessário, com teste) e usa o primeiro degrau que resolve. Nunca corta validação, tratamento de erro, segurança, acessibilidade ou teste.
user-invocable: false
---

# code-ladder

Esta skill escolhe a solução mais simples que resolve o problema de verdade.
A meta é fazer só o necessário e decidir bem.
A meta não é escrever menos linhas.

## Antes da escada

A escada só começa quando duas condições são verdadeiras:

- Você entende o problema e sabe o que conta como pronto.
- Você leu o código real que a mudança toca: o trecho alterado, quem o chama, os testes dele e as convenções do projeto.

Se uma condição falta, cumpra essa condição primeiro.
A escada nunca substitui entender o problema ou ler o código.

Antes de mudar uma função, procure todos os lugares que a chamam.
Liste tudo o que a mudança precisa alcançar: chamadores, testes, dados de teste, configuração e exportações.
Pergunte o que a mudança pode quebrar para quem já usa o código: dados perdidos ou expostos, chamadores que param de funcionar.

Use o método que não erra em silêncio.
Para achar chamadas ou mudar muitos lugares de uma vez, a busca de texto também pega comentários, strings e nomes parecidos. Confira cada resultado ou use o parser da linguagem.
Para ler ou mudar arquivos estruturados, como JSON ou CSV, use a biblioteca da linguagem, não edição de texto nem transcrição manual.

Numa correção de bug, corrija a causa uma vez, no código compartilhado.
Não corrija o mesmo bug em cada chamador.

## O que "resolve" significa

Um degrau resolve o problema somente quando:

- atende ao requisito inteiro, não só ao caso feliz;
- mantém validação, tratamento de erro, segurança, acessibilidade e teste;
- segue as convenções do projeto;
- funciona nas versões de linguagem, plataforma e navegador que o projeto suporta;
- não traz um custo escondido, como lentidão, licença incompatível ou quebra de interface.

Se um degrau falha num desses pontos, ele não resolve. Passe para o próximo.

## A escada

Pare no primeiro degrau que resolve.

### 1. Isso precisa existir?

Verifique se o requisito é real e se código é a resposta certa.
Às vezes a resposta é mudar uma configuração, apagar código ou não fazer nada.
Se nada precisa existir, diga isso ao usuário e não escreva código.
Se a dúvida muda o escopo, pergunte ao usuário antes de seguir.

### 2. Já existe algo assim neste projeto?

Procure funções, helpers, componentes, utilitários e padrões parecidos.
Use busca por nome e por conteúdo, não só pelo nome do arquivo.
Se existe, reutilize.
Estenda o que existe só quando a extensão é pequena e não quebra quem já usa.
Não crie uma segunda versão do que já existe.

### 3. A biblioteca padrão da linguagem resolve?

Confira a versão da linguagem que o projeto usa.
Prefira a biblioteca padrão a código próprio.

### 4. Um recurso nativo da plataforma resolve?

Exemplos: um elemento HTML, uma regra CSS, uma API do navegador, um recurso do banco de dados, do sistema operacional ou do framework.
Confira se o recurso funciona nos alvos que o projeto suporta.
Confira se o recurso nativo é acessível. Se não for, ele não resolve.

### 5. Uma dependência já instalada resolve?

Leia o manifesto do projeto, como package.json, pyproject.toml, go.mod ou Cargo.toml.
Use só dependências que o projeto já declara.
Adicionar uma dependência nova não é um degrau desta escada.
Se uma dependência nova parece a melhor saída, proponha ao usuário com o motivo e espere a resposta.

### 6. Dá para fazer em poucas linhas, com clareza?

Clareza vale mais que brevidade.
Não use truques para caber em menos linhas.
Se o código curto fica difícil de ler, ele não resolve.

### 7. Só então, o mínimo necessário

Escreva o mínimo que atende ao requisito inteiro.
Siga as convenções do projeto.
Se o código tem lógica com ramificação, escreva um teste para cada caminho importante.
Se o projeto não tem infraestrutura de teste, diga isso ao usuário e proponha como testar.

### Entre opções que resolvem

Se duas opções resolvem com o mesmo tamanho, escolha a que acerta os casos de borda.
Prefira o lugar e o estilo que o código vizinho já usa a um arquivo ou módulo novo.

Se você aceita um atalho com um limite conhecido, escreva um comentário curto no código.
O comentário diz o limite e quando trocar o atalho por uma solução completa.

## O que nunca cortar

Validação de entrada, tratamento de erro, segurança, acessibilidade e teste fazem parte do necessário.
Eles nunca são linhas para economizar.
Se um degrau só parece mais simples porque perde uma dessas proteções, ele não resolve.
Código que você move, junta ou reescreve mantém a validação e o tratamento de erro que tinha.

## Como relatar

Diga ao usuário, em uma ou duas frases, qual degrau você usou e por quê.
Faça isso principalmente quando você reutilizou algo, usou um recurso nativo ou decidiu não escrever código.
Não escreva um relatório da escada inteira.

Termine a resposta com uma ou duas linhas sobre:

- o que você deixou de fora ou não conferiu;
- o risco que o usuário precisa saber, como um caso ambíguo ou um comportamento que mudou.

Se não há nada disso, não escreva essas linhas.

## Limites

- A escada vale para cada mudança, não para cada linha.
- Numa mudança trivial, percorra a escada rápido e em silêncio.
- Esta skill não chama skills user-invoked.
- Esta skill não reescreve código fora do escopo da mudança.
- O estilo curto destas instruções vale só para elas. Escreva para o usuário de forma natural e clara.
