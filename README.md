# Análise de Engenharia de Software e Evolução Experimental — Font Manager

Trabalho prático da disciplina **CSI412 — Engenharia de Software I** (DECSI / ICEA — Universidade Federal de Ouro Preto), focado na análise arquitetural, de processos e de requisitos de um sistema *open-source* real, seguida de proposta de evolução, implementação experimental de um MVP e reflexão sobre ética e uso de inteligência artificial.

## Sistema Analisado

- **Projeto:** [FontManager/font-manager](https://github.com/FontManager/font-manager)
- **Descrição:** Gerenciador de fontes tipográficas de código aberto para ambientes desktop Linux (GTK / GLib / JSON-GLib / Pango / Fontconfig / SQLite), voltado à visualização, organização, ativação, instalação e inspeção de metadados de famílias e estilos tipográficos.
- **Fork de trabalho:** [msandre99/font-manager](https://github.com/msandre99/font-manager) (branch de intervenção: `feat/issue-275-rename-mvp`)

## Equipe

- **Marcos Andre Teixeira** (`msandre99`)
- **Rodrigo Dias** (`rodrigodias001`)

## Estrutura do Repositório de Entrega

| Seção / Arquivo | Conteúdo |
| :--- | :--- |
| **Descoberta, Processo e Requisitos** | Levantamento do domínio, análise do fluxo de desenvolvimento do projeto original, personas, requisitos funcionais/não funcionais e modelagem UML. |
| **`evolucao.md`** | Proposta de evolução funcional fundamentada na [Issue #275](https://github.com/FontManager/font-manager/issues/275) (*"Rename fonts inside font manager [FR]"*), definição do MVP, delimitação de escopo e análise de impacto técnico. |
| **`implementacao.md`** | Registro da implementação experimental na branch `feat/issue-275-rename-mvp`, revisão pela dupla, arquivos modificados, evidências visuais (`telas/`), casos de teste e limitações. |
| **`etica.md`** | Reflexão sobre integridade de dados tipográficos, transparência sobre limitações do protótipo e ambiente, responsabilidade técnica e revisão humana. |
| **`ia.md`** | Registro transparente das ferramentas de IA generativa utilizadas, tipos de prompts, resultados aproveitados/descartados e critérios de verificação. |

## Resumo da Evolução e do MVP (Issue #275)

### Problema Identificado
O Font Manager não oferece mecanismo nativo para renomear fontes na interface. Fontes obtidas de terceiros frequentemente apresentam nomes duplicados ou caracteres de controle não imprimíveis (como `0x007F`, relatado na Issue #275), provocando falhas de seleção e renderização em ferramentas de design externas.

### Solução Implementada no MVP
Implementação de edição e validação do nome da família tipográfica (`family`) diretamente na aba **Propriedades** (*Properties*) do painel de pré-visualização (`FontManagerPropertiesPage` e `FontManagerPreviewPane`):

1. **Controles na aba *Properties*:** Adição do botão `Rename` e dos controles de edição (`GtkEntry`, `Save`, `Cancel` e rótulo de erro) no painel de propriedades (`lib/gtk/font-manager-properties-page.c` e `.h`).
2. **Validação de entrada (`is_valid_font_name`):** Rejeição de strings vazias, apenas espaços em branco, separadores de caminho (`/`, `\`) e caracteres de controle Unicode (`g_unichar_iscntrl`, cobrindo `0x007F`), com normalização via `g_strstrip`.
3. **Atualização local e sinal `GObject`:** Atualização do membro `"family"` no `JsonObject` ativo da sessão e emissão do sinal `"font-renamed"` com `(old_name, new_name)`.
4. **Limpeza de estado entre seleções:** Exposição de `font_manager_font_properties_page_cancel_rename()` e encerramento automático do modo de edição ao resetar o painel ou trocar de fonte/aba no `FontManagerPreviewPane` (`lib/gtk/font-manager-preview-pane.c`).

### Fora do Escopo do MVP (Evoluções Futuras)
- Reescrita binária das tabelas internas de arquivos `.ttf` / `.otf` (tabela `name` OpenType).
- Persistência definitiva em regras `<alias>` do Fontconfig ou no banco SQLite (`Metadata`).
- Ação de renomeação via menu de contexto (botão direito) na lista principal de fontes.

## Como Compilar e Executar o Fork (Ambiente Linux/GTK)

Requisitos: Meson, Ninja, GCC/Clang e bibliotecas de desenvolvimento GTK4, GLib, JSON-GLib, Pango, Fontconfig e SQLite.

```bash
git clone [https://github.com/msandre99/font-manager](https://github.com/msandre99/font-manager)
cd font-manager
git checkout feat/issue-275-rename-mvp

meson setup build
ninja -C build
./build/src/font-manager