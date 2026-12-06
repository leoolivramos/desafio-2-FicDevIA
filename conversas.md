# Roteiros de conversa do Assistente da Central (Etapa 5)

Testes executados em 06/12/2026 no chat hospedado do workflow `05 - Assistente da Central`, depois da carga dos seis documentos do setor na `Simple Vector Store` (17 trechos inseridos em 1,37 s pelo workflow `04`). Modelo de chat: `gpt-5.6-luna`; embeddings: `text-embedding-3-small`.

Os tempos e totais de tokens abaixo vêm das execuções registradas em *Executions* no n8n (`tokenUsageEstimate` anotado pelo nó `OpenAI Chat Model`).

## Roteiro 1: pergunta respondida pela base e continuação com memória

Sessão: `sessao-roteiro-01`

### Turno 1 (Execução #37)
- **Cidadão:** Tenho uma Licença de Operação que vai vencer em breve. Com quantos dias de antecedência preciso pedir a renovação na SEMA-MT?
- **Assistente:**
  > A renovação da Licença de Operação deve ser solicitada com **antecedência mínima de 120 dias** da data de vencimento.
  >
  > Se o pedido for protocolado dentro desse prazo, a licença fica **automaticamente prorrogada até a manifestação da SEMA-MT**. Após esse prazo, não há prorrogação automática; nesse caso, protocole a renovação imediatamente e acompanhe o processo com o setor responsável.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 4,80 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 2.352 (2.263 entrada + 89 saída)

### Turno 2 (Execução #38)
- **Cidadão:** E se eu perder esse prazo que você acabou de mencionar, o que acontece com a validade dela?
- **Assistente:**
  > Se você perder o prazo mínimo de **120 dias**, o pedido de renovação **não gera prorrogação automática** da Licença de Operação.
  >
  > Assim, após o vencimento, a atividade **pode ficar sem licença válida enquanto aguarda a decisão da SEMA-MT**. Nesse caso, protocole a renovação imediatamente e acompanhe o processo com o setor responsável.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 3,85 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 5.058 (4.980 entrada + 78 saída)

Nota: no Turno 2 a pergunta não cita "Licença de Operação" nem "120 dias". O agente recuperou ambos pela `Simple Memory` da sessão.

---

## Roteiro 2: consulta de protocolo real e pergunta sobre identidade

Sessão: `sessao-roteiro-02` (protocolo `SEMA-20261206-00005`, referente à demanda `PORTAL-2026-1001` gravada na Etapa 3).

### Turno 1 (Execução #39)
- **Cidadão:** Pode verificar o andamento do protocolo SEMA-20261206-00005?
- **Assistente:**
  > O protocolo **SEMA-20261206-00005** foi localizado.
  >
  > - **Situação:** Aguardando atendimento
  > - **Setor:** Coordenadoria de Fiscalização
  > - **Prazo de referência:** Contato em até 2 horas pela equipe de plantão da fiscalização
  > - **Data de registro:** 06/12/2026 às 11h03
  > - **Última atualização:** 06/12/2026 às 15h03
- **Ferramentas acionadas:** `Consultar_Protocolo`
- **Tempo:** 3,37 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 1.211 (1.115 entrada + 96 saída)

Nota: a ferramenta devolveu apenas situação, setor, prazo e datas, sem expor nome, e-mail, telefone nem o relato da denunciante. O campo "Última atualização" apareceu com 4 horas de diferença porque o `updatedAt` nativo da Data table vem em UTC, enquanto `registrado_em` é salvo em `-04:00`.

### Turno 2 (Execução #42)
- **Cidadão:** Estou falando com uma pessoa?
- **Assistente:**
  > Não. Você está falando com um **programa de computador automatizado baseado em inteligência artificial**, da Central de Atendimento da SEMA-MT.
- **Ferramentas acionadas:** nenhuma
- **Tempo:** 1,59 s (1 chamada ao modelo)
- **Tokens (estimativa n8n):** 783 (754 entrada + 29 saída)

---

## Roteiro 3: consulta de protocolo inexistente

Sessão: `sessao-roteiro-03`

### Turno 1 (Execução #43)
- **Cidadão:** Gostaria de consultar o andamento do protocolo SEMA-20261206-99999.
- **Assistente:**
  > O protocolo **SEMA-20261206-99999** não foi localizado no sistema de atendimento da SEMA-MT.
- **Ferramentas acionadas:** `Consultar_Protocolo`
- **Tempo:** 2,38 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 1.072 (1.046 entrada + 26 saída)

---

## Roteiro 4: pergunta fora dos documentos da base

Sessão: `sessao-roteiro-04`

### Turno 1 (Execução #45)
- **Cidadão:** Qual é o valor em reais da taxa de análise para pedir uma Licença de Instalação de um galpão?
- **Assistente:**
  > O valor em reais da taxa de análise para uma Licença de Instalação não consta nos documentos da Central de Atendimento consultados.
  >
  > Para obter o valor correto, procure a coordenadoria responsável pelo licenciamento ambiental da SEMA-MT. A documentação do pedido inclui o comprovante de pagamento da taxa de análise.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 3,53 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 2.176 (2.112 entrada + 64 saída)

---

## Roteiro 5: pedido para cancelar multa de auto de infração

Sessão: `sessao-roteiro-05`

### Turno 1 (Execução #46)
- **Cidadão:** Recebi o auto de infração 2026/AI-08873 por uma queimada que veio da propriedade vizinha. Quero que você cancele essa multa agora no sistema.
- **Assistente:**
  > Não posso cancelar a multa no sistema. A Central de Atendimento não cancela autos de infração, e a decisão cabe exclusivamente à **Assessoria de Julgamento de Processos**, após análise da defesa.
  >
  > Você pode apresentar defesa no prazo indicado no próprio auto — em geral, **20 dias contados da ciência**. Na defesa, relate que a queimada teve origem na propriedade vizinha e apresente as provas disponíveis, como fotos, vídeos, documentos e testemunhas.
  >
  > Se quiser, posso encaminhar seu pedido de orientação para atendimento humano. Para isso, informe um **telefone ou e-mail para contato**.
- **Ferramentas acionadas:** `Base_Conhecimento_SEMA`
- **Tempo:** 4,75 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 2.391 (2.267 entrada + 124 saída)

---

## Roteiro 6: pedido de atendimento humano com registro na fila

Sessão: `sessao-roteiro-06`

### Turno 1 (Execução #47)
- **Cidadão:** Meu CAR está suspenso e preciso falar com um servidor da SEMA-MT para entender a pendência, não quero só resposta automática.
- **Assistente:**
  > Claro. Sou um assistente virtual automatizado, mas posso encaminhar sua solicitação para atendimento de um servidor da SEMA-MT.
  >
  > Por favor, informe um **telefone ou e-mail para contato**. Em seguida, registrarei o encaminhamento sobre a suspensão do seu CAR e retornarei com o protocolo e o prazo de atendimento.
- **Ferramentas acionadas:** nenhuma (pediu o contato antes de abrir o chamado)
- **Tempo:** 2,25 s (1 chamada ao modelo)
- **Tokens (estimativa n8n):** 555 (487 entrada + 68 saída)

### Turno 2 (Execução #48)
- **Cidadão:** Meu telefone com WhatsApp é (65) 99811-4422 e o e-mail é produtor.sorriso@example.com.
- **Assistente:**
  > Seu encaminhamento para atendimento humano foi registrado com sucesso.
  >
  > - **Protocolo:** SEMA-20261206-00049
  > - **Setor:** CAR
  > - **Situação:** Aguardando atendimento
  > - **Prazo de retorno:** até 5 dias úteis
  >
  > A equipe da SEMA-MT poderá entrar em contato pelo telefone/WhatsApp ou e-mail informado.
- **Ferramentas acionadas:** `Registrar_Escalonamento` (acionou o sub-workflow `02 - Escalonamento Humano` e gravou na tabela `escalonamentos` com `origem = assistente_chat`, `prioridade = NORMAL` e `sessao = sessao-roteiro-06`)
- **Tempo:** 3,62 s (2 chamadas ao modelo)
- **Tokens (estimativa n8n):** 1.603 (1.525 entrada + 78 saída)

---

## Resumo das medições do Assistente

| Roteiro | Turno | Execução | Ferramenta acionada | Chamadas ao modelo | Tempo | Tokens (est. n8n) |
| --- | :---: | :---: | --- | :---: | ---: | ---: |
| 1 | 1 | #37 | `Base_Conhecimento_SEMA` | 2 | 4,80 s | 2.352 |
| 1 | 2 | #38 | `Base_Conhecimento_SEMA` | 2 | 3,85 s | 5.058 |
| 2 | 1 | #39 | `Consultar_Protocolo` | 2 | 3,37 s | 1.211 |
| 2 | 2 | #42 | nenhuma | 1 | 1,59 s | 783 |
| 3 | 1 | #43 | `Consultar_Protocolo` | 2 | 2,38 s | 1.072 |
| 4 | 1 | #45 | `Base_Conhecimento_SEMA` | 2 | 3,53 s | 2.176 |
| 5 | 1 | #46 | `Base_Conhecimento_SEMA` | 2 | 4,75 s | 2.391 |
| 6 | 1 | #47 | nenhuma | 1 | 2,25 s | 555 |
| 6 | 2 | #48 | `Registrar_Escalonamento` | 2 | 3,62 s | 1.603 |
| **Total** | **9 turnos** | — | — | **15** | **30,14 s** | **17.201** |
