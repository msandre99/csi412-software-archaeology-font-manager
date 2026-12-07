# 9. Uso de inteligência artificial

Uso de IA generativa ao longo do trabalho, da análise do Font Manager e dos exercícios de UML até a implementação experimental do MVP da Issue #275.

> **Princípio adotado:** resposta de IA não é evidência. Tudo o que veio da IA foi conferido frente aos arquivos e ao contexto do repositório do Font Manager, com revisão humana e registro transparente das limitações de ambiente (como o desenvolvimento em Windows sem execução nativa do binário GTK).

## Ferramenta utilizada

Assistente de IA generativa (Gemini), utilizado ao longo do trabalho.

## Objetivo

Usamos a IA como apoio nas etapas do trabalho, dentro dos usos permitidos:

- **compreensão de código:** entender a estrutura de `lib/gtk/font-manager-properties-page.c/.h`, `lib/gtk/font-manager-preview-pane.c` e módulos relacionados;
- **pesquisa e análise:** organizar evidências ligadas à Issue #275 e relacionar conceitos de engenharia de software e UML;
- **definição de escopo e evolução:** estruturar a proposta, o recorte do MVP e a análise de impacto/ética;
- **implementação e testes:** apoio na escrita dos trechos em C/GLib/GTK e na definição de cenários de teste;
- **revisão textual:** organizar e formatar seções da documentação.

## Principais prompts

Os pedidos feitos à IA foram, em geral, destes tipos:

- estruturar a evolução proposta, o MVP, a análise de impacto e a seção de ética no formato do roteiro;
- detalhar onde inserir funções e chamadas (`set_rename_mode`, `font_manager_font_properties_page_cancel_rename`, criação de widgets no `construct_end_child`);
- separar o que entra no MVP do que fica para evoluções futuras (metadados `.ttf`/`.otf`, persistência em Fontconfig/banco e botão direito na lista principal);
- montar o contexto e as funções a serem testadas e revisar cenários de validação de nomes de fontes;
- resolver exercícios de UML com diagramas e justificativas.

## Resultados utilizados

- Estrutura da documentação (`evolucao.md`, `implementacao.md` e `etica.md`) alinhada ao roteiro e aos arquivos reais do Font Manager.
- Trechos de código para `lib/gtk/font-manager-properties-page.h`, `lib/gtk/font-manager-properties-page.c` e `lib/gtk/font-manager-preview-pane.c` (incluindo `is_valid_font_name`, `set_rename_mode`, sinal `font-renamed` e `font_manager_font_properties_page_cancel_rename`).
- Tabela de cenários de teste lógicos e contexto para geração/revisão de testes unitários.
- Resolução e diagramas dos exercícios de UML.

## Resultados descartados

- Sugestões fora do recorte acordado para o MVP inicial (como edição binária de tabelas `.ttf`/`.otf`, persistência definitiva no Fontconfig/SQLite ou mudanças na lista principal neste primeiro passo).
- Afirmações de execução nativa de testes ou binários que não ocorreram no ambiente Windows.
- Respostas genéricas não alinhadas às assinaturas e convenções do código inspecionado do Font Manager.

## Como as informações foram verificadas

- Conferimos os trechos propostos diretamente em relação às estruturas e funções de `font-manager-properties-page.c/.h` e `font-manager-preview-pane.c`.
- Validamos passo a passo os casos de borda da lógica de validação (`NULL`, vazio, espaços, `0x007F`, barras e nomes válidos).
- Registramos explicitamente as limitações do ambiente de desenvolvimento (Windows) e realizamos revisão no Pull Request pela dupla.