# JurimetriaES

Plugin que leva ao Claude a jurisprudência do acervo do JurimetriaES, penal e cível: busca de precedentes, leitura de
acórdãos, conferência de citações de processos, leis, súmulas e temas, e o perfil de como cada desembargador e cada
câmara decidem.

## Exemplos de pedido

- «Preciso de HC por excesso de prazo na prisão preventiva: o réu está preso há mais de um ano sem audiência. Como as
  câmaras decidem?»
- «O banco negativou meu cliente por uma dívida que ele já tinha pago. Há precedentes na apelação reconhecendo dano
  moral?»
- «Como o desembargador Robson Luiz Albanez decide as apelações cíveis da área bancária, comparado com a câmara dele?»

## O que o plugin contém

- Uma skill de uso, que ensina a ordem de trabalho: conferir antes de citar, buscar com os termos da ementa, ler só o
  trecho necessário e dizer o tamanho da amostra junto de qualquer taxa.
- A ligação com o servidor remoto do JurimetriaES, que tem as ferramentas de consulta. O código do servidor não está
  neste repositório.

## Como funciona a conexão

O próprio Claude faz a conexão com o servidor do JurimetriaES e abre a tela de entrada na primeira vez. É preciso ter
conta no JurimetriaES; as ferramentas liberadas dependem do plano da conta.

## O que é enviado e para onde

- O plugin envia ao servidor do JurimetriaES só o que a consulta precisa: o pedido de pesquisa, os números de processo
  e os textos que o usuário mandar conferir.
- O servidor identifica a conta pela entrada feita na primeira conexão e conta o uso para os limites do plano.
- Todas as ferramentas só leem: nenhuma grava, apaga ou envia algo em nome do usuário.
- Para conferir um número de processo que não está no acervo, o servidor consulta a página pública de jurisprudência
  do próprio tribunal com esse número. Fora isso, a consulta não sai do JurimetriaES.
- Os acórdãos consultados são públicos e podem citar dados pessoais de partes.
- O conteúdo está em português do Brasil.

Como os dados são tratados: [política de privacidade](https://jurimetriaes.com/privacidade).
Condições de uso: [termos](https://jurimetriaes.com/termos).
Documentação e ajuda: [detalhes do servidor](https://jurimetriaes.com/mcp-detalhes).

## Licença

MIT. Ver o arquivo de licença deste repositório.
