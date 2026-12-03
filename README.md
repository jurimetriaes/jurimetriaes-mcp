# JurimetriaES — MCP, Gemini CLI e plugin do Claude Code

O JurimetriaES leva a jurisprudência criminal do Tribunal de Justiça do Espírito Santo (TJES) a assistentes que falam MCP: busca de precedentes, leitura de acórdãos, conferência de citações, leis e súmulas e perfis de desembargadores.

O servidor remoto é `https://jurimetriaes.com/mcp` (HTTPS, Streamable HTTP). O acesso pede conta no JurimetriaES. As ferramentas disponíveis dependem do plano da conta. Todas só leem: nenhuma grava, apaga ou envia algo em nome do usuário. O conteúdo está em português do Brasil. Os acórdãos consultados são públicos e podem citar dados pessoais de partes.

Este repositório contém só os manifestos de instalação e uma skill de uso. O código do servidor não está aqui.

Documentação: https://jurimetriaes.com/mcp-agentes  
Privacidade: https://jurimetriaes.com/privacidade  
Termos: https://jurimetriaes.com/termos  
Suporte: suporte@jurimetriabr.com

## Gemini CLI

O manifesto `gemini-extension.json` está na raiz. Com o repositório público e o tópico `gemini-cli-extension`, a galeria do Gemini CLI pode indexar a extensão após uma tag de versão.

Instalação direta:

```
gemini extensions install https://github.com/jurimetriaes/jurimetriaes-mcp
```

## Claude Code

O plugin declara o servidor MCP em `.claude-plugin/plugin.json`. Para carregar a partir deste repositório:

```
claude plugin marketplace add jurimetriaes/jurimetriaes-mcp
claude plugin install jurimetriaes@jurimetriaes
```

Na primeira conexão, o Claude Code abre o login do JurimetriaES.

O envio ao diretório oficial de plugins da Anthropic (claude.ai/directory/manage, tipo Plugin bundle) usa este mesmo repositório, com o plugin na raiz. O conector MCP remoto já está listado em https://claude.ai/directory/jurimetriaes.

## Outros clientes MCP

```
claude mcp add --transport http jurimetria https://jurimetriaes.com/mcp
```

No Gemini, no Grok ou em outro cliente compatível, a URL do servidor é a mesma: `https://jurimetriaes.com/mcp`.

## Licença

MIT. Ver `LICENSE`.
