---
name: correcao-portugues
description: Corrige ortografia, gramática e formatação de links em arquivos em português, preservando o estilo pessoal e o sentido original.
---

# Correção de textos em português

Use este skill quando o usuário pedir a revisão ou correção de um arquivo escrito em português.

## Regras

- Leia o arquivo completo antes de editar e preserve sua estrutura, seu formato e sua voz autoral.
- Corrija ortografia, acentuação, pontuação, concordância, regência, colocação pronominal e erros claros de digitação.
- Preserve palavras, expressões coloquiais, humor, opiniões e escolhas de estilo quando não prejudicarem a compreensão.
- Não reescreva frases apenas para deixá-las mais formais ou diferentes. Altere a redação somente quando houver erro ou quando o sentido estiver comprometido.
- Não invente fatos, valores, fontes, nomes ou informações que não estejam no arquivo.
- Mantenha títulos, listas, tabelas, frontmatter, componentes e demais estruturas do formato original.
- Em Markdown ou MDX, use elementos HTML `<a>` para links externos, com `target="_blank"` e `rel="noopener noreferrer"`. Não use links no formato `[texto](URL)` quando o link precisar abrir em uma nova aba.
- Converta URLs soltas em elementos `<a>` com um texto descritivo curto, sem alterar a URL.
- Preserve atributos necessários de componentes e elementos HTML quando eles forem indispensáveis ao funcionamento do arquivo.
- Use acentuação e capitalização coerentes em nomes próprios, topônimos e termos estrangeiros, sem traduzir nomes.
- Evite comentários no texto revisado. Se houver uma dúvida factual ou um trecho que exija decisão do autor, não faça uma alteração especulativa: informe a dúvida ao final.

## Processo

1. Identifique o formato e as regras locais do projeto.
2. Leia o arquivo inteiro e faça uma lista mental dos padrões de erro recorrentes.
3. Faça uma única edição coerente, mantendo quebras de parágrafo e organização sempre que possível.
4. Verifique se nenhum link foi quebrado, se a sintaxe do formato continua válida e se nenhum conteúdo foi inventado.
5. Execute a validação mínima disponível para o tipo de arquivo, como lint, build ou verificação de conteúdo.
6. Resuma as alterações e destaque pendências que dependem do autor, sem apresentar uma revisão estilística como se fosse uma correção obrigatória.
