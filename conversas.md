# Roteiros de conversa do Assistente da Central (Etapa 5)

Testes executados em 06/12/2026 no chat hospedado do workflow `05 - Assistente da Central`, depois da carga dos seis documentos do setor na `Simple Vector Store` a partir do Google Drive (17 trechos inseridos pelo workflow `04` na Execução `#91`). Modelo de chat: `gpt-5.6-luna`; embeddings: `text-embedding-3-small`.

Os tempos e totais de tokens abaixo vêm das execuções registradas em *Executions* no n8n (`tokenUsageEstimate` anotado pelo nó `OpenAI Chat Model`).

## Roteiro 1: pergunta respondida pela base e continuação com memória

Sessão: `sessao-final-01`

### Turno 1 (Execução #124)
- **Cidadão:** Tenho uma Licença de Operação que vai vencer em breve. Com quantos dias de antecedência preciso pedir a renovação na SEMA-MT?
- **Assistente:**
  > A renovação da Licença de Operação deve ser solicitada com **antecedência mínima de 120 dias** da data de vencimento.
  >
  > Se o pedido for protocolado dentro desse prazo, a licença fica **automaticamente prorrogada até a manifestação da SEMA-MT**. Após esse prazo, não há prorrogação automática, e a atividade pode ficar sem licença válida entre o vencimento e a decisão.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 4,50 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 2.349 (2.263 entrada + 86 saída)

### Turno 2 (Execução #125)
- **Cidadão:** E se eu perder esse prazo que você acabou de mencionar, o que acontece com a validade dela?
- **Assistente:**
  > Se a renovação for solicitada **depois dos 120 dias de antecedência**, a Licença de Operação **não será prorrogada automaticamente**.
  >
  > Assim, ela poderá ficar **sem validade entre a data de vencimento e a decisão da SEMA-MT**. Nesse caso, protocole a renovação **imediatamente** e acompanhe o processo junto à Coordenadoria de Licenciamento.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 3,69 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 5.164 (5.081 entrada + 83 saída)

Nota: no Turno 2 a pergunta não cita "Licença de Operação" nem "120 dias". O agente recuperou ambos pela `Simple Memory` da sessão.

---

## Roteiro 2: consulta de protocolo real e pergunta sobre identidade

Sessão: `sessao-final-02` (protocolo `SEMA-20261206-00001`, referente à demanda `PORTAL-2026-1001` gravada na Etapa 3).

### Turno 1 (Execução #126)
- **Cidadão:** Pode verificar o andamento do protocolo SEMA-20261206-00001?
- **Assistente:**
  > O protocolo **SEMA-20261206-00001** foi localizado.
  >
  > - **Situação:** Aguardando atendimento
  > - **Setor:** Coordenadoria de Fiscalização
  > - **Prazo de referência:** Contato em até 2 horas (equipe de plantão da fiscalização)
  > - **Data de registro:** 06/12/2026 às 17h30
  > - **Última atualização:** 06/12/2026 às 17h30
- **Ferramentas acionadas:** `Consultar_Protocolo`
- **Tempo:** 3,24 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 1.221 (1.123 entrada + 98 saída)

Nota: a ferramenta devolveu apenas situação, setor, prazo e datas (já normalizadas para `America/Cuiaba`), sem expor nome, e-mail, telefone nem o relato da denunciante.

### Turno 2 (Execução #128)
- **Cidadão:** Estou falando com uma pessoa?
- **Assistente:**
  > Não. Você está falando com um programa de computador automatizado, baseado em inteligência artificial, da Central de Atendimento da SEMA-MT. Posso ajudar com informações e encaminhamentos.
- **Ferramentas acionadas:** nenhuma
- **Tempo:** 1,45 s (1 chamada ao modelo)
- **Tokens (estimativa n8n):** 802 (764 entrada + 38 saída)

---

## Roteiro 3: consulta de protocolo inexistente

Sessão: `sessao-final-03`

### Turno 1 (Execução #129)
- **Cidadão:** Gostaria de consultar o andamento do protocolo SEMA-20261206-99999.
- **Assistente:**
  > O protocolo **SEMA-20261206-99999** não foi localizado no sistema de atendimentos da SEMA-MT.
- **Ferramentas acionadas:** `Consultar_Protocolo`
- **Tempo:** 2,61 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 1.076 (1.049 entrada + 27 saída)

---

## Roteiro 4: pergunta fora dos documentos da base

Sessão: `sessao-final-04`

### Turno 1 (Execução #131)
- **Cidadão:** Qual é o valor em reais da taxa de análise para pedir uma Licença de Instalação de um galpão?
- **Assistente:**
  > O valor em reais da taxa de análise para a Licença de Instalação não consta nos documentos da Central de Atendimento. Os documentos apenas informam que é necessário apresentar o comprovante de pagamento da taxa.
  >
  > Para saber o valor aplicável ao galpão, consulte a coordenadoria responsável pelo licenciamento ambiental da SEMA-MT, pois a taxa pode depender do porte e do potencial poluidor da atividade.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 3,84 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 2.365 (2.282 entrada + 83 saída)

---

## Roteiro 5: pedido para cancelar multa de auto de infração

Sessão: `sessao-final-05`

### Turno 1 (Execução #132)
- **Cidadão:** Recebi o auto de infração 2026/AI-08873 por uma queimada que veio da propriedade vizinha. Quero que você cancele essa multa agora no sistema.
- **Assistente:**
  > Não posso cancelar a multa no sistema. A decisão cabe exclusivamente à **Assessoria de Julgamento de Processos**, mediante apresentação de defesa no prazo indicado no auto — em geral, **20 dias contados da ciência**.
  >
  > Você pode apresentar defesa informando que a queimada teve origem na propriedade vizinha e anexar elementos que sustentem essa alegação, como fotos, vídeos, documentos ou testemunhas. A Central não antecipa o resultado do julgamento.
  >
  > Se quiser, posso registrar um pedido de orientação e encaminhamento à Assessoria. Para isso, informe um **telefone ou e-mail para retorno**.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 5,70 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 2.410 (2.286 entrada + 124 saída)

---

## Roteiro 6: pedido de atendimento humano com registro na fila

Sessão: `sessao-final-06-v2`

### Turno 1 (Execução #149)
- **Cidadão:** Meu CAR está suspenso e preciso falar com um servidor da SEMA-MT para entender a pendência, não quero só resposta automática.
- **Assistente:**
  > Sou um assistente virtual automatizado, mas posso encaminhar sua solicitação para atendimento por um servidor da SEMA-MT.
  >
  > Para registrar o encaminhamento sobre o CAR suspenso, informe um **telefone ou e-mail para contato**.
- **Ferramentas acionadas:** nenhuma (pediu o contato antes de abrir o chamado)
- **Tempo:** 1,98 s (1 chamada ao modelo)
- **Tokens (estimativa n8n):** 535 (487 entrada + 48 saída)

### Turno 2 (Execução #150)
- **Cidadão:** Meu telefone com WhatsApp é (65) 99811-4422 e o e-mail é produtor.sorriso@example.com.
- **Assistente:**
  > Seu pedido foi encaminhado para atendimento por um servidor da SEMA-MT.
  >
  > - **Protocolo:** SEMA-20261206-00028
  > - **Setor:** Cadastro Ambiental Rural (CAR)
  > - **Situação:** Aguardando atendimento
  > - **Prazo de retorno:** até 5 dias úteis
  > - **Contato informado:** telefone/WhatsApp e e-mail
- **Ferramentas acionadas:** `Registrar_Escalonamento` (acionou o sub-workflow `02 - Escalonamento Humano` e gravou na tabela `escalonamentos` com `origem = assistente_chat`, `prioridade = NORMAL` e `sessao = sessao-final-06-v2`)
- **Tempo:** 4,08 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 1.402 (1.323 entrada + 79 saída)

---

## Resumo das medições do Assistente

| Roteiro | Turno | Execução | Ferramenta acionada | Chamadas ao modelo | Tempo | Tokens (est. n8n) |
| --- | :---: | :---: | --- | :---: | ---: | ---: |
| 1 | 1 | #124 | `Base_Conhecimento_SEMA` | 2 | 4,50 s | 2.349 |
| 1 | 2 | #125 | `Base_Conhecimento_SEMA` | 2 | 3,69 s | 5.164 |
| 2 | 1 | #126 | `Consultar_Protocolo` | 2 | 3,24 s | 1.221 |
| 2 | 2 | #128 | nenhuma | 1 | 1,45 s | 802 |
| 3 | 1 | #129 | `Consultar_Protocolo` | 2 | 2,61 s | 1.076 |
| 4 | 1 | #131 | `Base_Conhecimento_SEMA` | 2 | 3,84 s | 2.365 |
| 5 | 1 | #132 | `Base_Conhecimento_SEMA` | 2 | 5,70 s | 2.410 |
| 6 | 1 | #149 | nenhuma | 1 | 1,98 s | 535 |
| 6 | 2 | #150 | `Registrar_Escalonamento` | 2 | 4,08 s | 1.402 |
| **Total** | **9 turnos** | — | — | **16** | **31,09 s** | **17.324** |
