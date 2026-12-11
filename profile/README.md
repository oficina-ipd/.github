# Oficina IPD

[Português](#oficina-ipd--português) · [English](#oficina-ipd--english)

---

## Oficina IPD — Português

<p align="center">
  <img src="https://raw.githubusercontent.com/oficina-ipd/.github/main/assets/logo.png" alt="Oficina IPD" width="160" />
</p>

<p align="center"><strong>Ferramentas open-source pra quem toca o negócio — e não quer virar programador pra isso.</strong></p>

Aqui fica a vitrine pública da comunidade **IA para Donos**. Eu (João Augusto Campos) e a comunidade vamos soltar aqui ferramentas gratuitas, em código aberto, feitas pra dono de pequeno negócio.

Não é mais um cemitério de assinaturas. É coisa que roda **na sua máquina**, com **os seus dados**, com **a sua chave de IA**. Você instala, usa, adapta. Se servir, ótimo. Se quiser melhorar, abre um issue ou um pull request.

### Pra quem é

Pra dono de PME brasileiro que não é técnico — e mesmo assim quer colocar IA e WhatsApp a serviço da operação, sem depender de mais uma mensalidade misteriosa.

Se você programa o dia todo, também é bem-vindo. Mas o README de cada ferramenta é escrito em português claro, pra leigo. Esse é o padrão.

### O padrão da Oficina

Toda ferramenta que entra aqui segue estas regras:

- **Nome** no formato `Donos …` (ex.: Donos Contatos, Donos CRM Zap).
  - *Exceção declarada:* o **CRM do Dono** mantém o nome que já ficou conhecido na comunidade.
  - *Exceção declarada:* a **IPD Code Security** leva o nome da comunidade (IPD), porque é a revisão de código da própria comunidade.
- **README em PT-BR** simples — se um leigo não entende, a gente reescreve.
- **Instalação em um comando** ou via Docker. Sem ritual de 40 passos.
- **Roda na máquina do membro.** Dados ficam locais. Nada vai pra terceiro sem você optar.
  - *Exceção declarada — CRM do Dono:* a demo guarda tudo no navegador; em produção os dados ficam no **seu** projeto Supabase (serviço de terceiro que você mesmo cria e controla). Se você colocar uma chave de IA, as conversas processadas pelos agentes vão para o provedor dessa chave.
  - *Exceção declarada (IPD Code Security):* para revisar, o seu agente de IA envia o código ao provedor dele (Anthropic, OpenAI ou outro), como em qualquer conversa com código. A ICS não tem servidor: o relatório fica na pasta `.ics/` do seu projeto.
- **IA usa a chave do membro.** Você cola a sua. A gente não segura nem cobra uso.
- **Licença clara**, `CHANGELOG`, versões com tag, e **issues abertas** pra feedback.
- **Ferramentas de WhatsApp** são de leitura (read-only), com limite de taxa, e avisam com clareza o risco de banimento e as obrigações de LGPD.
  - *Exceção:* ferramentas podem integrar com o **WPP Engine** (produto de WhatsApp do João) como provedor padrão — ainda assim, o uso fica sob sua responsabilidade e com os avisos de risco.
  - *Exceção declarada — CRM do Dono:* além de ler, ele pode **enviar** mensagens pelo WhatsApp (agentes de IA, com limites de intervalo e entrega ao humano em preço e fechamento). Os limites e riscos estão no README dele.

### Projetos

| Projeto | O que faz | Status |
|---|---|---|
| [**CRM do Dono**](https://github.com/oficina-ipd/crm-do-dono-template) | CRM instalável, com agentes de IA e WhatsApp via WPP Engine | **Disponível (beta)** |
| [**Donos Prompts**](https://github.com/oficina-ipd/donos-prompts) | Prompts e skills prontos (OpenBot e outras IAs). Primeiro: **Caçador de Créditos de IA** | **Disponível (v0.1)** |
| [**IPD Code Security**](https://github.com/oficina-ipd/ipd-code-security) | Revisão de código em duas lentes: o bug que dá prejuízo e a brecha de ataque, com relatório em português para o dono | **Disponível (v0.1)** |
| **Donos Contatos** | Extrai contatos de grupos de WhatsApp pra CSV/vCard, com tags e montagem de listas | Em breve |
| **Donos CRM Zap** | CRM a partir das conversas de WhatsApp, com briefing por IA | Em breve |

O **CRM do Dono** já está no ar como **beta**: o código e o guia de instalação estão no [repositório](https://github.com/oficina-ipd/crm-do-dono-template), e ele ainda está sendo validado com WhatsApp real — leia os avisos do README antes de usar. Os outros dois ainda não foram lançados; quando saírem, o status muda aqui e no repositório do projeto.

### Como instalar (visão geral)

Cada repositório traz o caminho completo. Em geral, é uma destas duas portas:

1. **Um comando** (script de instalação ou `npx` / equivalente), ou
2. **Docker** — sobe o serviço com um `docker compose up`.

Depois disso: cola a sua chave de IA (quando a ferramenta usa IA), lê os avisos de risco (especialmente WhatsApp) e usa.

### Como contribuir e dar feedback

Não precisa ser programador pra ajudar.

1. Abra um **issue** no repositório da ferramenta (tem template de feedback).
2. Conte o que quebrou, o que ficou confuso, ou o que faltou.
3. Se souber código e quiser mandar correção: fork → branch → pull request. Veja o `CONTRIBUTING.md` de cada repo.

Stars e forks ajudam outras pessoas a achar. Se a ferramenta te serviu, deixa uma estrela. É o mínimo que a gente pede.

### Segurança e privacidade

- Os dados da ferramenta ficam **na sua máquina** (ou no ambiente que você escolheu).
- Nada é enviado a serviços de terceiros **sem o seu opt-in**.
- A chave de IA é **sua**. Guarde com cuidado; não compartilhe em issue nem em print.
- WhatsApp não-oficial carrega risco real de banimento. Cada README deixa isso explícito. Use por sua conta e risco, com rate limit e modo leitura sempre que possível.
- LGPD: você é o responsável pelos dados das pessoas que você processa. A ferramenta tenta facilitar o caminho certo — ela não substitui o seu cuidado.

### Comunidade

IA para Donos — comunidade pra donos de pequenos negócios que querem IA no dia a dia, sem virar técnico.

→ [iaparadonos.com](https://www.iaparadonos.com/)

### Licença

Cada repositório carrega a própria licença. **Sugestão padrão da Oficina: MIT.** Assim fica simples de usar, adaptar e redistribuir.

---

## Oficina IPD — English

<p align="center">
  <img src="https://raw.githubusercontent.com/oficina-ipd/.github/main/assets/logo.png" alt="Oficina IPD" width="160" />
</p>

<p align="center"><strong>Open-source tools for people who run a business — and don’t want to become programmers to do it.</strong></p>

This is the public showcase of the **IA para Donos** community. I (João Augusto Campos) and the community will release free, open-source tools here, built for small-business owners.

Not another monthly-subscription graveyard. Things that run **on your machine**, with **your data**, with **your AI key**. You install, use, adapt. If it helps, great. If you want to improve it, open an issue or a pull request.

### Who it’s for

Brazilian SME owners who aren’t technical — and still want AI and WhatsApp working for the business, without yet another mysterious subscription.

If you code all day, you’re welcome too. But every tool README is written in plain Portuguese for laypeople. That’s the standard.

### The Oficina standard

Every tool here follows these rules:

- **Name** in the `Donos …` line (e.g. Donos Contatos, Donos CRM Zap).
  - *Declared exception:* **CRM do Dono** keeps the name already known in the community.
  - *Declared exception:* **IPD Code Security** carries the community’s name (IPD), because it is the community’s own code review.
- **README in plain PT-BR** — if a non-technical person can’t follow it, we rewrite it.
- **Install in one command** or via Docker. No 40-step ritual.
- **Runs on the member’s machine.** Data stays local. Nothing goes to third parties without opt-in.
  - *Declared exception — CRM do Dono:* the demo keeps everything in the browser; in production data lives in **your own** Supabase project (a third-party service you create and control). If you add an AI key, conversations processed by the agents go to that key’s provider.
  - *Declared exception (IPD Code Security):* to review code, your AI agent sends it to the agent’s provider (Anthropic, OpenAI or another), as in any chat about code. ICS has no server: the report stays in your project’s `.ics/` folder.
- **AI uses the member’s own key.** You paste yours. We don’t hold or bill usage.
- **Clear license**, `CHANGELOG`, tagged versions, and **open issues** for feedback.
- **WhatsApp tools** are read-only, rate-limited, and clearly warn about ban risk and LGPD duties.
  - *Exception:* tools may integrate with **WPP Engine** (João’s WhatsApp product) as the default provider — still under your responsibility, with the risk warnings.
  - *Declared exception — CRM do Dono:* besides reading, it can **send** WhatsApp messages (AI agents, with interval limits and hand-off to a human on pricing and closing). Limits and risks are in its README.

### Projects

| Project | What it does | Status |
|---|---|---|
| [**CRM do Dono**](https://github.com/oficina-ipd/crm-do-dono-template) | Installable CRM with AI agents and WhatsApp via WPP Engine | **Available (beta)** |
| [**Donos Prompts**](https://github.com/oficina-ipd/donos-prompts) | Ready-made prompts and skills (OpenBot and other AIs). First one: **AI Credits Hunter** | **Available (v0.1)** |
| [**IPD Code Security**](https://github.com/oficina-ipd/ipd-code-security) | Two-lens code review: the bug that costs money and the security hole attackers use, with a report in Portuguese for the owner | **Available (v0.1)** |
| **Donos Contatos** | Extracts WhatsApp group contacts to CSV/vCard, with tags and list builder | Coming soon |
| **Donos CRM Zap** | CRM from WhatsApp conversations, with AI briefing | Coming soon |

**CRM do Dono** is live as a **beta**: code and install guide are in the [repository](https://github.com/oficina-ipd/crm-do-dono-template), and it is still being validated with real WhatsApp — read the README warnings before using it. The other two are not released yet; when they ship, status updates here and in each project repo.

### How to install (overview)

Each repository has the full path. In general, it’s one of two doors:

1. **One command** (install script or `npx` / equivalent), or
2. **Docker** — bring the service up with `docker compose up`.

Then: paste your AI key (when the tool uses AI), read the risk warnings (especially WhatsApp), and use it.

### How to contribute and give feedback

You don’t need to be a developer to help.

1. Open an **issue** on the tool’s repository (there’s a feedback template).
2. Say what broke, what was confusing, or what was missing.
3. If you code and want to send a fix: fork → branch → pull request. See each repo’s `CONTRIBUTING.md`.

Stars and forks help others find the tools. If one helped you, leave a star. That’s the least we ask.

### Safety and privacy

- Tool data stays **on your machine** (or the environment you chose).
- Nothing is sent to third-party services **without your opt-in**.
- The AI key is **yours**. Keep it safe; don’t share it in issues or screenshots.
- Unofficial WhatsApp carries a real ban risk. Each README says so clearly. Use at your own risk, with rate limits and read-only mode whenever possible.
- LGPD / privacy law: you are responsible for the personal data you process. The tool tries to make the right path easier — it doesn’t replace your care.

### Community

IA para Donos — a community for small-business owners who want AI in daily work, without becoming technical.

→ [iaparadonos.com](https://www.iaparadonos.com/)

### License

Each repository carries its own license. **Oficina default suggestion: MIT.** Simple to use, adapt, and redistribute.
