---
name: jurimetriaes
description: Pesquisa jurisprudência penal e cível, confere citações de processos, leis, súmulas e temas, e mostra como cada desembargador e cada câmara decidem, com as ferramentas do JurimetriaES. Usar quando o pedido envolver precedentes, conferência de citação, taxa de resultado ou perfil de julgador.
---

# JurimetriaES

As ferramentas do JurimetriaES consultam um acervo de acórdãos do Tribunal de Justiça do Espírito Santo, em duas
matérias: penal e cível. Todas só leem. O que cada ferramenta libera depende do plano da conta.

Regra de ouro: nenhum acórdão, súmula, tema ou artigo é citado sem ter passado por uma ferramenta. Se a ferramenta não
achou, dizer que não achou; nunca completar de memória.

## Qual matéria

- Ao anotar o pedido, anotar também a área do direito: penal ou cível. Essa área decide o acervo e as ferramentas de
  todas as chamadas da pesquisa.
- Se a pergunta não deixar claro, deduzir pelo assunto (crime, pena, prisão: penal; contrato, consumo, indenização,
  família: cível) e dizer na resposta qual área foi assumida; na dúvida real, perguntar antes de pesquisar.
- Penal é o padrão das ferramentas (o campo `ramo` vem como criminal quando não é passado).
- Matéria cível (consumo, contratos, bancário, família, posse, saúde, responsabilidade civil, fazenda pública e as
  demais áreas): passar `ramo="civel"` nas ferramentas que aceitam o campo.
- No cível, a classe é o código da classe cível e o filtro de área (bancário, consumidor, saúde e as demais) é
  opcional; a lista dos dois sai de `opcoes`.
- `buscar_por_quantidade` e `parecidos` são só do penal.

## Ferramentas

- `conferir_acordao`: confere pelo número se o acórdão existe (penal ou cível) e traz classe, órgão, relator, data e
  resultado. Fora do acervo, consulta o próprio tribunal.
- `verificar_citacoes`: confere de uma vez as citações de um texto (processos, súmulas, temas e artigos de lei).
- `buscar_normas` e `ler_norma`: leis, súmulas e temas do STF e do STJ, com o texto vigente e o que foi revogado ou
  cancelado.
- `opcoes`: os valores dos filtros (classes, áreas, câmaras, relatores, assuntos).
- `buscar_jurisprudencia`: precedentes em cartões, com quem ganhou e o trecho que responde ao pedido.
- `ler_acordao`: lê processos pelo número (resumo, ementa, inteiro teor ou só o trecho sobre o pedido).
- `parecidos`: acórdãos penais parecidos com um processo.
- `buscar_por_quantidade`: acórdãos penais pelo peso da droga apreendida.
- `perfil_desembargador`: como um relator decide numa classe, comparado com a câmara.
- `contar`: taxa de resultado num recorte (classe, área, assunto, relator, câmara, período); no cível, também por
  assunto ou por comarca.
- `meu_plano`: plano da conta, limites e uso recente.

## Ordem de trabalho

1. Número de processo no pedido: começar por `conferir_acordao`.
2. Texto com citações: `verificar_citacoes` com o texto inteiro.
3. Pesquisa por tema: `buscar_jurisprudencia` com a classe, o pedido e os sinônimos como a ementa diria; filtro de
   relator, câmara ou assunto só quando o pedido trouxer.
4. Ler o acórdão só quando o cartão não bastar, e de preferência só o trecho sobre o pedido.
5. Taxa de resultado ou tendência de um julgador: `contar` ou `perfil_desembargador`, com a classe certa; dizer o
   tamanho da amostra junto da taxa.
6. Recusa por plano ou limite: dizer o que `meu_plano` mostrar, sem inventar saída.

## Cuidados

- Afirmar só o que foi lido; o que não foi lido fica como não conferido.
- Os acórdãos são públicos e podem citar dados pessoais de partes: não repetir dado pessoal além do necessário.
- A resposta é material de apoio; a peça e a estratégia continuam do advogado responsável.
