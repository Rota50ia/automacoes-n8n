# N8N — Guia de Workflows da Empresa

> Criado em: 11/03/2026 | Auditado por: Pedro Valerio
> Fonte da verdade: inspeção direta nos workflows do n8n
> Base Notion de clientes: `3198e0b0-0194-8193-89ce-db6d8a44c9fa` (Clientes — Onboarding)

---

## ÍNDICE

1. [MAESTRO — Produto Principal](#maestro)
2. [C-Series — SLA e Monitoramento CS](#c-series)
3. [V-Series — Vendas](#v-series)
4. [H-Series — Handoff](#h-series)
5. [MOTOR — Automações Operacionais](#motor)
6. [HUB — Infraestrutura WhatsApp](#hub)
7. [JARVIS / AIOS Chat — IA Conversacional](#jarvis)
8. [CLONES IA](#clones)
9. [CONTEÚDO](#conteudo)
10. [SETUP / ONE-SHOT](#setup)
11. [Desativados Relevantes](#desativados)

---

## 1. MAESTRO — Produto Principal {#maestro}

### `IqdBwNUmJZGjkuxa` — MAESTRO — Captura de Leads
**Status:** ✅ Ativo
**Trigger:** Webhook POST `/webhook/maestro-captura`
**O que faz:**
1. Recebe lead da página de captura (nome + WhatsApp)
2. Formata o número de telefone (adiciona DDI 55 se necessário)
3. Registra lead no Notion (`Plano: Lead Captura`, campo `WhatsApp`)
4. Envia MSG 1 imediatamente (boas-vindas personalizada)
5. Aguarda 2h → verifica se comprou → se não: envia MSG 2 (apresentação)
6. Aguarda 22h → verifica → MSG 3 (dor)
7. Aguarda 24h → verifica → MSG 4 (12 consultores)
8. Aguarda 24h → verifica → MSG 5 (7 dias)
9. Aguarda 24h → verifica → MSG 6 (oferta fundador R$997)
10. Aguarda 24h → verifica → MSG 7 (última chance + link Eduzz)

**Stop condition:** Antes de cada MSG 2-7, consulta Notion pelo WhatsApp. Se `data_pagamento_confirmado` estiver preenchida, a sequência para silenciosamente.
**Destino das msgs:** UazAPI (`edilsonmorais.uazapi.com`, instância `edilson_empresa`)

---

### `h4u95c4u5ik6duW3` — MAESTRO — Pos-Compra
**Status:** ✅ Ativo
**Trigger:** Webhook POST `/webhook/maestro-pos-compra` (Eduzz dispara ao confirmar pagamento)
**O que faz:**
1. Recebe payload do Eduzz com dados do comprador
2. Valida se status é `paid` / `approved` / `pago` (filtra chargebacks e pendentes)
3. Cria registro no Notion com: Nome, Plano=MAESTRO, Valor=R$997, `data_pagamento_confirmado`, `Status=PAGAMENTO-PENDENTE`
4. Envia WhatsApp para Edilson: alerta de nova compra com dados completos + instrução de ação
5. Envia WhatsApp para o comprador: confirmação de acesso
6. Retorna 200 OK para o Eduzz

**Atenção:** O registro criado aqui é o que os C-series monitoram para disparar SLAs.

---

### `hcvoEy2o3Rd7zJCr` — MAESTRO — Calculadora MRR
**Status:** ✅ Ativo
**Trigger:** Webhook (`/webhook/calculadora-mrr`)
**O que faz:** Recebe dados financeiros e calcula MRR (Monthly Recurring Revenue) da operação MAESTRO. Retorna métricas de receita recorrente.

---

## 2. C-Series — SLA e Monitoramento CS {#c-series}

> Todos consultam o Notion (`3198e0b0`) e disparam alertas WhatsApp quando SLAs são violados.
> Execução: Cron ou Schedule Trigger (verificação periódica)

### `ilBasyAlIXlXEX0L` — C1 — SLA Welcome Client (4h)
**Status:** ✅ Ativo | **Intervalo:** A cada 30 minutos
**O que faz:** Busca clientes que têm `data_pagamento_confirmado` + `data_handoff_recebido` preenchidos mas `data_welcome_enviado` em branco há mais de 4h. Alerta Edilson no WhatsApp para enviar a mensagem de boas-vindas imediatamente.

---

### `OwUATGq2TXi86Msl` — C2 — SLA Diagnóstico (48h)
**Status:** ✅ Ativo
**O que faz:** Monitora clientes que ainda não receberam o diagnóstico (`data_diagnostico_entregue` vazio) 48h após o welcome. Alerta CS para não perder o prazo.

---

### `gjl5G9DsrPRTlzFi` — C3 — SLA Kit Scripts (54h/72h/108h)
**Status:** ✅ Ativo
**O que faz:** Monitora entrega do kit de scripts ao cliente. Dispara alertas em 3 momentos: 54h, 72h e 108h após o welcome se `data_scripts_entregues` ainda estiver vazio.

---

### `PT7jEhran583ANRG` — C4 — SLA Check-in DIA 7
**Status:** ✅ Ativo
**O que faz:** Verifica se o check-in do dia 7 foi realizado (`data_checkin_dia7`). Alerta CS caso esteja próximo ou já tenha passado o prazo sem registro.

---

### `nGSNBrTDGFwgbYOZ` — C9 — Lembrete Formulário 24h
**Status:** ✅ Ativo
**O que faz:** Verifica clientes com `data_handoff_recebido` preenchido mas `data_formulario_preenchido` vazio há mais de 24h. Lembra o CS de cobrar o preenchimento do formulário de diagnóstico.

---

### `8jM05oFZU0FPS08J` — C10 — Alerta Formulário 48h
**Status:** ✅ Ativo
**O que faz:** Segunda camada de alerta para formulário não preenchido — agora com urgência maior (48h). Escala para Edilson se ainda não foi resolvido.

---

### `9UonpffPzTFencrq` — C11 — Deadline Resgate D+14 (CRÍTICO)
**Status:** ✅ Ativo
**O que faz:** Alerta crítico para clientes que chegaram ao D+14 sem ter `Status Onboarding = ATIVO`. Aciona protocolo de resgate: CS deve intervir antes que o cliente solicite garantia.

---

### `mbrkooqNM4VTLdln` — C12 — Deadline Absoluto D+30
**Status:** ✅ Ativo | **Trigger:** Cron 9h diário
**O que faz:** Diariamente às 9h verifica clientes com welcome há mais de 30 dias que ainda não estão como ATIVO, CHURNED ou GARANTIA. Envia alerta crítico no WhatsApp: lista de clientes + contagem de dias. Ação imediata obrigatória.

---

### `u53iA4rXLEJVRwBH` — C13 — Deadline Extensão D+37
**Status:** ✅ Ativo | **Trigger:** Cron 9h diário
**O que faz:** Mesmo que C12, mas para clientes em extensão (37 dias). Alerta final antes do prazo de garantia expirar definitivamente. Mensagem: "EXTENSÃO EXPIRADA — Acionar protocolo imediatamente."

---

## 3. V-Series — Vendas {#v-series}

> Todos recebem eventos via webhook e disparam notificações WhatsApp para o CEO.

### `zscLpV8qw1mFwsNi` — V1 — Alerta Novo Lead
**Status:** ✅ Ativo | **Webhook:** `/webhook/aios-novo-lead`
**O que faz:** Recebe dados de um novo lead (nome, email, telefone, origem) e envia alerta WhatsApp para Edilson com os dados completos + chamada para ação de follow-up imediato.

---

### `zKI0DmdgIoNBNjvD` — V2 — Follow-up Automático
**Status:** ✅ Ativo
**O que faz:** Automação de follow-up para leads que não responderam. Dispara mensagens de acompanhamento em intervalos programados.

---

### `LXiMDTptp8eXKbg4` — V3 — Relatório Diário 18h
**Status:** ✅ Ativo | **Trigger:** Cron 18h diário
**O que faz:** Gera e envia relatório diário de vendas às 18h no WhatsApp do CEO. Consolida métricas do dia: leads, follow-ups, conversões.

---

### `oFjlXsTAI9bEsAd5` — V4 — Lead Quente (Score 80+)
**Status:** ✅ Ativo
**O que faz:** Monitora leads com score de qualificação >= 80. Quando um lead atinge esse threshold, dispara alerta urgente no WhatsApp para ação imediata do closer.

---

### `s3OETh82VN5B9S1Q` — V5 — Celebração de Venda Fechada
**Status:** ✅ Ativo
**O que faz:** Recebe evento de venda fechada e envia mensagem comemorativa no WhatsApp interno. Registra a conquista para o time.

---

## 4. H-Series — Handoff {#h-series}

### `vpQTAWD8DNysGee9` — H2 — Handoff Vendas → CS (D+0 Ativação)
**Status:** ✅ Ativo
**O que faz:** Automatiza o handoff do cliente de Vendas para CS no dia da ativação (D+0). Preenche `data_handoff_recebido` no Notion e notifica o CS responsável. É o gatilho que inicia toda a cadência de SLA (C1-C13).

---

## 5. MOTOR — Automações Operacionais {#motor}

### `OXM6Fv3g4AMMdO9F` — MOTOR — Onboarding Completo (CS1 Diagnóstico + CS2 Scripts)
**Status:** ✅ Ativo
**O que faz:** Orquestra as duas primeiras etapas do onboarding:
- **CS1 Diagnóstico:** Gera e envia o diagnóstico inicial do cliente usando os consultores IA
- **CS2 Scripts:** Gera e envia o kit de scripts personalizado por perfil (Músico / Produtor / Escola / Infoprodutor)
É o workflow mais complexo do CS — consome os templates do Notion e os clones IA.

---

## 6. HUB — Infraestrutura WhatsApp {#hub}

### `KzUFYoTdFsrOYHtW` — HUB — Notificações WhatsApp Interno
**Status:** ✅ Ativo | **ID:** `KzUFYoTdFsrOYHtW`
**O que faz:** Hub central de roteamento de notificações internas via WhatsApp. Outros workflows chamam este hub para enviar mensagens, garantindo ponto único de configuração de credenciais e instância UazAPI.

---

## 7. JARVIS / AIOS Chat — IA Conversacional {#jarvis}

### `kCyhDyPoEbbAXG1M` — JARVIS AIOS — Knowledge Base
**Status:** ✅ Ativo
**O que faz:** Armazena e indexa o knowledge base do JARVIS (assistente IA da empresa). Processa documentos e contextos para alimentar o chat IA com informações da empresa.

---

### `pdlUgUW7TIDidojP` — AIOS Chat — Clone Conversations v2
**Status:** ✅ Ativo
**O que faz:** Gerencia conversas com os clones IA da empresa. Recebe mensagens, roteia para o clone correto (Hormozi, Gerber, etc.) e retorna respostas. Versão 2 da arquitetura conversacional.

---

## 8. CLONES IA {#clones}

### `1UhgDN9M0417ryWw` — CLONE GESTOR DE TRAFEGO (Pedro Sobral)
**Status:** ✅ Ativo
**O que faz:** Clone digital de Pedro Sobral especializado em gestão de tráfego pago. Responde perguntas sobre campanhas Meta/Google com o método e linguagem de Sobral.

---

### `ZyqrKZ0UrGyJycRB` — CLONE IA — ELTON EULER
**Status:** ✅ Ativo
**O que faz:** Clone digital de Elton Euler (músico/educador). Usado para o nicho de educação musical — responde com a metodologia e voz de Euler.

---

### `tJ3V9zBVw94JYo2K` — MENTOR IA APP — Curso Rápido de Cajón
**Status:** ✅ Ativo
**O que faz:** Mentor IA integrado ao app/curso de cajón. Responde dúvidas dos alunos sobre técnicas, exercícios e progressão no instrumento.

---

## 9. CONTEÚDO {#conteudo}

### `dUCc3SH3KU4ilSp1` — 01 — Content Workflow: Schedule & Create Post
**Status:** ✅ Ativo
**O que faz:** Primeira etapa do pipeline de conteúdo. Agenda e cria o post base a partir de um briefing. Aciona o fluxo subsequente (Marketing → Design → Voice).

---

### `4iVdTvqpVsghQabt` — 02 — Content Workflow: Marketing → Design
**Status:** ✅ Ativo
**O que faz:** Segunda etapa. Pega o post criado e envia para o processo de design — aplica identidade visual, formatos de carrossel/story/reels.

---

### `gZFlQuUDbUXNdZbB` — 03 — Content Workflow: Design → Voice (Manual)
**Status:** ✅ Ativo
**O que faz:** Terceira etapa (manual). Aplica a voz/copy final ao conteúdo visual aprovado. Requer aprovação humana antes de publicar.

---

### `vMQX0c060vqzlxii` — Análise de Páginas — Semanal
**Status:** ✅ Ativo | **Trigger:** Semanal
**O que faz:** Faz análise semanal das páginas de vendas e captura (HostGator). Verifica performance, erros e métricas de conversão.

---

### `HydBREEFN8aqrqbA` — SUZANO BLOG
**Status:** ✅ Ativo
**O que faz:** Automação de conteúdo para o blog do projeto Suzano. Gera e publica posts automaticamente.

---

## 10. SETUP / ONE-SHOT {#setup}

> Workflows de configuração única. Ficam ativos mas raramente disparam.

### `X1wrO2fR4Z879PJn` — ONE-SHOT: Criar Database Clientes Onboarding — Notion
**O que faz:** Cria a estrutura do banco "Clientes — Onboarding" no Notion com todos os 30+ campos. Usado apenas uma vez na configuração inicial.

### `nCtorGMZzKpnBgI6` — AIOS SETUP — Criar Templates no Notion (21 templates)
**O que faz:** Cria os 21 templates de reunião/processo no Notion. Configuração inicial do sistema.

### `oT1cqfhZPGxckJBv` — AIOS MEU SETUP — Criar Estrutura Notion
**O que faz:** Cria a estrutura completa do workspace Notion da empresa. Setup inicial.

### `wgd2CANNLFD7K4J9` — SendPulse — Add Email with Auto Token Refresh
**O que faz:** Adiciona emails na lista do SendPulse com renovação automática de token OAuth. Integração de email marketing.

### `wiHzsJroE6KzwTYB` — Enviar Documento AIOS por Email
**O que faz:** Envia documentos/relatórios AIOS por email. Acionado manualmente ou por outros workflows.

### `qzgsidASw9ZW0V2y` — AVISO DE ERROS
**O que faz:** Workflow de monitoramento de erros do n8n. Captura execuções com falha e notifica.

### `9ERxpyvy7JDiKdFQ` — TESTE DISC — EQUIPE 1
### `aOLGHUx61ljTVabq` — TESTE DISC — ABERTO
**O que fazem:** Aplicação do teste DISC para mapeamento de perfil comportamental. Equipe 1 = grupo fechado. Aberto = link público.

---

## 11. Desativados Relevantes {#desativados}

> Existem na estrutura mas não estão rodando. Podem ser ativados quando necessário.

| Workflow | O que faz quando ativo |
|----------|----------------------|
| ⭐ AIOS CS — Alerta NPS Crítico | Monitora NPS baixo e alerta CS para intervenção |
| 🚨 AIOS ADMIN — Alerta Caixa Baixo | Alerta quando saldo caixa cai abaixo do threshold |
| 🐛 AIOS PRODUTO — Bug Crítico Detectado | Notifica squad produto quando bug crítico é reportado |
| 🖥️ AIOS OPS — Monitor de Sistemas | Monitora uptime dos sistemas (n8n, HostGator, UazAPI) |
| SE-DIA0/3/4/5/7 (vários) | Sequências de reengajamento segmentadas por perfil (Mornos, Elegíveis, Dormentes) |

---

## Infraestrutura

| Componente | Valor |
|-----------|-------|
| Instância n8n | `https://edilson-dark-n8n.7lvlou.easypanel.host` |
| UazAPI | `https://edilsonmorais.uazapi.com` |
| Token UazAPI | `de610a98-d2b3-44b2-9098-f71a143f92c1` |
| Instância WhatsApp | `edilson_empresa` |
| WhatsApp CEO | `5562981221474` |
| Notion — Clientes Onboarding | `3198e0b0-0194-8193-89ce-db6d8a44c9fa` |
| Notion Token | `[ver env vars — não expor em repositório público]` |

---

## Mapa de Dependências

```
LEAD ENTRA
    └─► maestro-captura → Notion (Lead Captura) → Sequência 7 msgs

LEAD COMPRA (Eduzz webhook)
    └─► maestro-pos-compra → Notion (PAGAMENTO-PENDENTE) → WhatsApp Edilson + Comprador
             └─► H2 (handoff manual/auto) → Notion (data_handoff_recebido)
                      └─► C1 → SLA Welcome 4h
                      └─► C2 → SLA Diagnóstico 48h
                      └─► C3 → SLA Scripts 54/72/108h
                      └─► C4 → SLA Check-in D7
                      └─► C9/C10 → Lembrete/Alerta Formulário
                      └─► C11 → Deadline Resgate D+14
                      └─► C12 → Deadline Absoluto D+30
                      └─► C13 → Deadline Extensão D+37

NOVO LEAD (CRM)
    └─► V1 → Alerta WhatsApp CEO
    └─► V2 → Follow-up automático
    └─► V4 → Alerta Lead Quente (score 80+)

DIÁRIO
    └─► V3 (18h) → Relatório de vendas
    └─► C12 (9h) → Check D+30
    └─► C13 (9h) → Check D+37
```
