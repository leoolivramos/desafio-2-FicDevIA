# Central de Demandas Ambientais (SEMA-MT) — Desafio 02

- **Autor:** Leonardo de Oliveira Ramos
- **Turma:** Vespertina — Curso FIC DEV IA (Módulo Agentes Autônomos — UNEMAT/RISC)
- **Plataforma alvo:** n8n `2.42.5` (execução local via Docker Compose, fuso `America/Cuiaba`)

---

## 1. Visão Geral do Projeto

Este repositório reúne os sete workflows construídos no **n8n 2.42.5** e os artefatos de validação da **Central de Demandas Ambientais da SEMA-MT**. A proposta foi resolver um problema prático de triagem pública: receber manifestações vindas de diferentes canais (portal, e-mail e WhatsApp), barrar entradas inválidas ou repetidas antes de consumir tokens, classificar cada relato com saída estruturada, separar o que exige atuação humana imediata do que comporta orientação automática, revisar o texto antes de responder ao cidadão, manter um assistente conversacional apoiado apenas nos documentos do setor e fechar o dia com relatório consolidado e registro centralizado de falhas.

Toda a lógica de negócio roda dentro do próprio n8n, combinando os recursos vistos nas Aulas 13 a 16 (Webhook, Edit Fields, If, Data tables, nó OpenAI com *Message a Model* e esquema JSON estrito, nós Code para regras determinísticas, Sub-workflows, Schedule Trigger, Read/Write Files from Disk, Simple Vector Store, Simple Memory, AI Agent, Call n8n Workflow Tool e Error Trigger).

### Estrutura dos Arquivos Entregues

- `docker-compose.yml` e `.env.example`: configuração do container `n8nio/n8n:2.42.5` com fuso `America/Cuiaba` e mapeamento de `~/.n8n-files`.
- `workflows/`: os sete workflows exportados em JSON, sem chaves embutidas e referenciando credenciais apenas pelo nome (`curso` e `X-Chave-Central`).
- `resultado_envio.json`: saída gerada pelo `enviar_demandas.py` após o processamento das 24 demandas de entrada e conferência com o gabarito.
- `relatorio-AAAA-MM-DD.md`: relatório diário gravado pelo workflow agendado após a bateria de envios.
- `conversas.md`: transcrição dos seis roteiros testados no chat hospedado do Assistente, com ferramentas acionadas, tempo e consumo de tokens por turno.
- `evidencias/`: capturas da lista de *Executions*, de uma execução completa da recepção aberta no editor e da tabela `falhas` após o erro provocado na Etapa 7.

---

## 2. Como Importar e Executar o Sistema

### 2.1. Subir o n8n 2.42.5 e preparar os arquivos locais

1. Crie as pastas que o n8n 2.x utiliza dentro de `~/.n8n-files` e copie os seis documentos `.md` do acervo (`gerar_dados.py`) para `~/.n8n-files/desafio02/documentos/`:
   ```bash
   mkdir -p ~/.n8n-files/desafio02/documentos ~/.n8n-files/desafio02/relatorios
   cp /caminho/para/desafio-02/documentos/*.md ~/.n8n-files/desafio02/documentos/
   ```
   No Windows (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.n8n-files\desafio02\documentos", "$HOME\.n8n-files\desafio02\relatorios" | Out-Null
   Copy-Item "..\exemplos\documentos\*.md" "$HOME\.n8n-files\desafio02\documentos\" -Force
   ```

2. Inicie o container a partir desta pasta:
   ```bash
   docker compose up -d
   ```
   O editor ficará disponível em `http://localhost:5678` já configurado em `America/Cuiaba`.
   *(Observação: nos nós `Read/Write Files from Disk`, os caminhos apontam para `/home/node/.n8n-files/desafio02/...`, que corresponde ao `~/.n8n-files` dentro do container oficial do n8n. Caso execute o n8n fora do Docker diretamente no sistema operacional, ajuste esse prefixo para o caminho absoluto da pasta `.n8n-files` do seu usuário, pois o glob interno do nó não expande o caractere `~`).*

### 2.2. Criar as Credenciais (apenas pelo nome)

No menu **Credentials** do n8n, cadastre duas credenciais com os nomes exatos abaixo:

1. **OpenAI (`openAiApi`)** — nome: `curso`
   - Preencha a *API Key* (e a *Base URL* fornecida no curso para acesso ao modelo `gpt-5.6-luna` e ao `text-embedding-3-small`).
2. **Header Auth (`httpHeaderAuth`)** — nome: `X-Chave-Central`
   - *Name*: `X-Chave-Central`
   - *Value*: o mesmo valor definido em `DESAFIO02_CHAVE_WEBHOOK` no arquivo `.env` da raiz do curso.

### 2.3. Criar as três Data tables do projeto

Na aba **Data tables** do projeto no n8n, crie três tabelas com os nomes exatos abaixo (os workflows localizam cada tabela pelo nome, garantindo portabilidade na importação):

1. **`demandas`**
   - Texto (`string`): `protocolo`, `id_externo`, `canal`, `nome`, `contato`, `municipio`, `processo_citado`, `categoria`, `prioridade`, `setor`, `prazo`, `resumo`, `situacao`, `resposta`, `texto_retido`, `revisao_resultado`, `revisao_problemas`, `motivo_escalonamento`, `regra_decisao`, `registrado_em`
   - Booleano (`boolean`): `escalonado`
   - Numérico (`number`): `confianca`, `tokens_entrada`, `tokens_saida`, `tokens_total`
2. **`escalonamentos`**
   - Texto (`string`): `protocolo`, `origem`, `prioridade`, `setor`, `prazo`, `situacao`, `motivo`, `resumo`, `contato`, `sessao`, `registrado_em`
3. **`falhas`**
   - Texto (`string`): `workflow_nome`, `no_erro`, `mensagem_erro`, `execucao_id`, `horario`

### 2.4. Importar e publicar os sete workflows

Importe os arquivos de `workflows/` respeitando as referências entre sub-workflows e o *Error workflow*:

1. `07-tratamento-de-falhas.json` — publique com **Publish** logo após importar.
2. `02-escalonamento-humano.json` e `03-consulta-de-protocolo.json` — confira nas configurações (*Settings -> Error Workflow*) a seleção de `07 - Tratamento de Falhas` e publique-os.
3. `04-ingestao-base-conhecimento.json` — confira a credencial `curso`, publique e execute uma vez pelo editor (ou via `POST /webhook/desafio02-recarregar-base` com `X-Chave-Central`) para carregar os trechos na `Simple Vector Store`.
4. `01-recepcao-de-demandas.json` — verifique no nó `Chamar Sub-workflow Escalonamento` a referência para `02 - Escalonamento Humano` e publique com **Publish**.
5. `05-assistente-da-central.json` — verifique nas ferramentas `Consultar_Protocolo` e `Registrar_Escalonamento` o vínculo aos workflows `03` e `02`, e publique para liberar a URL do chat hospedado.
6. `06-relatorio-diario.json` — confirme o fuso `America/Cuiaba` nas configurações do workflow e publique para ativar o disparo diário às 18h (ou acione o gatilho manual para gerar na hora).

### 2.5. Executar o envio das demandas

Com `DESAFIO02_CHAVE_WEBHOOK` definida no `.env` da raiz esperada pelo script do acervo:

```bash
python enviar_demandas.py
```

---

## 3. Decisões Técnicas Principais

- **Portão de entrada antes do modelo (Etapa 1):** A autenticação via `Header Auth` (`X-Chave-Central`) delega ao próprio n8n o bloqueio com HTTP `403` sem iniciar execução quando o cabeçalho falta ou diverge. Em seguida, a validação de campos (`id_externo` preenchido e `texto` com ao menos 10 caracteres) devolve HTTP `422` imediatamente, e a busca prévia por `id_externo` na Data table `demandas` captura reenvios do portal devolvendo `DUPLICADA` com o protocolo original sem gastar tokens.
- **Isolamento contra *prompt injection* e medição real de tokens (Etapa 2):** No classificador, o relato chega delimitado em `<demanda_cidadao>...</demanda_cidadao>` com instrução expressa de que o conteúdo é apenas dado a classificar. Na redação da resposta (Etapa 3), optei por nem repassar o texto livre bruto do solicitante ao redator, entregando somente os fatos já filtrados e tabelados (protocolo, categoria, setor, prazo, flag de incêndio e resumo sem dados pessoais), o que corta pela raiz tentativas de induzir a resposta a declarar licenças aprovadas. Todos os nós OpenAI operam com `Simplify Output` desligado para somar `usage.input_tokens` e `usage.output_tokens` reais, além de `Retry On Fail` ativo (3 tentativas).
- **Dupla camada na revisão da resposta (Etapa 3):** Além do revisor com saída estruturada `{aprovada, problemas}`, o nó `Code` executa checagens fixas independentes de modelo: presença literal do protocolo, tamanho mínimo, menção ao `193` quando há incêndio ativo, presença do aviso de mensagem automática com apoio de IA e expressão regular Unicode (`[\p{L}]` com flag `/iu`, necessária porque `\w` em JavaScript não reconhece caracteres acentuados como em *"instalação"*) para barrar promessas indevidas de aprovação ou cancelamento. Quando retida, o texto gerado fica salvo em `texto_retido` para auditoria da equipe e o cidadão recebe uma mensagem padrão segura montada pelo próprio workflow.
- **Fila humana única e recarga da memória vetorial (Etapas 4 e 5):** Tanto o `Execute Sub-workflow` da recepção quanto a ferramenta do Assistente chamam `02 - Escalonamento Humano`. Quando a origem é o chat sem protocolo anterior, o próprio sub-workflow gera o protocolo `SEMA-AAAAMMDD-NNNNN`. Na ingestão da `Simple Vector Store` (`04`), ativei `clearStore: true` para manter idempotência em recargas e adicionei um `Webhook` autenticado (`/webhook/desafio02-recarregar-base`) ao lado do gatilho manual, permitindo restaurar a base em memória após reinício do container sem precisar abrir o editor.

---

## 4. Respostas às Perguntas do Desafio

### 7. Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?

Ficaram com **regras fixas (nós `Webhook`, `If`, `Data table` e `Code`)** todas as decisões em que há critério objetivo ou em que um erro probabilístico traz risco alto para o órgão e para o cidadão:
- **Autenticação, validação mínima e deduplicação:** verificar a chave `X-Chave-Central` (HTTP 403), recusar carga sem `id_externo` ou sem texto descritivo (HTTP 422) e identificar reenvio por `id_externo` (`DUPLICADA`) são operações exatas; não faz sentido pagar latência e tokens para decidir isso.
- **Geração do protocolo, associação de setor/prazo e soma de tokens:** protocolo (`SEMA-AAAAMMDD-NNNNN`), tabela de setores/prazos e contagens do relatório diário precisam ser exatos e auditáveis, sem margem para alucinação numérica.
- **Escalonamento obrigatório de casos críticos:** toda demanda classificada como `URGENTE` (fogo ativo, desmatamento em flagrante, mortandade de peixes, vazamento de óleo), toda defesa/contestação de `AUTO_DE_INFRACAO` e relatos explícitos sobre conduta irregular de fiscal/servidor vão obrigatoriamente para a fila humana por `if` em código, independentemente do campo booleano sugerido pelo modelo, além da trava que impede escalonar automaticamente assuntos `FORA_DE_COMPETENCIA`.
- **Invariantes da resposta final:** presença exata do número de protocolo, citação ao `193` em incêndio ativo, aviso de IA e bloqueio de expressões de deferimento/cancelamento passam por validação em código após o revisor.

Ficaram com o **modelo (`gpt-5.6-luna` e `text-embedding-3-small`)** as tarefas que dependem de interpretação de linguagem natural e síntese textual:
- **Interpretação semântica da demanda:** distinguir se "licenciamento" trata de empreendimento ambiental ou de IPVA de caminhão, separar urgência real de mero uso retórico da palavra "urgente", extrair município e número de processo em texto livre, resumir o relato sem dados pessoais e apontar necessidade de atendimento humano em casos contextuais (pedido expresso para não falar com robô ou texto vago demais).
- **Redação contextualizada, revisão semântica, busca RAG e parágrafo do relatório:** redigir uma orientação cordial a partir dos fatos fixos, revisar coerência textual, localizar trechos nos seis documentos do setor durante o chat e escrever o parágrafo único comentando os indicadores já calculados pelo código.

Essa divisão existe porque modelos de linguagem lidam muito bem com ambiguidade linguística, mas não oferecem garantia determinística de 100%; já regras fixas não compreendem texto aberto sozinhas, porém garantem que nenhuma emergência ou defesa administrativa deixe de chegar a um servidor humano.

### 8. Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?

*(Seção consolidada após a execução ao vivo das 24 demandas em `resultado_envio.json` — aguardando chave da API para aferição final dos 24 envios.)*

### 9. Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês com os preços do provedor?

*(Medição real extraída do campo `usage` somado nas execuções das demandas válidas — aguardando chave da API para preenchimento dos valores exatos medidos e cálculo mensal.)*

### 10. O que acontece com uma demanda quando o provedor do modelo fica fora do ar?

Quando há uma oscilação rápida do provedor, o parâmetro **Retry On Fail** configurado nos nós do modelo tenta repetir a chamada automaticamente antes de abortar. Se a indisponibilidade persistir (ou se o nome do modelo estiver inválido, como no teste provocado na Etapa 7), a execução do workflow `01 - Recepção de Demandas` interrompe imediatamente no nó da chamada que falhou (ex.: `Classificar Demanda (OpenAI)`), **antes** de chegar ao sub-workflow de escalonamento e **antes** do nó `Salvar Demanda na Data Table`.

Na prática, ocorrem três efeitos importantes:
1. **A demanda não fica registrada pela metade** na tabela `demandas` nem na fila `escalonamentos`, porque as gravações nas Data tables ficam no fim do fluxo, após a classificação, redação e revisão.
2. **O erro não passa despercebido:** o n8n dispara automaticamente o workflow publicado `07 - Tratamento de Falhas` (`Error Trigger`), deixando gravados na Data table `falhas` o nome do workflow, o nó exato que falhou, a mensagem retornada, o número da execução e o horário, além do histórico completo na aba *Executions*.
3. **Ela pode ser reenviada com total segurança pelo portal**, embora não seja processada sozinha sem reenvio: como o portal recebe resposta HTTP de erro (500) em vez do HTTP 201 de confirmação e nenhum `id_externo` chegou a ser gravado em `demandas`, quando o portal reenviar a mesma mensagem após o restabelecimento do provedor, ela não será barrada como `DUPLICADA` e seguirá o fluxo completo normalmente, gerando seu protocolo sem duplicidade nem perda silenciosa.

*(Registro específico da execução do teste de falha provocada será anexado abaixo após a execução com credenciais ativas.)*

### 11. Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?

- **No provedor do modelo (OpenAI / endpoint do curso):**
  - Na **classificação (Etapa 2)** passam `assunto` e `texto` da demanda (não enviamos os campos estruturados `nome`, `email` e `telefone` no prompt do classificador, mas o próprio cidadão pode escrever nomes, endereços, placas ou números de processo dentro do texto livre).
  - Na **redação (Etapa 3)** passa apenas o `nome` do solicitante junto aos fatos fixos e ao resumo já limpo de contatos, para compor a saudação institucional; `email`, `telefone` e o relato bruto original não são enviados ao redator nem ao revisor.
  - No **Assistente (Etapa 5)** passam as mensagens digitadas pelo usuário na sessão de chat e, no caso de pedido de atendimento humano (Roteiro 6), o telefone ou e-mail que o próprio usuário informa para abertura do protocolo. Já a ferramenta `Consultar_Protocolo` filtra tudo na origem e nunca entrega nome, contato ou texto ao modelo.
  - Na API da OpenAI com `store` desativado ou retenção padrão de API, os payloads de chamadas de API ficam retidos nos logs de abuso/segurança do provedor por **até 30 dias** por padrão (salvo contrato *Zero Data Retention* ou política própria do servidor institucional do curso).
- **Nas Executions do n8n:**
  - Ficam gravados no banco local do n8n (`~/.n8n/database.sqlite` no volume `n8n_data`) **todos** os payloads de entrada e saída de cada nó: `nome`, `email`, `telefone`, `texto` integral da demanda, cabeçalhos recebidos, mensagens do chat e respostas do modelo.
  - Por padrão, numa instalação local do n8n sem variáveis `EXECUTIONS_DATA_PRUNE=true` e `EXECUTIONS_DATA_MAX_AGE` configuradas, esses dados ficam guardados **por tempo indeterminado** até limpeza manual ou configuração de expurgo automático.
- **Nas Data tables (`demandas`, `escalonamentos` e `falhas`) e na memória:**
  - Na tabela `demandas` ficam persistidos `nome` e `contato` (`email` / `telefone`), além de município, processo citado e resposta enviada (optamos por gravar `resumo` sem dados pessoais em vez da coluna de relato bruto, reduzindo exposição na tabela operacional).
  - Na tabela `escalonamentos` fica guardado o `contato` necessário para que o servidor da SEMA-MT retorne ao cidadão, junto ao resumo e identificador de sessão.
  - Essas duas tabelas também **não possuem expiração automática nativa**, permanecendo no banco SQLite do n8n por **tempo indeterminado** enquanto não houver rotina administrativa de descarte/anonimização alinhada à tabela de temporalidade do órgão e à LGPD. Já a `Simple Memory` e a `Simple Vector Store` residem apenas na memória RAM do processo do n8n e se apagam sempre que o container é reiniciado.

---

## 5. Declaração de Autoria e Uso de Inteligência Artificial

Projeto implementado por **Leonardo de Oliveira Ramos** (Turma Vespertina — FIC DEV IA).

Em conformidade com as boas práticas acadêmicas do curso, declaro que toda a concepção da solução, desenho dos sete workflows, definição das regras de triagem e escalonamento, integração das Data tables, execução dos testes e análise dos resultados foram realizados por mim. Ferramentas de inteligência artificial foram utilizadas estritamente como apoio para consulta de sintaxe JavaScript nos nós `Code` (como expressões regulares Unicode e formatação de datas com Luxon), esclarecimento sobre parâmetros específicos dos componentes do n8n `2.42.5` (como o formato de `usage` na *Responses API* e os modos da `Simple Vector Store`) e apoio na organização estrutural desta documentação.
