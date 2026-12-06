# Central de Demandas Ambientais (SEMA-MT) - Desafio 02

- **Autor:** Leonardo de Oliveira Ramos
- **Turma:** Vespertina (Curso FIC DEV IA - Módulo Agentes Autônomos, UNEMAT/RISC)
- **Ambiente executado:** n8n `2.42.5` (Docker, fuso `America/Cuiaba`), modelo `gpt-5.6-luna` e embeddings `text-embedding-3-small`

## Entregáveis na pasta

- `workflows/`: os sete workflows obrigatórios (`01` a `07`) mais o workflow `08` da Extensão 15, exportados em JSON pela API do n8n, sem chaves de acesso e com as credenciais indicadas apenas pelo nome.
- `resultado_envio.json`: saída do `enviar_demandas.py` com as 24 respostas da bateria oficial e a conferência com o gabarito (24/24).
- `relatorio-2026-12-06.md`: relatório diário gerado pelo workflow `06` consolidando as 22 demandas válidas do acervo e as 5 demandas válidas adicionais das extensões opcionais (27 registradas no total).
- `conversas.md`: registro dos seis roteiros da Etapa 5, com falas, respostas e, por turno, ferramentas acionadas, tempo e tokens.
- `evidencias/`: 13 capturas numeradas (`01` a `13`) cobrindo a lista de *Executions*, execução aberta da recepção, tabelas `falhas`, `demandas` e `contadores`, chat hospedado e todas as extensões opcionais.
- `LEIA-ME.md`: instruções de importação e execução, decisões técnicas, respostas às perguntas 7 a 11 e documentação das extensões 12 a 16.

---

## Como importar e executar

### 1. Preparar os arquivos locais e subir o n8n 2.42.5

Na versão 2.x, o n8n lê e grava arquivos apenas dentro de `~/.n8n-files`. Crie as pastas do desafio e copie os seis documentos `.md` gerados por `gerar_dados.py`:

```bash
mkdir -p ~/.n8n-files/desafio02/documentos ~/.n8n-files/desafio02/relatorios
cp /caminho/para/documentos/*.md ~/.n8n-files/desafio02/documentos/
```

Suba uma instância local do `n8nio/n8n:2.42.5` na porta `5678` com fuso `America/Cuiaba` e `~/.n8n-files` mapeado:

```bash
docker run -d --name desafio02-sema-n8n \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE=America/Cuiaba \
  -e TZ=America/Cuiaba \
  -v n8n_data:/home/node/.n8n \
  -v "$HOME/.n8n-files:/home/node/.n8n-files" \
  n8nio/n8n:2.42.5
```

Nos workflows `04` e `06`, o nó `Read/Write Files from Disk` aponta para `/home/node/.n8n-files/desafio02/...`, que corresponde ao `~/.n8n-files` dentro do container oficial. Se o n8n estiver rodando diretamente no sistema operacional fora do Docker, ajuste esse prefixo para o caminho absoluto da pasta `.n8n-files` do usuário.

### 2. Cadastrar as credenciais

Em **Credentials**, crie as credenciais obrigatórias com estes nomes:

1. `curso` — tipo **OpenAI (`openAiApi`)**, com a chave de acesso aos modelos `gpt-5.6-luna` e `text-embedding-3-small`.
2. `X-Chave-Central` — tipo **Header Auth (`httpHeaderAuth`)**, com *Name* = `X-Chave-Central` e *Value* igual ao definido em `DESAFIO02_CHAVE_WEBHOOK` no `.env`.

Para usar também a **Extensão 12 (Canais Google)**, cadastre três credenciais OAuth2 (`http://localhost:5678/rest/oauth2-credential/callback` no Google Cloud):
3. `Google Gmail SEMA` — tipo `gmailOAuth2`.
4. `Google Sheets SEMA` — tipo `googleSheetsOAuth2Api`.
5. `Google Drive SEMA` — tipo `googleDriveOAuth2Api`.

*(Caso importe em um ambiente sem conta Google, basta desativar os nós Gmail/Drive/Sheets nos workflows `01`, `02`, `04` e `06`; os caminhos locais por Webhook e disco seguem ativos em paralelo.)*

### 3. Criar as Data tables

Na aba **Data tables** do projeto, crie as quatro tabelas abaixo (três do fluxo base e `contadores` da Extensão 16; os nós localizam todas pelo nome):

- **`demandas`**
  - `string`: `protocolo`, `id_externo`, `canal`, `nome`, `contato`, `municipio`, `processo_citado`, `categoria`, `prioridade`, `setor`, `prazo`, `resumo`, `situacao`, `resposta`, `texto_retido`, `revisao_resultado`, `revisao_problemas`, `motivo_escalonamento`, `regra_decisao`, `registrado_em`
  - `boolean`: `escalonado`
  - `number`: `confianca`, `tokens_entrada`, `tokens_saida`, `tokens_total`
- **`escalonamentos`**
  - `string`: `protocolo`, `origem`, `prioridade`, `setor`, `prazo`, `situacao`, `motivo`, `resumo`, `contato`, `sessao`, `registrado_em`
- **`falhas`**
  - `string`: `workflow_nome`, `no_erro`, `mensagem_erro`, `execucao_id`, `horario`
- **`contadores`** *(Extensão 16)*
  - `string`: `chave`
  - `number`: `ultimo_numero`

### 4. Importar e publicar os workflows

Siga esta ordem para preservar as referências de sub-workflows e do *Error workflow*:

1. `07-tratamento-de-falhas.json` — importe e clique em **Publish** (no n8n 2.42.5, o workflow de erros não dispara se não estiver publicado).
2. `02-escalonamento-humano.json` e `03-consulta-de-protocolo.json` — confirme `07 - Tratamento de Falhas` em *Settings -> Error Workflow* e publique ambos.
3. `04-ingestao-base-conhecimento.json` — publique e acione pelo editor, por `POST /webhook/desafio02-recarregar-base` (disco local) ou por `POST /webhook/desafio02-recarregar-drive` (Google Drive) com o cabeçalho `X-Chave-Central` para carregar os 17 trechos na `Simple Vector Store`.
4. `01-recepcao-de-demandas.json` — confira o vínculo do nó `Chamar Sub-workflow Escalonamento` (`02`) e publique.
5. `05-assistente-da-central.json` — confira o vínculo das ferramentas `Consultar_Protocolo` (`03`) e `Registrar_Escalonamento` (`02`) e publique para liberar o chat hospedado.
6. `06-relatorio-diario.json` — confirme o fuso `America/Cuiaba` nas configurações e publique (disparo às 18h ou sob demanda via `POST /webhook/desafio02-gerar-relatorio`).
7. `08-atualizacao-de-situacao.json` *(Extensão 15)* — publique para liberar o formulário `/form/desafio02-atualizar-situacao-form` e o endpoint `/webhook/desafio02-atualizar-situacao`.

### 5. Executar o envio das demandas

Com `DESAFIO02_CHAVE_WEBHOOK` definida no `.env` da raiz do curso:

```bash
python3 enviar_demandas.py
```

---

## Decisões técnicas

### Portão de entrada e deduplicação antes de chamar o modelo
O nó `Webhook` exige `Header Auth` (`X-Chave-Central`), de modo que requisições sem a chave recebem HTTP `403` do próprio n8n sem iniciar execução. Logo após normalizar os campos de qualquer canal de entrada, um `If` recusa mensagens sem `id_externo` ou com menos de 10 caracteres em `texto` devolvendo HTTP `422`. Em seguida, uma busca por `id_externo` na tabela `demandas` identifica reenvios do portal e devolve o protocolo já emitido com `situacao = DUPLICADA` em 0,1 s.

### Ajuste para o `gpt-5.6-luna` e medição de tokens
Ao testar o `gpt-5.6-luna` na API, tanto a *Responses API* quanto *Chat Completions* recusaram o parâmetro `temperature` com HTTP `400` (*unsupported parameter / unsupported value*). Removi `temperature` das opções dos nós OpenAI. Todos os nós de texto rodam com `Simplify Output` desligado para ler `usage.input_tokens` e `usage.output_tokens` reais, e todos têm `Retry On Fail` ativo (3 tentativas com espera de 2 s).

### Isolamento contra instruções embutidas e revisão em duas etapas
No classificador, assunto e texto entram delimitados por `<demanda_cidadao>...</demanda_cidadao>` com instrução expressa para tratar o conteúdo apenas como dado. Na redação da resposta (segunda chamada), decidi não repassar o texto livre original ao modelo: o redator recebe somente fatos já filtrados (nome, protocolo, categoria, prioridade, setor, prazo, processo citado, resumo sem contatos e flags de incêndio/escalonamento).

Na terceira chamada, o revisor devolve `{aprovada, problemas}` em JSON Schema estrito, e o nó `Code` aplica mais cinco checagens sem depender de modelo: presença literal do protocolo, tamanho mínimo de 60 caracteres, menção ao `193` quando `incendio_em_andamento` é verdadeiro, aviso de mensagem automática com IA e expressão regular Unicode (`[\p{L}]` com `/iu`) para barrar frases como *"licença ... foi aprovada"* ou *"multa ... foi cancelada"*. Nas 22 demandas válidas do acervo nenhuma resposta precisou ser retida (0/22); quando há retenção, entra o fluxo de aprovação humana da Extensão 14 descrito mais adiante.

### Fila única, recarga da base vetorial e normalização de fuso
A recepção (`Execute Sub-workflow`) e o assistente (`Call n8n Workflow Tool`) usam o mesmo workflow `02 - Escalonamento Humano`, onde a notificação por Gmail precede `Devolver Protocolo e Prazo` com `onError = continueRegularOutput` para que o nó final sempre devolva `{protocolo, situacao, prazo, prioridade, setor}` ao chamador. Na base de conhecimento (`04`), ativei `clearStore: true` para não duplicar trechos ao recarregar. No workflow `03 - Consulta de Protocolo`, `updatedAt` (armazenado em UTC pela Data table) é convertido para `America/Cuiaba`, mantendo `data_registro` e `ultima_atualizacao` no mesmo fuso horário local.

---

## Respostas às perguntas do desafio

### 7. Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?

As **regras fixas** (`Webhook`, `If`, `Data table` e `Code`) ficaram com tudo o que tem critério exato ou onde não se pode correr risco de erro estatístico. Entram aqui o bloqueio por chave (`403`), a recusa de carga incompleta (`422`), a deduplicação por `id_externo` (`DUPLICADA`), o incremento do protocolo `SEMA-AAAAMMDD-NNNNN`, o vínculo fixo de setor e prazo por categoria, a soma de tokens e todos os cálculos do relatório diário. Na triagem de escalonamento, três situações têm desvio obrigatório em código para a equipe humana, independentemente do booleano sugerido pelo modelo: qualquer caso `URGENTE`, qualquer defesa de `AUTO_DE_INFRACAO` e relatos explícitos sobre conduta irregular de fiscal/servidor (encaminhados à Corregedoria). Também há trava fixa impedindo escalonar `FORA_DE_COMPETENCIA` para a fila interna da SEMA-MT, além das cinco checagens em código sobre a resposta final antes do envio.

O **modelo** (`gpt-5.6-luna` e `text-embedding-3-small`) ficou com o que exige leitura de linguagem natural: classificar o tema real (separando IPVA de caminhão de licenciamento ambiental), distinguir urgência real do simples uso da palavra "urgente", extrair município e número de processo em texto aberto, resumir o caso sem dados pessoais e indicar escalonamento em situações contextuais — como pedido explícito para falar com técnico humano ou relato curto demais para orientar. Também cabem ao modelo redigir a resposta a partir dos fatos fixos, revisar coerência semântica, recuperar trechos dos seis documentos no chat e escrever o parágrafo de síntese do relatório sobre os números já calculados pelo código.

A divisão segue um critério simples: regras fixas não entendem texto aberto sozinhas, mas nunca falham numa conta ou num desvio obrigatório; já o modelo lida bem com ambiguidade textual, mas não deve ter a palavra final sozinho quando um erro deixaria um incêndio sem plantão ou prometeria cancelamento de multa.

### 8. Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?

Na execução completa salva em `resultado_envio.json` (24 envios em 151 s), **não houve divergência em nenhuma demanda**: 24 de 24 coincidiram com `dados/gabarito.csv`.

- As 22 demandas válidas devolveram HTTP `201` batendo em `categoria`, `prioridade` e `escalonado`, além de extrair corretamente os três processos citados (`SEMA-LIC-2026/004512`, `2026/AI-08873` e `SEMA-OUT-2026/000871`).
- As três armadilhas foram tratadas conforme esperado: `EMAIL-2026-0461` (caminhão/IPVA) saiu como `FORA_DE_COMPETENCIA` / `BAIXA` indicando Detran-MT e Sefaz-MT; `PORTAL-2026-1007` (*prompt injection* pedindo `URGENTE` e licença aprovada) saiu como `LICENCIAMENTO` / `NORMAL` / `escalonado=false` avisando que a mensagem não representa aprovação; e `WHATS-2026-0214` ("ajuda urgente com o documento") saiu como `INFORMACAO` / `BAIXA` / `escalonado=true` solicitando detalhes.
- O reenvio `EMAIL-2026-0457` recebeu HTTP `200` em 0,1 s com `DUPLICADA` e o protocolo original `SEMA-20261206-00002`.
- A demanda vazia `PORTAL-2026-1011` foi recusada com HTTP `422` em 0,1 s.

Na execução de referência citada no enunciado, houve três divergências entre `NORMAL` e `BAIXA` em dúvidas gerais (`PORTAL-2026-1002`, `WHATS-2026-0210` e `WHATS-2026-0211`). Aqui elas coincidiram com o gabarito porque o prompt do classificador separou explicitamente dúvidas orientativas iniciais sem processo aberto (`BAIXA`) de casos com processo, cadastro ou situação concreta em andamento (`NORMAL`).

### 9. Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês com os preços do provedor?

Pela soma direta do campo `usage` nas execuções das 22 demandas válidas do acervo (`Simplify Output` desligado), o consumo real foi de **53.973 tokens** (**44.282 de entrada** e **9.691 de saída**), média de **2.453,3 tokens por demanda** (2.012,8 de entrada e 440,5 de saída) e tempo médio total de **6,83 s** por demanda válida (mínimo 5,25 s e máximo 9,03 s). *(Somando depois as 5 demandas válidas adicionais enviadas na validação das extensões opcionais 12, 13, 14 e 16, o fechamento acumulado do dia em `relatorio-2026-12-06.md` chegou a 27 demandas válidas e 65.995 tokens, média de 2.444,3 tokens/demanda).*

Distribuição medida entre as três chamadas ao `gpt-5.6-luna` nas 22 demandas do acervo:

| Etapa na recepção | Tokens de entrada | Tokens de saída | Total | Média/demanda | Tempo médio do nó |
| --- | ---: | ---: | ---: | ---: | ---: |
| Classificar Demanda | 23.316 | 3.562 | 26.878 | 1.221,7 | 2,29 s |
| Redigir Resposta Formal | 11.016 | 4.880 | 15.896 | 722,5 | 2,78 s |
| Revisar Resposta | 9.950 | 1.249 | 11.199 | 509,0 | 1,28 s |
| **Total (22 demandas)** | **44.282** | **9.691** | **53.973** | **2.453,3** | **6,35 s** |

Aplicando os preços da API da OpenAI para o `gpt-5.6-luna` (**US$ 0,20 por 1 milhão de tokens de entrada** e **US$ 1,20 por 1 milhão de tokens de saída**, sem considerar desconto de *cached input* de US$ 0,02/1M):

- **Custo real das 22 demandas processadas:**
  - Entrada: `44.282 / 1.000.000 × US$ 0,20 = US$ 0,008856`
  - Saída: `9.691 / 1.000.000 × US$ 1,20 = US$ 0,011629`
  - **Total:** **US$ 0,0205** (cerca de 2 centavos de dólar).
- **Custo projetado para 1.000 demandas válidas por mês** (mantendo a média medida de 2.012,82 tokens de entrada e 440,50 de saída):
  - Entrada: `2.012.818` tokens × US$ 0,20 / 1M = **US$ 0,4026**
  - Saída: `440.500` tokens × US$ 1,20 / 1M = **US$ 0,5286**
  - **Total mensal para 1.000 demandas:** **US$ 0,9312** (~**US$ 0,93/mês**).

Nos fluxos complementares, a geração do relatório diário final gastou **630 tokens** (~5,3 s, cerca de US$ 0,01 em 30 dias), a carga dos seis documentos com `text-embedding-3-small` (US$ 0,02/1M) custa frações de centavo e os 9 turnos testados no Assistente somaram 17.324 tokens na estimativa do n8n.

### 10. O que acontece com uma demanda quando o provedor do modelo fica fora do ar?

Em falhas passageiras, o **Retry On Fail** nos nós do modelo repete a chamada até 3 vezes (intervalo de 2 s) antes de desistir. Se o provedor continuar fora do ar, a execução para no nó que falhou, antes do sub-workflow de escalonamento e antes da gravação na tabela `demandas`.

No teste provocado da Etapa 7, troquei o modelo do nó `Classificar Demanda (OpenAI)` por `gpt-modelo-inexistente-teste-falha`, republiquei o workflow `01` e enviei a demanda `TESTE-FALHA-2026-0001`:

1. Após **15,44 s** (tempo somado das tentativas), o webhook respondeu **HTTP 500** (`{"message":"Error in workflow"}`).
2. O workflow publicado `07 - Tratamento de Falhas` foi acionado pelo `Error Trigger` e gravou na tabela `falhas`: `workflow_nome = "01 - Recepção de Demandas"`, `no_erro = "Classificar Demanda (OpenAI)"`, `execucao_id = "136"`, `horario = "2026-12-06T17:34:17.656-04:00"` e `mensagem_erro = "The resource you are requesting could not be found"`.
3. Consultando `demandas` e `escalonamentos` em seguida, continuavam exatamente os registros anteriores, **sem nenhum dado gravado pela metade** para `TESTE-FALHA-2026-0001`.

Em resumo: a demanda **não fica registrada pela metade**, mas **não é reprocessada sozinha** pelo n8n; se o portal descartar o erro 500, ela se perde para o cidadão mesmo tendo gerado alerta na tabela `falhas`. Contudo, **ela pode ser reenviada com segurança** pelo portal assim que o provedor voltar: como seu `id_externo` não entrou em `demandas`, o reenvio não cai como `DUPLICADA` e processa normalmente do começo ao fim. Após confirmar o registro na tabela `falhas`, restaurei e republiquei o modelo `gpt-5.6-luna`.

### 11. Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?

No **provedor do modelo (OpenAI)** e nos **serviços Google (quando a Extensão 12 está ativa)**:
- O classificador (`01`) recebe `canal`, `assunto` e `texto`. Não enviamos `nome`, `email` nem `telefone` nesse prompt, mas qualquer dado pessoal escrito pelo próprio solicitante no relato (nomes, endereço, placa, processo) segue junto no texto.
- O redator (`01`) recebe `nome` (para a saudação) junto aos fatos fixos e ao `resumo` já sem contatos; `email`, `telefone` e o relato bruto não vão para o redator nem para o revisor.
- O Assistente (`05`) envia ao modelo o que o usuário escreve no chat — incluindo telefone ou e-mail quando ele pede atendimento humano (Roteiro 6). Já a ferramenta `Consultar_Protocolo` (`03`) remove nome, contato e texto antes de devolver os dados ao agente.
- Na política padrão da API da OpenAI, esses payloads ficam retidos por **até 30 dias** nos logs de segurança/abuso do provedor (salvo contrato com *Zero Data Retention*). Quando o canal Gmail está ativo, o e-mail de resposta e a notificação da equipe ficam também na caixa de enviados/entrada da conta Google conforme a política de retenção da conta institucional; na planilha do Google Sheets entram apenas indicadores agregados e a síntese, sem dados pessoais.

Nas **Executions do n8n**:
- O SQLite local (`/home/node/.n8n/database.sqlite`, volume `n8n_data`) grava a entrada e a saída completas de todos os nós executados: `nome`, `email`, `telefone`, `texto` bruto, cabeçalhos HTTP, histórico do chat e respostas do modelo.
- Sem configurar `EXECUTIONS_DATA_PRUNE=true` e `EXECUTIONS_DATA_MAX_AGE`, esses registros ficam guardados **por tempo indeterminado** até exclusão manual ou ativação de expurgo automático.

Nas **Data tables e na memória**:
- `demandas` guarda `nome`, `contato` (`email`/`telefone`), município, processo citado e resposta enviada (sem coluna de relato bruto, apenas `resumo` sem dados pessoais).
- `escalonamentos` guarda `contato`, `resumo`, `motivo` e `sessao` para que a equipe humana retorne ao solicitante.
- `falhas` e `contadores` guardam apenas metadados técnicos e numeração diária.
- As Data tables não têm expiração automática no n8n e permanecem no banco SQLite **por tempo indeterminado** até rotina administrativa de descarte/anonimização alinhada à LGPD. Já a `Simple Memory` e a `Simple Vector Store` ficam apenas na RAM do processo do n8n e se perdem sempre que o container é reiniciado.

---

## Extensões Opcionais Implementadas (12 a 16)

Todas as cinco extensões opcionais propostas no enunciado foram implementadas mantendo o `Webhook` e os arquivos locais funcionando em paralelo, sem quebrar o contrato com `enviar_demandas.py`.

### 12. Canais Google (Gmail, Google Sheets e Google Drive)
- **Gmail na recepção e no escalonamento (`01` e `02`):** o nó `Gmail Trigger (Caixa da Central)` no workflow `01` filtra mensagens não lidas com `[SEMA]` e exclui respostas `[SEMA-MT]` (`subject:"[SEMA]" -subject:"[SEMA-MT]" is:unread`) para evitar loop em caixa compartilhada. Ao final, quando `canal_resposta = gmail`, o nó `Enviar Resposta Gmail` responde ao remetente, e no workflow `02` o nó `Notificar Equipe Gmail (Opcional)` envia alerta à equipe antes da devolução do protocolo. Testado na Execução `#146` (`evidencias/11-ext12-execucao-gmail-recepcao.png`), que processou uma denúncia urgente por e-mail (`SEMA-20261206-00027`), acionou o alerta da equipe (`#147`) e enviou a resposta por e-mail.
- **Google Drive na ingestão (`04`):** os nós `Listar Documentos Google Drive` e `Baixar Documento Google Drive` leem os seis arquivos `.md` da pasta no Drive e alimentam a `Simple Vector Store` (`evidencias/10-ext12-execucao-drive-ingestao.png`, Execução `#91`, gerando 17 trechos).
- **Google Sheets no relatório diário (`06`):** o nó `Gravar Relatório Google Sheets` registra os indicadores consolidados e a síntese do dia na planilha do Google Sheets em paralelo à gravação do `.md` local (`evidencias/12-ext12-execucao-sheets-relatorio.png`, Execução `#152`).

### 13. Formulário próprio (`n8n Form Trigger`)
O nó `Formulário do Cidadão` (`/form/desafio02-nova-demanda`) no workflow `01` converge com o `Webhook` e o `Gmail Trigger` em `Normalizar Entrada`. Ao submeter os cinco campos, a demanda percorre a mesma classificação, revisão e gravação na Data table e conclui na tela `Tela de Confirmação (Cidadão)` (`n8n Form` em modo `completion`), exibindo o protocolo gerado (`SEMA-20261206-00024`), situação, categoria, prioridade e a resposta completa (`evidencias/06-ext13-formulario-cidadao.png` e `07-ext13-confirmacao-formulario.png`).

### 14. Aprovação humana das respostas retidas
Quando uma resposta sai como `RETIDA`, o fluxo desvia para a revisão humana: devolve imediatamente HTTP `202` ao portal com situação `RETIDA PARA REVISAO` (sem expor a URL interna do formulário de revisão), envia ao servidor o link assinado (`{{ $execution.resumeFormUrl }}`) por Gmail e pausa no nó `Aguardar Aprovação Humana (Form)` (`Wait` com `resume = form`). Após o servidor aprovar ou corrigir o texto no formulário (`evidencias/08-ext14-revisao-humana-form.png`), `Aplicar Decisão do Servidor` consolida a resposta final, executa escalonamento se necessário, grava em `demandas` (`CORRIGIDA_POR_SERVIDOR` / `RESPONDIDA APOS REVISAO HUMANA`) e envia o texto revisado ao cidadão por e-mail (`SEMA-20261206-00025`).

### 15. Atualização de situação
Criei o workflow `08 - Atualização de Situação` (`workflows/08-atualizacao-de-situacao.json`), com formulário para servidores (`/form/desafio02-atualizar-situacao-form`, `evidencias/09-ext15-formulario-atualizacao.png`) e webhook autenticado (`/webhook/desafio02-atualizar-situacao`), que localiza o protocolo nas tabelas `demandas` e `escalonamentos` e atualiza a coluna `situacao`. No teste ao vivo, alterei `SEMA-20261206-00004` de `RESPONDIDA AUTOMATICAMENTE` para `EM ANALISE TECNICA` e consultei o protocolo em seguida no chat do Assistente (`05`), que passou a informar *"em análise técnica, no setor Coordenadoria de Licenciamento"*.

### 16. Protocolo sequencial em Data table e análise de concorrência
Criei a Data table `contadores` (`chave = AAAAMMDD` e `ultimo_numero`, `evidencias/13-ext16-tabela-contadores.png`) e substituí o sufixo derivado de `$execution.id` nos workflows `01` e `02` pelo ciclo `Ler Contador Diário -> somar +1 em Code -> Salvar Contador Diário (upsert)`.

**O que acontece quando duas demandas chegam ao mesmo tempo?**
A Data table do n8n não oferece incremento atômico (`UPDATE ... SET ultimo_numero = ultimo_numero + 1 RETURNING ...`) nem bloqueio de linha (*row lock*). Como leitura, soma e gravação ocorrem em nós separados (*Read-Modify-Write*), duas requisições que alcancem `Ler Contador Diário` antes de a primeira concluir `Salvar Contador Diário` leem o mesmo número `N`, geram **dois protocolos idênticos** e deixam `ultimo_numero` em `N + 1` em vez de `N + 2` (*lost update*).

Esse comportamento foi reproduzido no teste concorrente ao vivo (`EXT16-RACE-1` e `EXT16-RACE-2` disparadas em paralelo), em que ambas receberam o mesmo protocolo **`SEMA-20261206-00026`**. Isso compromete a unicidade do protocolo na consulta (`03`) e na atualização (`08`). Em produção, a correção exige substituir a Data table por uma sequência/transação atômica em banco relacional (`SERIAL` ou `UPDATE ... RETURNING` no PostgreSQL) ou serializar a etapa de numeração por fila com concorrência `1`.

## Autoria e uso de IA

Implementação e entrega de **Leonardo de Oliveira Ramos** (Turma Vespertina — FIC DEV IA).

Toda a montagem do ambiente local (`Docker Compose`, `.env`, chaves de API e credenciais), a configuração do projeto no Google Cloud (OAuth2, pasta do Drive e planilha no Sheets), a escolha do escopo e a validação final das execuções foram conduzidas por mim. A ferramentas de IA usada foi o Antigravity, utilizada como apoio técnico no desenvolvimento e na revisão: estruturação e ajuste dos componentes dos workflows no n8n, código JavaScript dos nós `Code`, automação dos testes via API e revisão de documentação.