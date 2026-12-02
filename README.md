# EffiNews — modelo de implantação

Publica no grupo do Telegram da sua equipe um resumo curto de cada comunicado que chega por e-mail das fontes cadastradas. A fonte padrão é a newsletter do **TOTVS Informa**; outras podem ser incluídas depois (passo 9). O resumo é feito por IA, com os links **👉 Leia mais** do próprio e-mail, e o e-mail só é marcado como lido depois que o aviso chega ao grupo.

Este repositório é o **modelo**: você cria o repositório da sua empresa a partir dele, cadastra as configurações e liga. O programa em si é a GitHub Action [EFFISOLVE-IT/effinews](https://github.com/EFFISOLVE-IT/effinews), mantida pela [EFFISOLVE](https://effisolve.com.br). Você não precisa mexer em código.

Exemplo de aviso:

```
🔧 Atualização do Protheus disponível
🏷 TOTVS Informa · 🗓 02/12/2026

🚀 Nova versão com melhorias no módulo fiscal.
   👉 Leia mais

⚠️ Ação: aplicar até 15/12, conforme o e-mail.

🤖 EffiNews · EFFISOLVE
```

## Do que você precisa

| Item | Custo | Observação |
|---|---|---|
| Conta GitHub da empresa (organização ou usuário) | gratuito | quem implanta precisa poder criar repositório e cadastrar secrets |
| Caixa de e-mail inscrita no TOTVS Informa, com acesso IMAP | já existe | de preferência uma caixa só para isso (ex.: `avisos@suaempresa.com.br`) |
| Chave de IA da **Groq** (principal) | gratuito, sem cartão | passo 3 |
| Chave de IA do **Google Gemini** (reserva) | gratuito, sem cartão | passo 3 |
| Bot do Telegram e o grupo da equipe | gratuito | passo 4 |

Tempo estimado: 30 a 40 minutos.

> **Uso de minutos do GitHub:** em repositório privado, cada execução gasta cerca de 1 minuto. Com o agendamento padrão (a cada 30 min, 07h–19h, seg–sex) são cerca de 600 minutos por mês, dentro dos 2.000 minutos gratuitos do plano GitHub Free.

## Passo 1 — Criar o repositório da empresa a partir do modelo

1. Nesta página, clique em **Use this template** > **Create a new repository**.
2. **Owner:** a conta ou organização da empresa. **Repository name:** por exemplo `effinews`.
3. Marque **Private**. Isso é obrigatório: em repositório público os logs ficam visíveis a qualquer pessoa.
4. Clique em **Create repository**.

Se a organização restringe quais Actions podem rodar (Settings da organização > Actions > General), libere `EFFISOLVE-IT/effinews@*`, `actions/setup-python@*` e `actions/cache/*`.

## Passo 2 — Dados da caixa de e-mail

Separe com o responsável pelo e-mail:

- servidor IMAP (ex.: `imap.seudominio.com.br`) e porta com SSL (quase sempre `993`);
- endereço e senha da caixa que recebe o TOTVS Informa.

Se a caixa ainda não recebe o TOTVS Informa, faça a inscrição no portal da TOTVS com esse endereço.

> O bot só lê e-mails do remetente exato `totvsinforma@totvs.com.br`. E-mails que só "parecem" da TOTVS (phishing) são ignorados.

## Passo 3 — Criar as chaves de IA (gratuitas)

**Groq (IA principal)**
1. Acesse https://console.groq.com e entre com uma conta da empresa (Google ou e-mail).
2. Menu **API Keys** > **Create API Key**. Nome: `effinews`.
3. Copie a chave (ela aparece uma vez só). Ela vai no secret `AI_API_KEY` no passo 5.

**Google Gemini (IA reserva)**
1. Acesse https://aistudio.google.com/apikey com uma conta Google da empresa.
2. Clique em **Create API key** (aceite criar um projeto, se pedir).
3. Copie a chave. Ela vai no secret `AI2_API_KEY` no passo 5.

> Nos planos gratuitos, os provedores podem usar o conteúdo enviado para melhorar seus produtos. O bot envia só o texto das newsletters do TOTVS Informa (conteúdo público), sem endereços de e-mail. Por isso a caixa deve receber só essas newsletters.

## Passo 4 — Criar o bot do Telegram e colocar no grupo

1. No Telegram, abra uma conversa com **@BotFather** e envie `/newbot`.
2. Escolha um nome (ex.: `EffiNews`) e um usuário terminado em `bot` (ex.: `empresa_effinews_bot`).
3. O BotFather responde com o **token**. Ele vai no secret `TELEGRAM_BOT_TOKEN` no passo 5.
4. Adicione o bot ao grupo da equipe, como qualquer membro. Em grupos que só administradores podem escrever, ou em canal, torne o bot administrador com permissão de publicar.
5. O ID do grupo (`TELEGRAM_ID`) aparece no passo 6: a verificação lista os grupos em que o bot foi adicionado nas últimas 24 horas.

## Passo 5 — Cadastrar variáveis e secrets

No repositório criado no passo 1: **Settings** > **Secrets and variables** > **Actions**.

**Aba Secrets** > **New repository secret** (o valor fica oculto, ninguém consegue ler depois):

| Nome | Valor |
|---|---|
| `EMAIL_PASSWORD` | senha da caixa de e-mail |
| `TELEGRAM_BOT_TOKEN` | token do bot (passo 4) |
| `AI_API_KEY` | chave da Groq (passo 3) |
| `AI2_API_KEY` | chave do Gemini (passo 3) |

**Aba Variables** > **New repository variable**:

| Nome | Obrigatória | Valor |
|---|---|---|
| `SERVER_IMAP` | sim | servidor IMAP |
| `EMAIL_USER` | sim | endereço da caixa |
| `TELEGRAM_ID` | sim | ID do grupo (começa com `-100`); se ainda não souber, cadastre depois do passo 6 |
| `PUBLICO` | recomendada | para quem são os avisos, ex.: `a equipe de TI e sistemas de uma indústria que usa o Protheus` |
| `IMAP_PORT` | não | padrão `993` |
| `IMAP_FOLDER` | não | pasta lida; padrão `INBOX` |
| `IMAP_PROCESSED_FOLDER` | não | pasta para onde mover depois de publicar (crie na caixa antes) |
| `FONTES` | não | fontes dos avisos, uma por linha: `endereço exato \| nome no aviso`. Padrão: só o TOTVS Informa. Veja o passo 9 |
| `TESTE_FROM_FILTER` | não | um endereço seu, só para testes (passo 7). Apague em produção |
| `AI_ENDPOINT`, `AI_MODEL` | não | trocar o provedor ou os modelos da IA principal (padrão Groq, `openai/gpt-oss-120b,openai/gpt-oss-20b`) |
| `AI2_ENDPOINT`, `AI2_MODEL` | não | idem para a reserva (padrão Gemini, `gemini-flash-latest,gemini-flash-lite-latest`) |
| `AI_ORDEM` | não | `AI2,AI` usa o Gemini primeiro |
| `AI_PAUSA_MIN` | não | minutos que um modelo com falha fica pausado; padrão `120` |
| `EFFINEWS_ATIVO` | **não cadastre ainda** | `true` liga o agendamento (passo 8) |

## Passo 6 — Verificar a configuração

1. Aba **Actions**. Se aparecer um aviso sobre workflows, clique em **I understand my workflows, go ahead and enable them**.
2. Clique em **Verificar configuração** > **Run workflow** > **Run workflow**.
3. Abra a execução e veja a aba **Summary**. Cada item aparece como ✅ (ok), ⚠️ (atenção) ou ❌ (falta), com o que fazer. No fim vem a lista **O que falta**.

A verificação confere variáveis e secrets, se o repositório é privado, faz login na caixa só para leitura, testa cada modelo de IA e confere se o bot está no grupo. **Não publica nada e não marca nenhum e-mail como lido.**

Se o `TELEGRAM_ID` ainda não estiver cadastrado, copie o ID que a verificação mostrou em "Grupos em que o bot foi adicionado" e cadastre. Se não aparecer nenhum grupo, remova o bot do grupo, adicione de novo e rode a verificação outra vez.

Repita até tudo ficar ✅. Os ⚠️ não impedem o funcionamento.

## Passo 7 — Testar sem publicar

1. **Actions** > **EffiNews** > **Run workflow**.
2. Deixe **dry_run** marcado e marque **include_seen** (assim o teste usa e-mails do TOTVS Informa já recebidos, mesmo lidos).
3. Clique em **Run workflow**, abra a execução e o passo **EffiNews**. O log mostra cada aviso exatamente como seria publicado. Nada é enviado e nada é marcado como lido.

**Teste no grupo (opcional):** cadastre `TESTE_FROM_FILTER` com o seu e-mail, encaminhe uma newsletter do TOTVS Informa desse endereço para a caixa e rode **EffiNews** com **dry_run desmarcado**. O aviso chega ao grupo com a marca 🧪 TESTE. Depois apague a variável `TESTE_FROM_FILTER`.

Se o log mostrar `0` e-mails, rode com **diagnose** marcado: ele lista as pastas da caixa e onde estão os e-mails das fontes.

## Passo 8 — Ligar

Cadastre a variável `EFFINEWS_ATIVO` com o valor `true`.

Pronto: o bot roda a cada 30 minutos, das 07h às 19h, de segunda a sexta. O GitHub pode atrasar execuções agendadas em alguns minutos. Para desligar, mude a variável para `false`.

## Passo 9 (opcional) — Incluir outras fontes de avisos

Além do TOTVS Informa, o EffiNews pode resumir outros comunicados que cheguem à mesma caixa (newsletter de um fornecedor, boletim de um órgão público).

1. Faça a inscrição desse comunicado com o endereço da caixa.
2. Crie (ou edite) a variável `FONTES`, uma fonte por linha, no formato `endereço exato | nome que aparece no aviso`. Inclua também o TOTVS Informa, se quiser continuar recebendo:
   ```
   totvsinforma@totvs.com.br | TOTVS Informa
   boletim@fornecedor.com.br | Boletim do Fornecedor
   ```
3. Rode **Verificar configuração**: cada fonte aparece com a quantidade de e-mails na caixa.

Regras:
- Use sempre o endereço exato do remetente, nunca só uma palavra: e-mails falsos usam nomes conhecidos.
- **Só comunicados públicos ou de massa.** Nos planos gratuitos, os provedores de IA podem usar o conteúdo para treino. E-mails internos, de clientes ou com dados de pessoas (RH, financeiro, banco) não devem ser fontes, a menos que a empresa contrate um provedor de IA que não use os dados.

## Dia a dia

- **Execuções:** aba Actions > EffiNews. Execução verde = ok. Vermelha = algum aviso não foi enviado; ele será tentado de novo na próxima execução.
- **IA com falha:** se a Groq estiver sobrecarregada, o bot usa o Gemini. Se as duas falharem, o aviso sai mesmo assim, com trechos do e-mail e a observação "Resumo automático indisponível".
- **Trocar senha ou chave:** atualize o secret e rode **Verificar configuração**.
- **Atualizações:** o workflow usa `EFFISOLVE-IT/effinews@v1`, que recebe correções automaticamente. Para fixar uma versão, troque `@v1` por `@v1.0.0` nos dois arquivos em `.github/workflows/`.

## Erros comuns

| Mensagem | Causa e solução |
|---|---|
| `Configuração ausente: X` | variável ou secret não cadastrado; rode Verificar configuração |
| `LOGIN failed` / `AUTHENTICATIONFAILED` | usuário ou senha da caixa incorretos, ou IMAP desligado na caixa |
| `Telegram recusou (400): chat not found` | `TELEGRAM_ID` errado ou bot fora do grupo |
| `Telegram recusou (401): Unauthorized` | token do bot inválido; gere outro no @BotFather (`/token`) |
| `IA ... respondeu 401` ou `403` | chave de IA inválida ou revogada |
| `IA ... respondeu 404` | o provedor retirou o modelo; ajuste `AI_MODEL` ou `AI2_MODEL` conforme a lista do provedor (https://console.groq.com/docs/models) |
| `IA ... respondeu 429` ou `503` | limite do plano gratuito ou sobrecarga momentânea; o bot passa ao próximo modelo sozinho |
| `não é um endereço completo` | uma linha de `FONTES` (ou `TESTE_FROM_FILTER`) com só uma palavra; use o e-mail completo |
| Action `EFFISOLVE-IT/effinews` bloqueada | a organização restringe Actions; veja o fim do passo 1 |
| O agendamento não roda | `EFFINEWS_ATIVO` não é `true`, ou os workflows não foram habilitados na aba Actions |

## Licença e marcas

Os arquivos deste modelo podem ser usados livremente para implantar o EffiNews. A Action `EFFISOLVE-IT/effinews` é da EFFISOLVE, com todos os direitos reservados; o uso é permitido apenas como GitHub Action (veja a licença de lá).

TOTVS, Protheus e TOTVS Informa são marcas de seus respectivos titulares. O EffiNews é independente e não é afiliado à TOTVS S.A.
