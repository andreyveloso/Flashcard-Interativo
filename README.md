# Flashcards Interativos

Página de estudo com cartões de pergunta e resposta. Clique em um cartão para ver a resposta e clique de novo para voltar à pergunta.

Projeto de estudo feito com HTML, CSS e JavaScript puros, em um único arquivo.

![Três cartões na tela: HTML e JavaScript mostram a pergunta, e CSS, em roxo, mostra a resposta](docs/tela.png)

## Como abrir

Baixe o repositório e abra o `index.html` no navegador. Não precisa instalar nada.

## Como funciona

1. **Dados:** as perguntas e respostas ficam na lista `cards`, dentro do `<script>`.
2. **Montagem:** ao abrir a página, o JavaScript percorre a lista e cria um cartão para cada item.
3. **Clique:** cada cartão liga ou desliga a classe `flipped`.
4. **Troca:** com a classe ligada, o cartão fica roxo e mostra a resposta. Sem ela, volta a ser branco e mostra a pergunta.

Para incluir um cartão, basta acrescentar uma linha à lista:

```js
{ question: "Sua pergunta", answer: "Sua resposta" }
```

## Decisões

| Decisão | O que ela traz |
|---|---|
| HTML, CSS e JavaScript sem bibliotecas | A página abre direto no navegador, sem instalação |
| Tudo em um arquivo | É fácil de ler e compartilhar; se o projeto crescer, vale separar |
| Conteúdo em uma lista, separado da montagem | Dá para mudar as perguntas sem mexer no HTML |
| Uma classe CSS para indicar o estado | A mesma classe define a cor e qual texto aparece |
| Troca de cor em vez de giro 3D | O código fica mais simples, e a cor mostra o que já foi virado |
| Cartões feitos com `button` | Funcionam com mouse, toque e teclado (Tab, Enter e Espaço) |
| Cartões com `flex-wrap` | Eles ficam lado a lado no computador e empilhados no celular |

## Correções feitas

A primeira versão tinha quatro problemas, já resolvidos:

| Problema | Solução |
|---|---|
| Os cartões só respondiam a clique ou toque | As `div` viraram botões, com contorno visível ao navegar pelo teclado |
| O cabeçalho e o rodapé criavam rolagem lateral | `box-sizing: border-box` inclui o espaço interno na largura |
| As respostas encostavam nas bordas do cartão | Espaço interno de 16 px e texto centralizado |
| O rodapé ficava solto em telas altas | A página ocupa no mínimo a altura da tela |

Testado em larguras de 320 a 1440 px, com mouse e teclado.

## Limitações conhecidas

- Os cartões virados voltam ao início quando a página é recarregada.
- Ainda não houve teste com leitor de tela.

## Próximos passos

- Acrescentar mais perguntas.
- Guardar quais cartões já foram virados.
