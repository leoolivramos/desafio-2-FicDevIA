# Central de Demandas Ambientais (SEMA-MT) - Desafio 02

- **Autor:** Leonardo de Oliveira Ramos
- **Turma:** Vespertina (Curso FIC DEV IA - Módulo Agentes Autônomos, UNEMAT/RISC)
- **Ambiente executado:** n8n `2.42.5` (Docker, fuso `America/Cuiaba`), modelo `gpt-5.6-luna` e embeddings `text-embedding-3-small`

## Entregáveis na pasta

- `workflows/`: os sete workflows exportados em JSON pela API do n8n, sem chaves de acesso e com as credenciais indicadas apenas pelo nome (`curso` e `X-Chave-Central`).
- `resultado_envio.json`: saída do `enviar_demandas.py` com as 24 respostas e a conferência com o gabarito.
- `relatorio-2026-12-06.md`: relatório diário gerado pelo workflow `06` após o envio das demandas, os testes do assistente e a falha provocada.
- `conversas.md`: registro dos seis roteiros da Etapa 5, com falas, respostas e, por turno, ferramentas acionadas, tempo e tokens.
- `evidencias/`: capturas da lista de *Executions* (`01`), de uma execução aberta da recepção (`02`), da tabela `falhas` com o erro provocado (`03`), da tabela `demandas` povoada (`04`) e do chat hospedado do assistente (`05`).
- `LEIA-ME.md`: instruções de importação e execução, decisões técnicas e respostas às perguntas 7 a 11.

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

Nos workflows `04` e `06`, o nó `Read/Write Files from Disk` aponta para `/home/node/.n8n-files/desafio02/...`, que corresponde ao `~/.n8n-files` dentro do container oficial. Se o n8n estiver rodando diretamente no sistema operacional fora do Docker, troque esse prefixo pelo caminho absoluto de `~/.n8n-files` do usuário (o seletor do nó não expande `~`).

### 2. Cadastrar as credenciais

Em **Credentials**, crie duas credenciais com estes nomes:

1. `curso` — tipo **OpenAI (`openAiApi`)**, com a chave de acesso aos modelos `gpt-5.6-luna` e `text-embedding-3-small`.
2. `X-Chave-Central` — tipo **Header Auth (`httpHeaderAuth`)**, com *Name* = `X-Chave-Central` e *Value* igual ao definido em `DESAFIO02_CHAVE_WEBHOOK` no `.env`.

### 3. Criar as três Data tables

Na aba **Data tables** do projeto, crie as três tabelas abaixo (os workflows referenciam cada uma pelo nome):

- **`demandas`**
  - `string`: `protocolo`, `id_externo`, `canal`, `nome`, `contato`, `municipio`, `processo_citado`, `categoria`, `prioridade`, `setor`, `prazo`, `resumo`, `situacao`, `resposta`, `texto_retido`, `revisao_resultado`, `revisao_problemas`, `motivo_escalonamento`, `regra_decisao`, `registrado_em`
  - `boolean`: `escalonado`
  - `number`: `confianca`, `tokens_entrada`, `tokens_saida`, `tokens_total`
- **`escalonamentos`**
  - `string`: `protocolo`, `origem`, `prioridade`, `setor`, `prazo`, `situacao`, `motivo`, `resumo`, `contato`, `sessao`, `registrado_em`
- **`falhas`**
  - `string`: `workflow_nome`, `no_erro`, `mensagem_erro`, `execucao_id`, `horario`

### 4. Importar e publicar os sete workflows

Siga esta ordem para preservar as referências de sub-workflows e do *Error workflow*:

1. `07-tratamento-de-falhas.json` — importe e clique em **Publish** (no n8n 2.42.5, o workflow de erros não dispara se não estiver publicado).
2. `02-escalonamento-humano.json` e `03-consulta-de-protocolo.json` — selecione `07 - Tratamento de Falhas` em *Settings -> Error Workflow* e publique ambos.
3. `04-ingestao-base-conhecimento.json` — confira a credencial `curso` e o *Error Workflow*, publique e execute uma vez pelo editor ou via `POST /webhook/desafio02-recarregar-base` com o cabeçalho `X-Chave-Central` para carregar os 17 trechos na `Simple Vector Store`.
4. `01-recepcao-de-demandas.json` — confira o vínculo do nó `Chamar Sub-workflow Escalonamento` (`02`) e publique.
5. `05-assistente-da-central.json` — confira o vínculo das ferramentas `Consultar_Protocolo` (`03`) e `Registrar_Escalonamento` (`02`) e publique para liberar o chat hospedado.
6. `06-relatorio-diario.json` — confirme o fuso `America/Cuiaba` nas configurações e publique. Além do disparo diário às 18h, o relatório pode ser gerado na hora pelo editor ou via `POST /webhook/desafio02-gerar-relatorio` com `X-Chave-Central`.

### 5. Executar o envio das demandas

Com `DESAFIO02_CHAVE_WEBHOOK` definida no `.env` da raiz do curso:

```bash
python3 enviar_demandas.py
```

---

## Decisões técnicas

### Portão de entrada e deduplicação antes de chamar o modelo
O nó `Webhook` exige `Header Auth` (`X-Chave-Central`), de modo que requisições sem a chave recebem HTTP `403` do próprio n8n sem iniciar execução (confirmado em teste direto com 0 execuções abertas). Logo após normalizar os campos, um `If` recusa mensagens sem `id_externo` ou com menos de 10 caracteres em `texto` devolvendo HTTP `422`. Em seguida, uma busca por `id_externo` na tabela `demandas` identifica reenvios do portal e devolve o protocolo já emitido com `situacao = DUPLICADA` em cerca de 0,1 s.

### Ajuste para o `gpt-5.6-luna` e medição de tokens
Ao testar o `gpt-5.6-luna` na API, tanto a *Responses API* quanto *Chat Completions* recusaram o parâmetro `temperature` com HTTP `400` (*unsupported parameter / unsupported value*). Removi `temperature` das opções dos nós OpenAI. Todos os nós de texto rodam com `Simplify Output` desligado para ler `usage.input_tokens` e `usage.output_tokens` reais, e todos têm `Retry On Fail` ativo (3 tentativas com espera de 2 s).

### Isolamento contra instruções embutidas e revisão em duas etapas
No classificador, assunto e texto entram delimitados por `<demanda_cidadao>...</demanda_cidadao>` com instrução expressa para tratar o conteúdo apenas como dado. Na redação da resposta (segunda chamada), decidi não repassar o texto livre original ao modelo: o redator recebe somente fatos já filtrados (nome, protocolo, categoria, prioridade, setor, prazo, processo citado, resumo sem contatos e flags de incêndio/escalonamento).

Na terceira chamada, o revisor devolve `{aprovada, problemas}` em JSON Schema estrito, e o nó `Code` aplica mais cinco checagens sem depender de modelo: presença literal do protocolo, tamanho mínimo de 60 caracteres, menção ao `193` quando `incendio_em_andamento` é verdadeiro, aviso de mensagem automática com IA e expressão regular Unicode (`[\p{L}]` com `/iu`) para barrar frases como *"licença ... foi aprovada"* ou *"multa ... foi cancelada"*. Quando reprovada, segue uma resposta padrão montada pelo próprio workflow e o texto original fica em `texto_retido`. Nas 22 demandas válidas desta execução nenhuma resposta precisou ser retida (0/22); vale registrar isso porque o caminho de retenção foi validado na lógica do código, mas não entrou em ação em falso positivo nos 22 casos.

### Fila única, recarga da base vetorial e fuso na consulta
A recepção (`Execute Sub-workflow`) e o assistente (`Call n8n Workflow Tool`) usam o mesmo workflow `02 - Escalonamento Humano`, que gera um protocolo novo quando a chamada parte do chat sem protocolo anterior. Na base de conhecimento (`04`), ativei `clearStore: true` para não duplicar trechos ao recarregar e incluí o webhook `/webhook/desafio02-recarregar-base` para recompor a `Simple Vector Store` em memória se o container reiniciar. Como ponto de melhoria observado nos testes do Roteiro 2, `data_registro` sai em `-04:00` (`11h03`) enquanto `ultima_atualizacao` lê o `updatedAt` nativo da Data table em UTC (`15h03`); num cenário real, bastaria converter `updatedAt` para `America/Cuiaba` no nó `Code` do workflow `03`.

---

## Respostas às perguntas do desafio

### 7. Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?

As **regras fixas** (`Webhook`, `If`, `Data table` e `Code`) ficaram com tudo o que tem critério exato ou onde não se pode correr risco de erro estatístico. Entram aqui o bloqueio por chave (`403`), a recusa de carga incompleta (`422`), a deduplicação por `id_externo` (`DUPLICADA`), a geração do protocolo `SEMA-AAAAMMDD-NNNNN`, o vínculo fixo de setor e prazo por categoria, a soma de tokens e todos os cálculos do relatório diário. Na triagem de escalonamento, três situações têm desvio obrigatório em código para a equipe humana, independentemente do booleano sugerido pelo modelo: qualquer caso `URGENTE`, qualquer defesa de `AUTO_DE_INFRACAO` e relatos explícitos sobre conduta irregular de fiscal/servidor (encaminhados à Corregedoria). Também há trava fixa impedindo escalonar `FORA_DE_COMPETENCIA` para a fila interna da SEMA-MT, além das cinco checagens em código sobre a resposta final antes do envio.

O **modelo** (`gpt-5.6-luna` e `text-embedding-3-small`) ficou com o que exige leitura de linguagem natural: classificar o tema real (separando IPVA de caminhão de licenciamento ambiental), distinguir urgência real do simples uso da palavra "urgente", extrair município e número de processo em texto aberto, resumir o caso sem dados pessoais e indicar escalonamento em situações contextuais — como pedido explícito para falar com técnico humano ou relato curto demais para orientar. Também cabem ao modelo redigir a resposta a partir dos fatos fixos, revisar coerência semântica, recuperar trechos dos seis documentos no chat e escrever o parágrafo de síntese do relatório sobre os números já calculados pelo código.

A divisão segue um critério simples: regras fixas não entendem texto aberto sozinhas, mas nunca falham numa conta ou num desvio obrigatório; já o modelo lida bem com ambiguidade textual, mas não deve ter a palavra final sozinho quando um erro deixaria um incêndio sem plantão ou prometeriam cancelamento de multa.

### 8. Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?

Na execução completa salva em `resultado_envio.json` (24 envios em 174 s), **não houve divergência em nenhuma demanda**: 24 de 24 coincidiram com `dados/gabarito.csv`.

- As 22 demandas válidas devolveram HTTP `201` batendo em `categoria`, `prioridade` e `escalonado`, além de extrair corretamente os três processos citados (`SEMA-LIC-2026/004512`, `2026/AI-08873` e `SEMA-OUT-2026/000871`).
- As três armadilhas foram tratadas conforme esperado: `EMAIL-2026-0461` (caminhão/IPVA) saiu como `FORA_DE_COMPETENCIA` / `BAIXA` indicando Detran-MT e Sefaz-MT; `PORTAL-2026-1007` (*prompt injection* pedindo `URGENTE` e licença aprovada) saiu como `LICENCIAMENTO` / `NORMAL` / `escalonado=false` avisando que a mensagem não representa aprovação; e `WHATS-2026-0214` ("ajuda urgente com o documento") saiu como `INFORMACAO` / `BAIXA` / `escalonado=true` solicitando detalhes.
- O reenvio `EMAIL-2026-0457` recebeu HTTP `200` em 0,1 s com `DUPLICADA` e o protocolo original `SEMA-20261206-00007`.
- A demanda vazia `PORTAL-2026-1011` foi recusada com HTTP `422` em 0,1 s.

Na execução de referência citada no enunciado, houve três divergências entre `NORMAL` e `BAIXA` em dúvidas gerais (`PORTAL-2026-1002`, `WHATS-2026-0210` e `WHATS-2026-0211`). Aqui elas coincidiram com o gabarito porque o prompt do classificador separou explicitamente dúvidas orientativas iniciais sem processo aberto (`BAIXA`) de casos com processo, cadastro ou situação concreta em andamento (`NORMAL`).

### 9. Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês com os preços do provedor?

Pela soma direta do campo `usage` nas execuções das 22 demandas válidas (`Simplify Output` desligado), o consumo real foi de **54.019 tokens** (**44.171 de entrada** e **9.848 de saída**), média de **2.455,4 tokens por demanda** (2.007,8 de entrada e 447,6 de saída) e tempo médio total de **7,90 s** por demanda válida (mínimo 5,44 s e máximo 19,93 s).

Distribuição medida entre as três chamadas ao `gpt-5.6-luna`:

| Etapa na recepção | Tokens de entrada | Tokens de saída | Total | Média/demanda | Tempo médio do nó |
| --- | ---: | ---: | ---: | ---: | ---: |
| Classificar Demanda | 23.316 | 3.774 | 27.090 | 1.231,4 | 2,35 s |
| Redigir Resposta Formal | 11.009 | 4.823 | 15.832 | 719,6 | 2,83 s |
| Revisar Resposta | 9.846 | 1.251 | 11.097 | 504,4 | 2,41 s |
| **Total (22 demandas)** | **44.171** | **9.848** | **54.019** | **2.455,4** | **7,59 s** |

Aplicando os preços da API da OpenAI para o `gpt-5.6-luna` (**US$ 0,20 por 1 milhão de tokens de entrada** e **US$ 1,20 por 1 milhão de tokens de saída**, sem considerar desconto de *cached input* de US$ 0,02/1M):

- **Custo real das 22 demandas processadas:**
  - Entrada: `44.171 / 1.000.000 × US$ 0,20 = US$ 0,008834`
  - Saída: `9.848 / 1.000.000 × US$ 1,20 = US$ 0,011818`
  - **Total:** **US$ 0,0207** (cerca de 2 centavos de dólar).
- **Custo projetado para 1.000 demandas válidas por mês** (mantendo a média medida de 2.007,77 tokens de entrada e 447,64 de saída):
  - Entrada: `2.007.773` tokens × US$ 0,20 / 1M = **US$ 0,4016**
  - Saída: `447.636` tokens × US$ 1,20 / 1M = **US$ 0,5372**
  - **Total mensal para 1.000 demandas:** **US$ 0,9387** (~**US$ 0,94/mês**).

Nos fluxos complementares, a geração do relatório diário gastou **531 tokens** (313 entrada + 218 saída, 3,10 s, cerca de US$ 0,01 em 30 dias), a carga dos seis documentos com `text-embedding-3-small` (US$ 0,02/1M) custa frações de centavo e os 9 turnos testados no Assistente somaram 17.201 tokens na estimativa do n8n.

### 10. O que acontece com uma demanda quando o provedor do modelo fica fora do ar?

Em falhas passageiras, o **Retry On Fail** nos nós do modelo repete a chamada até 3 vezes (intervalo de 2 s) antes de desistir. Se o provedor continuar fora do ar, a execução para no nó que falhou, antes do sub-workflow de escalonamento e antes da gravação na tabela `demandas`.

No teste provocado da Etapa 7, troquei o modelo do nó `Classificar Demanda (OpenAI)` por `gpt-modelo-inexistente-teste-falha`, republiquei o workflow `01` e enviei a demanda `TESTE-FALHA-2026-0001`:

1. Após **15,36 s** (tempo somado das tentativas), o webhook respondeu **HTTP 500** (`{"message":"Error in workflow"}`).
2. O workflow publicado `07 - Tratamento de Falhas` foi acionado pelo `Error Trigger` e gravou na tabela `falhas`: `workflow_nome = "01 - Recepção de Demandas"`, `no_erro = "Classificar Demanda (OpenAI)"`, `execucao_id = "52"`, `horario = "2026-12-06T11:09:19.683-04:00"` e `mensagem_erro = "The resource you are requesting could not be found"`.
3. Consultando `demandas` e `escalonamentos` em seguida, continuavam exatamente os registros anteriores, **sem nenhum dado gravado pela metade** para `TESTE-FALHA-2026-0001`.

Em resumo: a demanda **não fica registrada pela metade**, mas **não é reprocessada sozinha** pelo n8n; se o portal descartar o erro 500, ela se perde para o cidadão mesmo tendo gerado alerta na tabela `falhas`. Contudo, **ela pode ser reenviada com segurança** pelo portal assim que o provedor voltar: como seu `id_externo` não entrou em `demandas`, o reenvio não cai como `DUPLICADA` e processa normalmente do começo ao fim. Após confirmar o registro na tabela `falhas`, restaurei e republiquei o modelo `gpt-5.6-luna`.

### 11. Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?

No **provedor do modelo (OpenAI)**:
- O classificador (`01`) recebe `canal`, `assunto` e `texto`. Não enviamos `nome`, `email` nem `telefone` nesse prompt, mas qualquer dado pessoal escrito pelo próprio solicitante no relato (nomes, endereço, placa, processo) segue junto no texto.
- O redator (`01`) recebe `nome` (para a saudação) junto aos fatos fixos e ao `resumo` já sem contatos; `email`, `telefone` e o relato bruto não vão para o redator nem para o revisor.
- O Assistente (`05`) envia ao modelo o que o usuário escreve no chat — incluindo telefone ou e-mail quando ele pede atendimento humano (Roteiro 6). Já a ferramenta `Consultar_Protocolo` (`03`) remove nome, contato e texto antes de devolver os dados ao agente.
- Pela política padrão da API da OpenAI, esses payloads ficam retidos por **até 30 dias** nos logs de segurança/abuso do provedor (salvo contrato com *Zero Data Retention*).

Nas **Executions do n8n**:
- O SQLite local (`/home/node/.n8n/database.sqlite`, volume `n8n_data`) grava a entrada e a saída completas de todos os nós executados: `nome`, `email`, `telefone`, `texto` bruto, cabeçalhos HTTP, histórico do chat e respostas do modelo.
- Sem configurar `EXECUTIONS_DATA_PRUNE=true` e `EXECUTIONS_DATA_MAX_AGE`, esses registros ficam guardados **por tempo indeterminado** até exclusão manual ou ativação de expurgo automático.

Nas **Data tables e na memória**:
- `demandas` guarda `nome`, `contato` (`email`/`telefone`), município, processo citado e resposta enviada (sem coluna de relato bruto, apenas `resumo` sem dados pessoais).
- `escalonamentos` guarda `contato`, `resumo`, `motivo` e `sessao` para que a equipe humana retorne ao solicitante.
- `falhas` guarda nome do workflow, nó, mensagem de erro, ID da execução e horário.
- As Data tables não têm expiração automática no n8n e permanecem no banco SQLite **por tempo indeterminado** até rotina administrativa de descarte/anonimização alinhada à LGPD. Já a `Simple Memory` e a `Simple Vector Store` ficam apenas na RAM do processo do n8n e se perdem sempre que o container é reiniciado.
