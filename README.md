# Tutorial completo (passo a passo) — **Chatwoot**

> Observação: no material gravado você usou variações como *Chatute*, *Chatbot*, *ChatGPT* — aqui vou usar **Chatwoot** (nome oficial) e, quando relevante, manter termos que você falou pra ficar fiel ao conteúdo. Todo o passo a passo abaixo foi organizado a partir das **12 partes** que você enviou e inclui **cada tópico e detalhe** — vai ficar grande, como pediu.

---

## Índice rápido

1. Introdução — O que é e para quem serve (Parte 1)
2. Conceito Omnichannel e caixas de entrada (Parte 1)
3. Conexão com WhatsApp (Evolution API) — passo a passo (Partes 1–3)
4. Website / Widget / WordPress (Parte 2)
5. Facebook & Instagram — App Meta vs Notificam (Partes 2–3)
6. E-mail (IMAP/SMTP / Gmail) — configuração detalhada (Parte 3)
7. Telegram (BotFather) — configurar bot e conectar (Parte 3)
8. LINE (breve nota) (Parte 4)
9. Layout, filtros, abas e visão geral de conversas (Partes 4–5)
10. Gestão de tickets: marcadores, macros, transferências, pipeline/Kanban (Partes 5–6)
11. Campos personalizados (atributos de contato x conversa) (Parte 5)
12. Editor de mensagens, anexos, assinatura, mensagens privadas, agendamento (Partes 6)
13. OpenAI / assistente de resposta (Parte 6)
14. Macros, atalhos e webhooks (Partes 5–7)
15. Apps embutidos / dashboard embeddable (Parte 7)
16. Tradução, reunião integrada (Dite), logs de auditoria e funcionalidades Enterprise (Parte 8)
17. Super Admin / Revenda / criação de contas (Accounts) (Partes 11–12)
18. Custom Rulers / Permissões avançadas / ocultar aba “Todos” (Partes 9–10)
19. SLA, relatórios, CSAT e campanhas (Partes 6–8)
20. Boas práticas, checklist de implantação e exemplos práticos (macros, automações, CSV)
21. Conclusão e anexos (templates e lembretes de segurança)

---

# 1 — Introdução (para quem é o Chatwoot)

O Chatwoot é uma **plataforma Omnichannel** para suporte/atendimento que reúne **vários canais** num só lugar: WhatsApp (via Evolution ou API oficial), Instagram, Facebook, Telegram, e-mail, widget de site, SMS, etc.
É ótimo tanto para quem quer **um atendimento unificado** quanto para quem pretende **revender** uma solução multi-empresa (modelo multi-tenant / revenda com Console Super Admin).

Objetivo deste tutorial: transformar as 12 partes gravadas em um guia **detalhado** e **passo a passo** — desde criar conexões até configurar automações, permissões, Kanban, relatórios, revenda e integrações com IA.

---

# 2 — Conceito Omnichannel e CAIXAS DE ENTRADA (Parte 1)

**Omnichannel** = juntar todos os canais num só lugar para que a equipe inteira trabalhe a partir de um único painel.
No Chatwoot, **cada conexão** é representada por uma **Caixa de Entrada** (Inbox). Exemplos:

* WhatsApp (cada número/instância = 1 caixa)
* Instagram = 1 caixa
* E-mail = 1 caixa
* Website (widget) = 1 caixa
* Telegram bot = 1 caixa

**O que você faz dentro de uma caixa de entrada?**

* Gerencia tickets (conversas)
* Cria automações, macros e funis
* Transfere tickets entre agentes e times
* Cria regras de atribuição, triagem, etc.

**Dica importante**: entender as caixas é a base antes de passar para automações e fluxos — tudo “roda” a partir das inboxes.

---

# 3 — Conexão com WhatsApp usando *Evolution API* (passo a passo — Partes 1, 2 e 3)

> **Resumo**: a Evolution é uma API “tipo WhatsApp Web” que permite conectar números sem custo com leitura de QR Code. Existe também a API oficial (Meta / Cloud API), que tem custo e limitações.

### 3.1 Criando a instância na Evolution

1. Entre no painel da Evolution (ou na tela equivalente do seu ambiente).
2. Vá em **Instância** → **Nova instância** (ou equivalente).
3. Preencha:

   * **Nome**: seja sucinto, sem espaços e sem caracteres especiais (ex.: `wattstest`).
   * Deixe os demais campos padrão (se não souber, mantenha valores sugeridos).
   * Número pode ficar em branco se for um placeholder.
4. Clique **Salvar**. Aguarde confirmação de sucesso.

> Observação de segurança: **NÃO compartilhe tokens/senhas** em vídeos públicos ou em locais inseguros. Evite colocar essas informações em lugares acessíveis.

### 3.2 Integrando a Evolution com o Chatwoot

1. No painel da Evolution: **Engrenagem** → **Integrações** → **Chatwoot (Chatbot)**.
2. Ative a integração.
3. Preencha:

   * **URL** do Chatwoot — copie do seu Chatwoot (apague barra final `/`).
   * **ID da conta** (Account ID) — pega em `Configurações` → `Account ID` no Chatwoot (ou equivalente).
   * Informação extra do perfil que o Chatwoot solicita (na Configuração de Perfil, área inferior — copie o valor e cole).
4. Configure opção para **“Assinar mensagens”** (se quiser que apareça o nome do atendente no cliente).
5. Defina **nome da caixa** (ex.: `Wattstest`) — evite duplicatas.
6. Configure o nome da organização/contato que gerará o QR Code (nome e logo).
7. Salve e aguarde: o QR Code aparecerá no Chatwoot; faça a leitura no app (WhatsApp) para conectar.

### 3.3 Teste

* Abra o WhatsApp do número conectado, envie mensagem; verifique se o ticket aparece na caixa no Chatwoot.
* Verifique a **assinatura** (se ativa): nome do atendente aparece.

### 3.4 Notas

* Você pode criar quantas instâncias quiser com Evolution (dependendo dos seus recursos).
* A API oficial (Meta) exige processo com Facebook/Meta, documentos e pode gerar custos por envio — alternativa da Evolution = gratuita.

---

# 4 — Website / Widget / WordPress (Parte 2)

O Chatwoot permite **inserir um widget de chat no seu site** (lateral, pop-up).

### 4.1 Via WordPress (plugin do GitHub)

1. No GitHub do Chatwoot (ou do plugin), procure por `chatwoot wordpress plugin` (no seu material você indicou o plugin oficial).
2. Baixe o ZIP (última tag / release).
3. No WordPress: **Plugins** → **Adicionar Novo** → **Enviar Plugin** → escolha o ZIP → **Instalar** → **Ativar**.
4. Em **Configurações** do plugin insira:

   * **Site Root (URL)** do Chatwoot / token conforme gerado no painel Chatwoot (você terá dois valores: `website token` e `base URL`).
5. Salve.

### 4.2 Via inserção manual (qualquer site)

1. No Chatwoot: `Inboxes` → `Website` → criar caixa → copiar **snippet** (token e URL).
2. Insira o snippet no `<head>` do site (header) ou via tag manager.
3. Ajuste widget (posição: left/right, estilos) em **Widget builder** dentro do Chatwoot.

### 4.3 Teste

* Abra o site, clique no widget, envie mensagem — verifique se gera ticket no Chatwoot (inbox do site).

---

# 5 — Facebook & Instagram: App Meta (complexo) vs Notificam (mais simples) (Partes 2–3)

### 5.1 Via App Meta (API oficial)

* Processo: criar app no Facebook Developer → enviar documentação para aprovação → aguardar validação.
* É complexo e demorado; muitas empresas preferem contratar parceiro para aprovação. Uma vez aprovado, é **sem custo por canal** (apenas custo operacional do Meta quando há cobranças dependendo do tipo de uso).

### 5.2 Via Notificam (solução terceirizada)

* Notificam cria uma integração aprovada e vende *conexões por canal*.
* Workflow típico:

  1. Entre no painel da Notificam (afiliado / parceiro se tiver cupom).
  2. Compre os canais desejados (Instagram/Facebook) — libera na hora.
  3. Conecte pela interface da Notificam: **Conectar Instagram** → faça login no Instagram → gere credenciais.
  4. No Chatwoot: vá em `Integrations` (na Notificam). Copie `RL` (URL), `ID de empresa` e a outra “informação” pedida (proveniente do perfil do Chatwoot). Cole na Notificam para completar integração.
  5. Teste: mande mensagem para o Instagram; o ticket aparecerá no Chatwoot.

> Observação: Notificam é uma opção paga por canal (preço no seu material: R$119 com cupom de 60% → R$40 — **essas condições podem variar**; confirme com o provedor).

---

# 6 — E-mail (configuração IMAP / SMTP) — exemplo com Gmail (Parte 3)

> Atenção: Gmail moderno exige 2-step verification e uso de **App password** (ou OAuth2 em integrações que suportam). Abaixo, passos conforme seu material (app password).

### 6.1 Preparar conta Google (Gmail)

1. Entre em **Gerenciar sua Conta Google** → **Segurança**.
2. Ative **Verificação em duas etapas** (obrigatório para app passwords).
3. Em **Senhas de app** (App passwords), crie uma nova senha:

   * Nome: `Chatwoot-SMTP` (ou qualquer nome).
   * Copie a senha gerada (remova espaços ao colar depois).

### 6.2 Configurar IMAP no Chatwoot

1. Chatwoot → `Inboxes` → `New Inbox` → `E-mail` (Other providers).
2. Preencha:

   * **E-mail**: [seu-email@gmail.com](mailto:seu-email@gmail.com)
   * IMAP host: `imap.gmail.com`
   * IMAP porta: `993`
   * Usuário: seu e-mail
   * Senha: *senha de app* (sem espaços)
3. Clique em **Atualizar configurações de IMAP**. Aguarde sucesso.

### 6.3 Configurar SMTP (envio)

1. Em mesma caixa: habilitar SMTP:

   * SMTP host: `smtp.gmail.com`
   * Porta: `587`
   * E-mail: [seu-email@gmail.com](mailto:seu-email@gmail.com)
   * Senha: mesma *senha de app*
   * Domínio: `gmail.com`
   * Criptografia: `STARTTLS` (ETLS no seu relato)
2. Atualize e teste envio.

### 6.4 Teste

* Envie/receba e-mail via Chatwoot; verifique tickets e respostas funcionarem.

> Observação: alguns provedores exigem autorizações adicionais. Se tiver problema, verifique OAuth ou políticas de segurança do provedor.

---

# 7 — Telegram (BotFather) — criar bot e conectar (Parte 3)

### 7.1 Criar bot com BotFather

1. No Telegram, pesquisar **@BotFather**.
2. `/newbot` → fornecer **nome** (visível) e **username** que termine com `bot` (ex.: `MasterTesteAstraBot`).
3. O BotFather retorna um **HTTP API token** (uma string). Copie este token.

### 7.2 No Chatwoot

1. `Inboxes` → `Telegram` → `New Inbox` → cole o token do BotFather.
2. Defina agentes e permissões para a caixa.
3. Salve.

### 7.3 Teste

* Abra o bot (link fornecido no BotFather), envie “oi” — verifique chegada do ticket no Chatwoot.

### 7.4 Nota

* Telegram é gratuito para integração (sem custo extra).

---

# 8 — LINE (Parte 4 — nota)

* O Chatwoot tem integração com LINE (rede popular em alguns países asiáticos).
* No Brasil normalmente não é usado. Se precisar, investigar docs da LINE Messaging API e seguir processo similar ao do Telegram/WhatsApp.

---

# 9 — Layout, filtros, abas e visão de conversas (Partes 4–5)

### 9.1 Filtros

* Filtros por: todas as conversas, não atendidas, por caixa específica etc.
* Clique na caixa específica (ex.: Telegram) para ver apenas esse canal.

### 9.2 Marcação (tags / marcadores)

* Você pode **criar marcadores** e aplicar a tickets (tags).
* Marcadores permitem filtrar, agrupar e gerar relatórios.

### 9.3 Abas principais

* **Minha**: tickets atribuídos ao seu usuário.
* **Não atribuídas**: fila de entrada (tickets sem responsável).
* **Todos**: visão completa (admins geralmente veem).
* **Kanban**: só aparece em versão Pro (mostra pipeline/funil e cards).

### 9.4 Dentro do ticket — opções rápidas

* **Silenciar** contato
* **Enviar transcrição por e-mail**
* **Resolver** o ticket (fecha para organização e relatórios)
* **Editar contato** / Mesclar contatos
* **Atribuir** para agentes ou times (transferência)
* **Prioridade**, **Tags** (pré-definidas e personalizadas)

---

# 10 — Gestão de tickets: Funis (Kanban), macros, transferências e automações (Partes 5–6)

### 10.1 Pipeline / Kanban (versão Pro)

* **Criar pipeline**: `Kanban` → `Criar Funil` → escolha nome e cores por etapa (Início, Meio, Fim).
* Associar ticket a um estágio: no ticket escolha `Pipeline` → `Selecionar estágio` → Salvar.
* Visualização: Lista, Kanban ou Calendário (ex.: mensagens agendadas).

### 10.2 Macros (respostas / ações em bloco)

* **Macro** = sequência de ações manuais que você grava: enviar mensagem, anexar arquivo, marcar como resolvido, enviar e-mail de cópia, etc.
* Exemplo concreto (do seu roteiro):

  * Nome: `Resolve + enviar cópia`
  * Ações: Resolver a conversa → Enviar cópia do diálogo para `gerente@exemplo.com` e `ti@exemplo.com` → Enviar mensagem para cliente: “Adorei conversar com você.” → Adicionar anexo.
* Crie macro: `Ações de conversa` → `Macros` → `Novo Macro` → adicionar ações → salvar.
* No ticket: clique no Macro para executar tudo de uma vez.

### 10.3 Atalhos / Mensagens rápidas

* Digite `/` no editor e verá lista de atalhos (ex.: `/pix` → insere texto do Pix).
* Útil para FAQs, instruções padrão, links de pagamento.

### 10.4 Transferências e times

* **Times**: crie times (ex.: `Suporte`) e adicione agentes.
* Transferência para time: quando atribuído a um time, o sistema distribui randomicamente entre os agentes daquele time (round robin).
* Um ticket só pode pertencer a *um* usuário por vez.

### 10.5 Automações (triagem, roteamento)

* **Gatilhos (Events)**: quando conversa é criada, quando conversa é atualizada, quando mensagem é criada, quando conversa é aberta.
* **Condições**: checar `inbox`, `message content`, `equals/contains`, etc.
* **Ações**: enviar mensagem automática (menu de triagem), transferir para time/agent, aplicar tags, executar webhook, adicionar atributos.

**Exemplo prático — Menu de triagem**:

1. Criar automação A (evento `conversation.created`, inbox = `WhatsApp`): ação → enviar mensagem com opções:

   ```
   Olá, seja bem-vindo. Escolha uma opção:
   1 - Suporte
   2 - Comercial
   ```
2. Criar automação B (evento `message.created`, condição `message.content` equals `1` ou `Suporte`) → ação: transferir para Team `Suporte`.
3. Criar automação C similar para `2` → transferir para Team `Comercial`.

> Resultado: cliente entra → recebe menu → quando responde, é roteado automaticamente ao time certo. Excelente para **ocultar tickets** da visão de agentes que não devem ver “Não atribuídos” (ver seção Custom Rulers).

---

# 11 — Campos personalizados (Atributos) — conversa vs contato (Parte 5)

* **Atributos de conversa** (conversation attributes): ficam associados **apenas** ao ticket atual. Ex.: `Protocolo` (ID do atendimento). Se ticket for resolvido, esse atributo fica na conversa antiga.
* **Atributos de contato** (contact attributes): dados globais do cliente (persistem entre conversas). Ex.: `CPF`, `Data de Nascimento`, `Cliente VIP`.

**Como criar:**

1. `Configurações` → `Atributos` → `Criar atributo` → escolha `Conversa` ou `Contato` e tipo (texto, número, link...).
2. Após criado, o campo aparecerá no formulário do ticket.

---

# 12 — Editor de mensagens, anexos, assinatura, mensagens privadas e agendamento (Partes 5–6)

### 12.1 Editor

* Suporta: emojis, anexo de arquivos, envio de áudio, editor avançado (expansível).

### 12.2 Assinatura

* Pode definir assinatura automática para ser adicionada ao final das mensagens.

### 12.3 Mensagens privadas (interna)

* Comentários / notas que **o usuário do Chatwoot vê, mas o cliente NÃO**. Úteis para anotações internas.

### 12.4 Agendar mensagem (recurso Pro)

* Permite agendar envio futuro por canal específico (data/hora) diretamente a partir do ticket. Pode agendar WhatsApp, Instagram, e-mail etc. (quando disponível).

---

# 13 — Integração com OpenAI (Assistente) (Parte 6)

* Conectar Chatwoot com OpenAI possibilita **Sugestões de Resposta** dentro do ticket: IA gera rascunho que o agente pode revisar e enviar.
* Passos (conforme seu roteiro):

  1. Ir para `platform.openai` (portal OpenAI).
  2. Criar *Append Case* (no seu relato — criar um “Append Case” com um nome teste).
  3. Pegar a informação/token gerado e colar nas configurações do Chatwoot (OpenAI integration).
  4. No ticket, usar opção **Sugestão de Resposta** — a IA sugere texto baseado na última mensagem do cliente.

> Observação: para produção, usar boas práticas: prompt controlado, revisão humana e cuidado com dados sensíveis.

---

# 14 — Macros, Atalhos e Webhooks (Partes 5–7)

* **Macros**: ações manuais gravadas (já explicado).
* **Atalhos**: `/` → mensagens rápidas.
* **Webhooks**:

  * Webhooks globais para enviar eventos (criação/atualização de conversas, mensagens) para sistemas externos.
  * Use para integrações com sistemas de ticketing, ERP, analytics.
* **Apps de dashboard**:

  * Você pode **embedar** um site/planilha dentro do Chatwoot para não forçar o agente a mudar de aba (ex.: mostrar planilha Google, CRM parcial, etc.).
  * Em `Apps` → `Add` → coloque URL pública que você quer embutir; configure exibição lateral.

---

# 15 — Tradução, Reuniões (Dite), Logs e features Enterprise (Parte 8)

* **Google Tradutor** integrado para tradução automática de mensagens.
* **Dite**: cria links de reunião (tipo Google Meet) direto do ticket — envia ao cliente.
* **Logs de auditoria** (Enterprise): histórico detalhado de alterações no sistema (quem fez o quê).
* **Custom Rulers** e **SLA** — funcionalidade Enterprise que permite permissões finas e relatórios personalizados.

  * Para habilitar: via **Super Admin Console** → editar `Accounts` e marcar `Audio Logs`, `Custom Rulers`, `SLA`, etc. É necessário ter Chatwoot desbloqueado/Enterprise.

---

# 16 — Super Admin, Console de Revenda e criação de empresas (Accounts) (Partes 11–12)

### 16.1 Por que usar o Console Super Admin?

* Para **revender** o Chatwoot: você cria várias empresas (accounts), cada uma com seus usuários, limites e recursos, tudo isolado.

### 16.2 Criar nova empresa (Accounts → New Account)

1. `Super Admin / Accounts` → `New Account`.
2. Preencha:

   * **Nome da empresa** (ex.: `AstronLine`), `Idioma` (ex.: PT), limite de **agentes** (ex.: 5), limite de **caixas** (ex.: 2).
   * Selecione quais recursos serão habilitados para o cliente (CRM, automações, Kanban, etc.).
   * **Importante**: recomendamos NÃO habilitar `Response Bot` se sua infra usa Redux API (conflito conhecido).
3. Salve.

### 16.3 Criar usuário e associar à empresa

1. `Super Admin` → `Users` → `New User`.
2. Preencha e-mail, senha forte, nome.
3. Em `Accounts`, associe o usuário à empresa criada — selecione papel (`agent` ou `admin`).
4. O primeiro usuário costuma ser `admin` (dono da empresa).

### 16.4 Observações

* Cada empresa tem ambiente isolado (times, caixas, usuários não são compartilhados por padrão).
* Você pode automatizar criação de contas e provisionamento via **n8n** (ex.: quando cliente compra plano, roda workflow que cria account e usuário).

---

# 17 — Custom Rulers / Permissões avançadas (ocultar aba “Todos”) (Partes 9–10)

### 17.1 Cenário

* Você quer que **Vendedores** só vejam: `Minha` e `Não atribuídos` (ou somente `Minha`) — e não vejam a aba `Todos` (que mostra tudo).

### 17.2 Passo a passo para criar permissão “Vendedor”

1. `Super Admin` → `Custom Rulers` (ou `Configurações` → `Permissões`) → `Criar nova permissão` → nome: `Vendedor`.
2. Configurar regras: permitir ver somente `Minha` e `Não atribuídos` (quitar permissão de visualizar `Todos` e relatórios sensíveis).
3. Salvar.

### 17.3 Atribuir permissão ao agente

* `Agentes` → selecionar `Maria` → editar → aplicar role `Vendedor`.

### 17.4 Resolver o problema de visibilidade de tickets em fila

* Mesmo com permissão, agentes podem ver tickets em `Não atribuídos`. Para evitar que enxerguem tickets que não lhes pertencem:

  * **Solução**: criar automação de triagem que **atribui automaticamente** o ticket ao **Admin** (ou a um roteador) assim que a conversa é criada. Só quando o cliente escolher a opção certa é que o ticket é transferido ao vendedor apropriado.
  * Assim, agentes com role `Vendedor` **não verão a fila** — só verão tickets feitos/atribuídos para eles.

### 17.5 Exemplo prático:

* Automação A: `conversation.created` → enviar menu → atribuir ao Admin.
* Automação B: `message.created` → se `message.content == 1` → transferir para time `Suporte`.
* Resultado: fila oculta, agentes só vêem tickets atribuídos explicitamente.

---

# 18 — SLA, relatórios, CSAT e campanhas (Partes 6–8)

### 18.1 SLA (Service Level Agreement)

* Permite criar monitoramento personalizado (ex.: tempo para primeira resposta, tempo de resolução).
* Criar `SLA` no painel Enterprise e configurar metas (ex.: tempo de primeira resposta ≤ 20 min).
* Use para alertas e relatórios de performance.

### 18.2 Relatórios

* `Reports` → Painéis: Visão geral, Conversas, Agentes, Marcadores.
* Versão Pro/Enterprise pode ter relatórios adicionais (Kanban, CSAT, SLA).

### 18.3 CSAT (sessat no seu material)

* Ative CSAT nas configurações da caixa de entrada.
* Ao resolver o ticket, o sistema envia link de avaliação para o cliente (WhatsApp/Instagram/e-mail).
* Resultados aparecem em relatórios.

### 18.4 Campanhas

* Chatwoot permite campanhas para:

  * **Website** (pop-up / caixa ativa para visitantes) — ex.: abrir widget após X segundos.
  * **SMS** (se você configurou provedor de SMS).
* **WhatsApp**: disparo em massa não é permitido pela Meta; Chatwoot respeita essa limitação.

---

# 19 — Boas práticas e checklist de implantação

### 19.1 Segurança

* **Nunca** compartilhe tokens/API keys em vídeos ou posts públicos.
* Use **2FA** para contas administrativas.
* Use **senhas de app** (no Gmail) quando necessário e rotacione chaves periodicamente.

### 19.2 Organização inicial (checklist)

* [ ] Criar Account/Empresa no Super Admin (se for revenda).
* [ ] Criar 1º usuário (admin) para a empresa.
* [ ] Configurar Inboxes essenciais: WhatsApp (Evolution/API), Website, E-mail, Telegram, Instagram (Notificam ou API).
* [ ] Criar Times/Agentes e atribuir papéis.
* [ ] Criar automação de triagem (menu inicial) para roteamento.
* [ ] Criar macros para ações comuns (resolução + envio de cópia).
* [ ] Criar atributos de contato (CPF, cliente VIP) e Conversa (Protocolo).
* [ ] Habilitar CSAT (se desejar medir satisfação).
* [ ] Configurar relatórios/SLA relevantes.
* [ ] Testar fluxos com números/testes antes de ir ao vivo.

### 19.3 Boas práticas operacionais

* Resolva tickets quando finalizado (mantém histórico organizado).
* Use macros para agilizar respostas e anexos frequentes.
* Mantenha pipelines simples (Início / Meio / Fim) e defina responsáveis claros.
* Treine agentes para usar mensagens privadas para anotações internas.

---

# 20 — Exemplos concretos (macro, automação, CSV para import)

### 20.1 Macro: resolver + enviar cópia + mensagem ao cliente (exemplo)

* Nome: `Resolver + Copiar gerência`
* Ações:

  1. `Resolve Conversation`
  2. `Send Conversation Transcript to email gerente@exemplo.com`
  3. `Send Conversation Transcript to email ti@exemplo.com`
  4. `Send message to contact`: “Obrigado! Se precisar, responda por aqui. 😉”
  5. `Add attachment: contrato.pdf` (opcional)
* Tornar público (se quiser que todos usem) ou privado.

### 20.2 Automação: menu de triagem (exemplo passo a passo)

1. Nova Regra (Automation) — Evento: `conversation.created` — Condição: `inbox == WhatsApp` — Ação: `Send message` com:

   ```
   Olá, bem-vindo! Escolha:
   1 - Suporte
   2 - Comercial
   ```

   e Ação adicional: `Assign to user admin@empresa.com` (para ocultar fila).
2. Nova Regra — Evento: `message.created` — Condição: `message.content == "1" OR message.content contains "suporte"` — Ação: `Assign to team Suporte`.
3. Regras similares para "Comercial" e outras opções.

### 20.3 CSV de importação de contatos (template)

Salve como CSV com cabeçalho. Exemplo de cabeçalho:

```
name,email,phone,cpf,custom_field_1
João Silva,joao@email.com,+5511999999999,12345678901,
Maria Souza,maria@email.com,+5511988888888,09876543210,
```

* Importar: `Contacts` → `Import` → selecionar CSV → mapear colunas para atributos (ex.: `cpf` → atributo custom CPF).

---

# 21 — Mensagens finais, cuidados e conclusão

### 21.1 Principais cuidados

* Tokens, senhas, credentials **NUNCA** em locais públicos.
* Ao usar OpenAI, filtre dados sensíveis e revise respostas antes de enviar.
* Ao optar por API oficial do WhatsApp, leia política da Meta e planeje custos.

### 21.2 O que o material cobre

* Você nos mandou 12 partes com: introdução, conexões (WhatsApp/Evolution, Website, Instagram/Notificam, Facebook, Telegram, E-mail, LINE), uso das caixas, filtros, marcadores, macros, Kanban, automações, atributos, OpenAI, integrações, apps embutidos, Super Admin e revenda, Custom Rulers e SLA.
* Eu organizei tudo **ordem lógica** para implantação e operação.

---

# Anexos úteis (rápido)

### Snippet de widget (exemplo genérico)

> Atenção: substitua `{CHATWOOT_BASE_URL}` e `{CHATWOOT_WEBSITE_TOKEN}` pelos seus valores reais, sem expor em público.

```html
<script>
  (function(d,t) {
    var BASE_URL="{CHATWOOT_BASE_URL}";
    var g=d.createElement(t), s=d.getElementsByTagName(t)[0];
    g.src=BASE_URL + "/packs/js/sdk.js";
    g.async=true;
    s.parentNode.insertBefore(g,s);
    g.onload=function(){
      window.chatwootSDK.run({
        websiteToken: "{CHATWOOT_WEBSITE_TOKEN}",
        baseUrl: BASE_URL
      })
    }
  })(document,"script");
</script>
```

### Hosts de e-mail (exemplo)

* IMAP Gmail: `imap.gmail.com` (porta 993, SSL)
* SMTP Gmail: `smtp.gmail.com` (porta 587, STARTTLS)

---
