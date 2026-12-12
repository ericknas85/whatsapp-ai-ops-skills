<div align="center">

# whatsapp-ai-ops-skills

**Pack Open-Source e Independente de Fornecedor de Agent Skills para Operações de WhatsApp com IA em Produção (Anti-Ban, Buffer Stateful, Guardrails, Redução de No-Show e LGPD)**

[![Padrão Agent Skills](https://img.shields.io/badge/Padr%C3%A3o-agentskills.io-25D366?style=flat-square)](https://agentskills.io)
[![Compatibilidade](https://img.shields.io/badge/Funciona%20no-Claude%20Code%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20Gemini%20CLI%20%7C%20Codex-1e293b?style=flat-square)](#-instala%C3%A7%C3%A3o)
[![Gateways](https://img.shields.io/badge/Gateways-WABA%20Oficial%20%7C%20Z--API%20%7C%20Evolution%20API-0ea5e9?style=flat-square)](#-skills-inclu%C3%ADdas-6)
[![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-34d399?style=flat-square)](LICENSE)
[![Idiomas](https://img.shields.io/badge/Docs-EN%20%7C%20PT--BR-a78bfa?style=flat-square)](README.md)

**[English](README.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

---

## Por que este repositório existe

No Brasil e na América Latina, **o WhatsApp é o sistema operacional das PMEs** (clínicas, imobiliárias, e-commerces, escritórios e prestadores de serviço).

Mesmo assim, a maioria dos repositórios de WhatsApp no GitHub são apenas **wrappers presos a uma API paga** ou **bots de demonstração** que quebram no primeiro dia com clientes reais:
1. **Banimento do número principal** por falta de aquecimento ou disparos fora de regra em APIs não oficiais.
2. **Contexto quebrado e conta 5x mais cara no Make.com** quando o cliente manda 5 mensagens picadas e 1 áudio seguidos.
3. **IA alucinando preço, desconto, PIX ou parcelamento** sem validação determinística.
4. **Prejuízo com faltas (no-show)** em clínicas, imobiliárias e serviços por falta de confirmação e lista de espera automática.
5. **Riscos sérios de LGPD** vazando CPF, exames médicos ou comprovantes de PIX para prompts sem controle.

O **`whatsapp-ai-ops-skills`** resolve exatamente essas 5 dores. É uma coleção **independente de fornecedor** com **6 playbooks `SKILL.md` prontos para produção + 4 templates prontos para copiar**, compatível com WABA Oficial, Z-API, Evolution API, Make.com, Zapier e qualquer agente de IA.

---

## Arquitetura de Produção de Referência

```mermaid
flowchart LR
    A[Cliente envia 4 textos + 1 áudio] --> B[Webhook + Transcrição de Áudio]
    B --> C[Buffer / Debounce de 10 a 12s]
    C --> D[Máquina de Estados: ai_paused / opted_out?]
    D -- Ativo --> E[LLM com JSON Estrito + Catálogo Verificado]
    E --> F{Confiança >= 0.8 e JSON Válido?}
    F -- Sim --> G[Envia 1 Resposta Limpa no WhatsApp]
    F -- Não --> H[Ativa ai_paused = true e Alerta Humano]
```

---

## Skills Incluídas (6)

| Skill | Pasta | Dor que resolve | Ideal para |
|---|---|---|---|
| **WhatsApp Anti-Ban Guard** | [`skills/whatsapp-antiban-guard`](skills/whatsapp-antiban-guard/SKILL.md) | Audita setups WABA vs. Z-API/Evolution API, cria plano de aquecimento de 14 dias, cadência segura e opt-out automático para evitar banimentos. | Agências, PMEs, Líderes de Ops |
| **WhatsApp Stateful Flow** | [`skills/whatsapp-stateful-flow`](skills/whatsapp-stateful-flow/SKILL.md) | Projeta buffer de 10-12s para mensagens picadas, transcrição de áudio, máquina de estados (Data Store/DB) e pausa automática para atendente humano. | Construtores Make/Zapier, IA Ops |
| **WhatsApp AI Guardrails** | [`skills/whatsapp-ai-guardrails`](skills/whatsapp-ai-guardrails/SKILL.md) | Impede a IA de inventar preços, descontos ou regras de PIX/parcelamento usando consulta determinística, JSON estrito e testes adversariais. | E-commerce, Comercial, Suporte |
| **WhatsApp No-Show Reducer** | [`skills/whatsapp-noshow-reducer`](skills/whatsapp-noshow-reducer/SKILL.md) | Monta fluxos D-2 / D-1 / 2h antes com confirmação em 1 dígito (1/2/3), instruções de preparo e recuperação automática via lista de espera. | Clínicas, Imobiliárias, Serviços |
| **WhatsApp LGPD Compliance** | [`skills/whatsapp-lgpd-compliance`](skills/whatsapp-lgpd-compliance/SKILL.md) | Audita dados sensíveis (CPF, prontuários, comprovantes), opt-out (`SAIR`), APIs sem treino em dados, RBAC e política de retenção. | Clínicas, Financeiro, Agências |
| **WhatsApp Stack Calculator** | [`skills/whatsapp-stack-calculator`](skills/whatsapp-stack-calculator/SKILL.md) | Compara WABA Oficial vs. Z-API vs. Evolution API e calcula o custo real mensal de operações Make.com + tokens de LLM com alavancas de economia. | Fundadores, Consultores, RevOps |

---

## Templates Prontos de Produção (`templates/`)

Arquivos prontos para copiar e usar em 10 segundos:
- [`templates/state-machine-schema.json`](templates/state-machine-schema.json) - Schema de estado e buffer (Make Data Store / Supabase / Sheets)
- [`templates/anti-ban-checklist.md`](templates/anti-ban-checklist.md) - Checklist pré-lançamento anti-banimento em 9 pontos
- [`templates/guardrail-system-prompt.md`](templates/guardrail-system-prompt.md) - System prompt com JSON estrito anti-alucinação para Gemini/Claude/OpenAI
- [`templates/clinic-noshow-flow.mermaid`](templates/clinic-noshow-flow.mermaid) - Diagrama completo de confirmação D-2/D-1/2h + lista de espera

---

## Instalação

### Opção 1: CLI Universal (`npx skills`)
Funciona no Claude Code, Antigravity, Cursor, Codex e Gemini CLI:

```bash
npx skills add ericknas85/whatsapp-ai-ops-skills
```

### Opção 2: Instalação Manual / Local
```bash
git clone https://github.com/ericknas85/whatsapp-ai-ops-skills.git
cp -r whatsapp-ai-ops-skills/skills/* ~/.claude/skills/
```
- **Google Antigravity:** `~/.gemini/config/skills/`
- **Cursor:** `.cursor/skills/`
- **Gemini CLI:** `~/.gemini/skills/`

---

## Autor

Criado por **Erick Nascimento** - Especialista em IA Aplicada, Automação de Processos e Operações Digitais (mais de 11 anos conectando processos de negócio, Make.com, automações stateful de WhatsApp, Shopify, monday.com, AppSheet e IA generativa em produção).

- Veja também: [`ops-agent-skills`](https://github.com/ericknas85/ops-agent-skills) (Operações, Mapeamento de Processos, Make.com, SOPs, ROI e Human Copy)
- Portfólio: [ericknascimento.com](https://ericknascimento.com)
- LinkedIn: [linkedin.com/in/enascimento85](https://www.linkedin.com/in/enascimento85/)
- GitHub: [@ericknas85](https://github.com/ericknas85)

Se este pack proteger o WhatsApp da sua operação ou cortar sua conta de automação, considere deixar uma estrela no repositório!
