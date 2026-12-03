---
name: jurimetriaes
description: Consulta jurisprudência criminal do TJES, confere citações e mostra o perfil de relatores, usando as ferramentas do JurimetriaES.
---

# JurimetriaES

Usar as ferramentas MCP do JurimetriaES para consulta à jurisprudência criminal do Tribunal de Justiça do Espírito Santo. Não inventar acórdão, súmula, tema ou artigo. Tudo que for citado precisa ter sido conferido por uma ferramenta.

O servidor está em `https://jurimetriaes.com/mcp`. O acesso pede conta no JurimetriaES; o que cada ferramenta libera depende do plano. Todas só leem.

## Ferramentas

- `conferir_acordao`: confere pelo número se o acórdão existe e traz classe, órgão, relator, data, resultado e o link.
- `buscar_normas`: busca leis e súmulas ou temas do STF e do STJ pelo assunto.
- `ler_norma`: texto vigente de artigo, súmula ou tema, com revogação ou cancelamento.
- `verificar_citacoes`: confere de uma vez as citações de um texto.
- `opcoes`: valores dos filtros da busca de jurisprudência numa classe.
- `buscar_jurisprudencia`: precedentes do TJES criminal, em cartões, com quem ganhou e o trecho que responde.
- `ler_acordao`: lê até alguns processos (resumo, ementa, inteiro teor ou frases do voto sobre o pedido).
- `parecidos`: acórdãos parecidos com um processo.
- `perfil_desembargador`: como um relator decide numa classe, comparado com a câmara.
- `contar`: números do acervo num recorte.
- `meu_plano`: plano da conta, limites e uso recente.

## Ordem de trabalho

1. Se o pedido trouxer número de processo, começar por `conferir_acordao`.
2. Se trouxer citações de lei, súmula ou tema, usar `verificar_citacoes` ou `ler_norma`.
3. Para pesquisa por tema, usar `opcoes` quando ajudar a filtrar, depois `buscar_jurisprudencia`.
4. Só ler o inteiro teor quando o cartão ou a ementa não bastar.
5. Para tese de um relator, usar `perfil_desembargador` com a classe certa.
6. Se uma ferramenta recusar por plano ou limite, informar o que `meu_plano` mostrar, sem inventar solução.

Os acórdãos são públicos e podem citar dados pessoais de partes. Não repetir dado pessoal além do necessário para responder ao pedido.

Documentação: https://jurimetriaes.com/mcp-agentes




























