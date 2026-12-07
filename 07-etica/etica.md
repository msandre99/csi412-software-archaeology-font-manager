# 8. Ética e responsabilidade

Evidências conferidas no repositório [FontManager/font-manager](https://github.com/FontManager/font-manager) (Issue #275) e nos arquivos inspecionados (`lib/gtk/font-manager-properties-page.c`, `lib/gtk/font-manager-properties-page.h`, `lib/gtk/font-manager-preview-pane.c`, `lib/fontconfig/font-manager-fontconfig.c` e `lib/fontconfig/font-manager-alias.c`).

## 8.1 Integridade de dados, nomes de fontes e o que o MVP realmente altera

### O problema

Fontes tipográficas são componentes compartilhados do sistema operacional e de ferramentas de criação. Quando um arquivo de fonte ou seus metadados contêm nomes inválidos, duplicados ou caracteres de controle não imprimíveis (como `0x007F`, relatado na Issue #275), o problema não fica restrito a uma janela: pode causar exibição incorreta, conflitos de seleção em softwares externos (como editores gráficos/design) ou falhas de interpretação ao ler atributos como `family` e `style`.

Ao mesmo tempo, existe um risco de **falsa expectativa sobre o alcance da edição**: alterar um rótulo ou nome em memória/interface não reescreve automaticamente as tabelas binárias internas do arquivo tipográfico (`.ttf`/`.otf`) nem modifica de forma definitiva as regras do sistema (`fontconfig` / banco `Metadata`). Se o usuário acreditar que renomear na interface alterou permanentemente o arquivo original ou o sistema inteiro, pode tomar decisões baseadas em um estado apenas temporário ou parcial.

### A responsabilidade do engenheiro

- **Validar entradas antes de aceitar alterações.** Rejeitar strings vazias, apenas espaços em branco, separadores de caminho e caracteres de controle (`g_unichar_iscntrl`, cobrindo casos como `0x007F`) reduz o risco de propagar caracteres inválidos ou problemáticos para outras camadas da aplicação.
- **Não prometer persistência ou reescrita binária que não ocorre.** O recorte do MVP atua na camada de interface/propriedades (`FontManagerPropertiesPage` e integração com `FontManagerPreviewPane`), sem alterar tabelas internas de arquivos `.ttf`/`.otf` nem gravar permanentemente no Fontconfig/SQLite. Deixar isso explícito evita que o usuário confie numa alteração local como se fosse definitiva.
- **Evitar vazamento de estado entre seleções.** Garantir que o modo de edição seja limpo (`set_rename_mode(self, FALSE)`) ao resetar a página ou trocar de fonte/aba impede que o nome de uma fonte seja aplicado ou exibido por engano no contexto de outra.

## 8.2 Ambiente do sistema, permissões e limites da intervenção experimental

### O problema

Em sistemas Linux desktop, fontes podem estar instaladas em diretórios do sistema (somente leitura para usuários comuns) ou em diretórios do usuário, além de dependerem de bibliotecas nativas (GTK, GLib, JSON-GLib, Pango, Fontconfig e SQLite). Intervenções que mexam em arquivos ou configurações do sistema sem respeitar permissões e limites de escopo podem gerar erros silenciosos, estados inconsistentes ou quebras em outras aplicações que consomem as mesmas fontes.

Na nossa prática acadêmica, há ainda uma questão de **transparência sobre o ambiente de validação**: o desenvolvimento da intervenção foi feito em Windows, onde não há execução nativa completa do binário GTK/Linux do Font Manager, o que impede afirmar que o comportamento em tela foi verificado por execução nativa se não houve teste direto nesse ambiente.

### A responsabilidade do engenheiro

- **Respeitar o princípio do menor privilégio e delimitar escopos.** Manter alterações de alto impacto (escrita em disco, regras `<alias>` do Fontconfig, banco de metadados e fontes do sistema) fora do MVP inicial reduz o risco de efeitos colaterais indesejados enquanto a interação ainda está sendo validada.
- **Documentar com honestidade as limitações do ambiente.** Quando uma mudança é validada por análise estática de código, revisão estrutural e casos de teste lógicos (sem execução nativa completa no ambiente de destino), isso deve constar claramente na documentação e no Pull Request, nunca disfarçado como teste de execução real.
- **Preservar compatibilidade da API existente.** Manter assinaturas e comportamentos esperados (como `font_manager_font_properties_page_update()` e o ciclo de vida do `JsonObject`) evita introduzir regressões em outras abas do `FontManagerPreviewPane`.

## 8.3 Uso de inteligência artificial e revisão humana na engenharia de software

### O problema

Ferramentas de inteligência artificial aceleram a leitura de código, a estruturação de documentos e a geração de rascunhos em C/GLib ou testes, mas **não substituem o julgamento técnico nem assumem responsabilidade pelo código**. Em bases C/GTK/GLib, detalhes como gerenciamento de memória (`g_autofree`, `g_clear_pointer`, `json_object_ref`/`unref`), visibilidade de widgets, ordem de funções `static` e compatibilidade com a API do projeto exigem conferência humana atenta.

### A responsabilidade do engenheiro

- **Conferir toda sugestão gerada por IA contra o código real.** Trechos propostos por IA devem ser verificados frente aos arquivos reais do repositório (`font-manager-properties-page.c/.h`, `font-manager-preview-pane.c`) antes de entrarem na *branch* ou na documentação.
- **Manter a revisão entre pares (a dupla).** A revisão no Pull Request pela dupla é indispensável para validar o recorte do MVP, apontar falhas lógicas ou de escopo e assumir autoria conjunta sobre o que foi entregue.
- **Para nós:** utilizamos IA como apoio na organização do roteiro, na redação da evolução/ética e na elaboração de rascunhos de código e casos de teste, sempre revisando os trechos frente aos arquivos do Font Manager, mantendo o escopo enxuto do MVP da Issue #275 e registrando as limitações de ambiente no PR.