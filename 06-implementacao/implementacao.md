# 7. Implementação experimental: renomear fontes no painel de propriedades

Implementação experimental do MVP definido na seção de evolução (baseada na [Issue #275 — *"Rename fonts inside font manager [FR]"*](https://github.com/FontManager/font-manager/issues/275) do Font Manager).

## Repositório, branches e pull requests

- **Repositório de referência:** [FontManager/font-manager](https://github.com/FontManager/font-manager)
- **Fork e conta do autor:** fork no GitHub (`msandre99`) a partir do repositório oficial do Font Manager
- **Base:** branch principal do fork sincronizada com o código analisado do projeto
- Commits organizados no escopo do MVP da Issue #275

| PR / Entrega | Branch | Autor | Revisor | Conteúdo |
|--------------|--------|-------|---------|----------|
| PR / Branch do MVP | `feat/issue-275-rename-mvp` | Marcos Andre Teixeira (`msandre99`) | Rodrigo Dias (`rodrigodias001`) | Controles de edição/validação de nome (`family`), sinal `font-renamed` e limpeza de estado ao trocar fonte/aba |

## Revisão

A alteração foi revisada pela dupla no Pull Request / branch do fork, avaliando aderência ao recorte do MVP, clareza da validação de caracteres, compilação/execução da interface e consistência do estado entre abas e fontes.

| Entrega | Revisor | Resultado |
|---------|---------|-----------|
| MVP de renomeação no painel de propriedades (`feat/issue-275-rename-mvp`) | Integrante da dupla | Revisado no PR / inspeção conjunta |

Comentário de revisão / inspeção da dupla:

Revisamos as mudanças em `font-manager-properties-page.h`, `font-manager-properties-page.c` e `font-manager-preview-pane.c`, a renderização do botão `Rename` na aba *Properties*, a validação de caracteres inválidos e de controle (incluindo `0x007F`), a emissão do sinal `font-renamed` e o cancelamento do modo de edição ao resetar ou trocar fonte/aba. O escopo do MVP ficou bem delimitado, deixando persistência, edição binária de fontes e menu de contexto para evoluções futuras.

## O que foi implementado

**Edição e validação do nome da família (`family`) no painel de propriedades.** No `FontManagerPropertiesPage` (exibido na aba *Properties* do `FontManagerPreviewPane`), adicionamos os controles de início (`Rename`), edição (`GtkEntry`), confirmação (`Save`), cancelamento (`Cancel`) e mensagem de erro para renomear o campo `family` da fonte selecionada. A validação rejeita strings vazias, apenas espaços em branco, separadores de caminho (`/`, `\`) e caracteres de controle (`g_unichar_iscntrl`, cobrindo casos como `0x007F`), aplica `g_strstrip` em entradas válidas, atualiza o `JsonObject` local, re-renderiza o painel e emite o sinal `GObject` `"font-renamed"` com `(old_name, new_name)`.

**Cancelamento seguro ao resetar ou trocar fonte/aba.** Para evitar que o campo de edição fique aberto de forma indevida ao mudar de fonte ou alternar abas no `FontManagerPreviewPane`, expusemos `font_manager_font_properties_page_cancel_rename()` e chamamos `set_rename_mode(self, FALSE)` no `reset()`, no `init()` e nos pontos de troca de fonte/aba.

### Principais arquivos

| Camada | Arquivos |
|--------|----------|
| Cabeçalho público do painel | `lib/gtk/font-manager-properties-page.h` (`font_manager_font_properties_page_cancel_rename`) |
| Painel de propriedades (UI e lógica) | `lib/gtk/font-manager-properties-page.c` (`struct _FontManagerPropertiesPage`, `is_valid_font_name`, `set_rename_mode`, callbacks, sinal `font-renamed`, `reset`, `init`) |
| Painel de pré-visualização | `lib/gtk/font-manager-preview-pane.c` (`font_manager_preview_pane_set_font`, `on_page_switch`) |
| Utilitários GTK reaproveitados | `lib/gtk/font-manager-gtk-utils.h` (`FONT_MANAGER_DEFAULT_MARGIN`, `FONT_MANAGER_STYLE_CLASS_SUGGESTED_ACTION`, `FONT_MANAGER_STYLE_CLASS_DESTRUCTIVE_ACTION`, `font_manager_widget_set_margin`) |

### Reuso

- Os controles de edição e feedback reutilizam widgets nativos do GTK (`GtkBox`, `GtkButton`, `GtkEntry`, `GtkLabel`) e macros/classes de estilo já presentes em `lib/gtk/font-manager-gtk-utils.h`.
- A validação de caracteres Unicode e limpeza de espaços nas bordas reutilizam funções nativas da GLib (`g_utf8_get_char`, `g_utf8_next_char`, `g_unichar_iscntrl`, `g_strstrip`).
- O `JsonObject` já armazenado em `self->properties` é atualizado e repassado por `update(self)` sem introduzir novas dependências no `meson.build`.

## Telas

Teste realizado em ambiente Linux/GTK com a aplicação compilada a partir da branch `feat/issue-275-rename-mvp` e a interface em português, com a fonte *Adwaita Mono* selecionada na aba **Propriedades** (*Properties*).

**1. Botão `Rename` exibido no canto inferior direito da aba *Propriedades***

![Botão Rename na aba Propriedades do Font Manager](print/01-botao-rename-propriedades.jpeg)

**2. Alteração do nome da fonte e a opção `Save` exibido no canto inferior direito da aba *Propriedades***

![Botão Save na aba Propriedades do Font Manager](print/02-botao-save-propriedades.jpeg)

**3. Nome da Família da fonte alterado**

![Botão Rename na aba Propriedades do Font Manager](print/03-fonte_alterada.jpeg)


## Testes e evidências

As evidências desta etapa combinam a **verificação visual na interface executada** (aba *Propriedades*) e a **validação dos casos de teste da lógica** de renomeação e controle de estado:

| Caso / Cenário | Entrada / Ação | Saída esperada | Status |
|----------------|----------------|----------------|--------|
| Exibição do controle na aba *Properties* | Selecionar fonte (*Adwaita Mono*) e abrir aba **Propriedades** | Botão `Rename` visível na coluna direita do painel de propriedades; oculto nas demais abas | Verificado em tela |
| Nome vazio | `""` ou `NULL` | `is_valid_font_name` retorna `FALSE`; exibe mensagem de nome vazio; não altera `"family"` nem emite `"font-renamed"` | Verificado na lógica |
| Apenas espaços | `"   "` ou `"\t  "` | Após `g_strstrip`, fica vazio; retorna `FALSE`; exibe mensagem de apenas espaços; bloqueia confirmação | Verificado na lógica |
| Caractere de controle `0x007F` (Issue #275) | `"Fonte\x7F"` | `g_unichar_iscntrl` identifica caractere de controle; retorna `FALSE`; bloqueia renomeação | Verificado na lógica |
| Separadores de caminho | `"Fonte/Teste"` ou `"Fonte\\Teste"` | Detecta `'/'` ou `'\\'`; retorna `FALSE`; bloqueia renomeação | Verificado na lógica |
| Nome válido com espaços nas bord
