# Donos [Nome da Ferramenta]

[Português](#português) · [English](#english)

<!-- Substitua [Nome da Ferramenta] pelo nome curto (ex.: Contatos, CRM Zap). -->

---

## Português

<p align="center">
  <!-- Demo: troque pelo GIF ou print real quando existir -->
  <img src="docs/demo.gif" alt="Demo — Donos [Nome]" width="640" />
</p>

### O que faz

Em uma frase: **[descreva o resultado concreto pra quem usa — sem jargão]**.

Pra quem: dono de pequeno negócio que não é programador.

Não faz: **[liste 1–3 limites claros]**.

### Instalação (3 passos)

Escolha **um** caminho. Prefira o mais curto que funcionar na máquina do membro.

#### Opção A — um comando

```bash
# cole o comando real aqui (script, npx, curl | bash, etc.)
```

#### Opção B — Docker

```bash
docker compose up
```

#### Depois de instalar

1. Abra o endereço indicado no terminal (ex.: `http://localhost:…`).
2. Siga a configuração abaixo.
3. Se travar, abra um [issue de feedback](../../issues/new?template=feedback.md).

### Configurar a chave de IA

Esta ferramenta usa a **sua** chave. A gente não guarda nem cobra o uso.

1. Crie uma chave no provedor que você usa (ex.: OpenAI, Anthropic — o README do repo lista os suportados).
2. Cole no arquivo de ambiente (`.env` ou tela de configuração):

```bash
AI_API_KEY=sua_chave_aqui
```

3. Reinicie a ferramenta se ela já estiver rodando.

**Não compartilhe a chave** em issue, print, vídeo ou grupo.

### Riscos e limites

- **WhatsApp (se aplicável):** modo leitura (read-only), com limite de taxa. Uso de API não oficial pode levar a **banimento** da conta. Use por sua conta e risco.
- Provedor padrão de WhatsApp (quando houver): **WPP Engine**. Você pode trocar se o README indicar como.
- A ferramenta **não** resolve sozinha conformidade legal; veja LGPD abaixo.
- Limites conhecidos: **[liste o que ainda não faz / o que pode falhar]**.

### Privacidade e LGPD

- Roda **na sua máquina** (ou no ambiente que você escolheu).
- Dados ficam **locais**. Nada é enviado a terceiros **sem o seu opt-in**.
- Você é o responsável pelos dados pessoais que processar (contatos, conversas, etc.).
- Antes de extrair ou guardar dados de outras pessoas: tenha base legal e cuidado com o que compartilha.

### FAQ

**Preciso saber programar?**  
Não. Se o README pedir algo além de colar um comando e uma chave, abra um issue — a gente reescreve.

**Os dados vão pra nuvem de vocês?**  
Não. Ficam onde você instalou, salvo se você optar por um serviço externo (ex.: provedor de IA, WPP Engine).

**Posso usar no meu time?**  
Sim, dentro da licença do repositório. Cada pessoa/ambiente com a própria chave e o próprio cuidado com dados.

**Deu erro. E agora?**  
Abra um issue com o template de feedback. Cole a mensagem de erro (sem chave, sem dado pessoal).

### Changelog

Veja [CHANGELOG.md](./CHANGELOG.md). Versões saem com **tag** no Git.

### Licença

[MIT](./LICENSE) (padrão sugerido pela Oficina IPD). Ajuste se este repo usar outra.

### Contribuindo

Leia [CONTRIBUTING.md](./CONTRIBUTING.md). Feedback por issue é tão bem-vindo quanto código.

---

## English

<p align="center">
  <!-- Demo: replace with a real GIF or screenshot when available -->
  <img src="docs/demo.gif" alt="Demo — Donos [Name]" width="640" />
</p>

### What it does

In one sentence: **[concrete outcome for the user — no jargon]**.

For: small-business owners who are not programmers.

Does not: **[list 1–3 clear limits]**.

### Install (3 steps)

Pick **one** path. Prefer the shortest that works on the member’s machine.

#### Option A — one command

```bash
# paste the real command here (script, npx, curl | bash, etc.)
```

#### Option B — Docker

```bash
docker compose up
```

#### After install

1. Open the URL shown in the terminal (e.g. `http://localhost:…`).
2. Follow the configuration below.
3. If you get stuck, open a [feedback issue](../../issues/new?template=feedback.md).

### Configure your AI key

This tool uses **your** key. We don’t store or bill usage.

1. Create a key with your provider (e.g. OpenAI, Anthropic — the repo README lists supported ones).
2. Paste it into the env file (`.env` or config screen):

```bash
AI_API_KEY=your_key_here
```

3. Restart the tool if it’s already running.

**Do not share the key** in issues, screenshots, videos, or groups.

### Risks and limits

- **WhatsApp (if applicable):** read-only, rate-limited. Unofficial API use can lead to account **bans**. Use at your own risk.
- Default WhatsApp provider (when present): **WPP Engine**. You may switch if the README explains how.
- The tool does **not** by itself satisfy legal compliance; see privacy / LGPD below.
- Known limits: **[list what it still doesn’t do / what may fail]**.

### Privacy and LGPD

- Runs **on your machine** (or the environment you chose).
- Data stays **local**. Nothing is sent to third parties **without your opt-in**.
- You are responsible for personal data you process (contacts, chats, etc.).
- Before extracting or storing other people’s data: have a legal basis and be careful what you share.

### FAQ

**Do I need to know how to code?**  
No. If the README asks for more than pasting a command and a key, open an issue — we’ll rewrite it.

**Does my data go to your cloud?**  
No. It stays where you installed, unless you opt into an external service (e.g. AI provider, WPP Engine).

**Can my team use it?**  
Yes, under the repository license. Each person/environment with their own key and their own care for data.

**Something broke. Now what?**  
Open an issue with the feedback template. Paste the error message (no key, no personal data).

### Changelog

See [CHANGELOG.md](./CHANGELOG.md). Releases are **tagged** in Git.

### License

[MIT](./LICENSE) (Oficina IPD default suggestion). Change if this repo uses another.

### Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md). Feedback via issues is as welcome as code.
