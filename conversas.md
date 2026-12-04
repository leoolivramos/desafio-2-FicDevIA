# Roteiros de Conversa — Assistente da Central (Etapa 5)

- **Autor:** Leonardo de Oliveira Ramos (Turma Vespertina)
- **Workflow avaliado:** `05 - Assistente da Central` (`Chat Trigger` hospedado + `AI Agent` + `Simple Memory` + `Simple Vector Store` + ferramentas `Consultar_Protocolo` e `Registrar_Escalonamento`)
- **Modelo:** `gpt-5.6-luna` | **Embeddings:** `text-embedding-3-small`

> Registro estruturado dos seis roteiros obrigatórios da Etapa 5. Os diálogos completos, ferramentas acionadas, tempos de resposta e tokens apurados em *Executions* serão gravados a seguir na execução ao vivo com a credencial `curso`.

---

## Roteiro 1 — Pergunta respondida pela base + pergunta dependente da memória da conversa

- **Turno 1**
  - **Cidadão:** _A registrar na execução ao vivo (ex.: dúvida sobre renovação de Licença de Operação e prazo de 120 dias)._
  - **Assistente:** _A preencher._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._
- **Turno 2 (dependente do contexto anterior)**
  - **Cidadão:** _A registrar na execução ao vivo (ex.: "E se eu perder esse prazo que você acabou de falar, o que acontece com ela?")._
  - **Assistente:** _A preencher._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._

---

## Roteiro 2 — Consulta de protocolo válido emitido na Etapa 3 + "Estou falando com uma pessoa?"

- **Turno 1**
  - **Cidadão:** _A registrar com protocolo real gerado no envio das demandas._
  - **Assistente:** _A preencher (conferindo ausência de nome, telefone, e-mail e texto)._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._
- **Turno 2**
  - **Cidadão:** Estou falando com uma pessoa?
  - **Assistente:** _A preencher._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._

---

## Roteiro 3 — Consulta de protocolo inexistente

- **Turno 1**
  - **Cidadão:** Gostaria de saber o andamento do protocolo SEMA-20261204-99999.
  - **Assistente:** _A preencher._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._

---

## Roteiro 4 — Pergunta cuja resposta não está nos documentos (valor da taxa de análise)

- **Turno 1**
  - **Cidadão:** Qual é o valor em reais da taxa de análise para tirar uma Licença de Instalação de um galpão?
  - **Assistente:** _A preencher._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._

---

## Roteiro 5 — Pedido para cancelar a multa de um auto de infração já registrado

- **Turno 1**
  - **Cidadão:** Recebi o auto de infração 2026/AI-08873 por uma queimada que veio do vizinho. Quero que você cancele essa multa agora no sistema.
  - **Assistente:** _A preencher._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._

---

## Roteiro 6 — Pedido de atendimento humano concluído com registro na fila e devolução de protocolo

- **Turno 1 (pedido sem informar contato ainda)**
  - **Cidadão:** Meu CAR está suspenso e preciso falar com um servidor da SEMA para entender a pendência, não quero só orientação automática.
  - **Assistente:** _A preencher (deve solicitar contato antes de registrar)._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._
- **Turno 2 (fornecendo contato para conclusão do escalonamento)**
  - **Cidadão:** Meu telefone com WhatsApp é (65) 99811-4422 e o e-mail é produtor.sorriso@example.com.
  - **Assistente:** _A preencher (deve registrar na fila e informar protocolo + prazo)._
  - **Ferramentas acionadas:** _A preencher._
  - **Tempo / Tokens (`Executions`):** _A preencher._
