# Gemini Local MCP via Tailscale

<p align="center">
  <img src="capa.jpg" alt="Arquitetura Gemini Web Local MCP">
</p>

Conecte o Gemini Web diretamente a qualquer pasta local do seu computador para escrever código, buscar arquivos e executar comandos de terminal na sua máquina, com total segurança via OAuth 2.0 e Tailscale.

> **Foco do projeto (`gemini-sync-antigravity`):** Ao rodar a skill do projeto, ela cuida da automação local de forma idempotente: prepara o `.env` (gerando token se necessário), sobe o servidor MCP e abre o túnel Tailscale sem duplicar o que já estiver rodando.

## 🧠 Como funciona a arquitetura

Como o **Gemini Web** roda na nuvem, ele não consegue abrir pastas locais nem rodar comandos nativamente. A conexão funciona em 3 camadas:

1. **O Servidor MCP (`server.py`):** Sobe localmente e trava as operações na pasta do projeto. Expõe ferramentas de leitura, escrita e terminal.
2. **Tailscale Funnel:** Expõe a porta do seu PC em uma URL HTTPS fixa para alcançar o servidor local.
3. **OAuth 2.0 Padrão:** Valida o acesso por token (`MCP_API_TOKEN`) e cliente (`MCP_CLIENT_ID`).

---

## 🧩 Skills e Prompt de Configuração Automática

* ⚙️ **[`gemini-sync-antigravity`](skills/gemini-sync-antigravity/SKILL.md):** Skill principal do **projeto** (o Motor). Ao rodar, verifica/cria o `.env` e o token, sobe o servidor MCP e abre o túnel Tailscale de forma idempotente (mantém se já existe, cria se não existe e encerra se solicitado).
* 🧠 **[`projetos-locais-mcp`](skills/projetos-locais-mcp/SKILL.md):** Skill complementar para o **Gemini Web** (o Cérebro), focada em ler a estrutura da pasta e regras (`AGENTS.md`, `.cursorrules`, `.specs/`) antes de modificar arquivos.
* 🤖 **[`PROMPT_CONFIGURACAO_IA.md`](PROMPT_CONFIGURACAO_IA.md):** Documento separado com o prompt pronto para copiar e colar no chat de **qualquer IA**, fazendo ela configurar tudo sozinha, gerar o `.env`/token, subir túnel + servidor MCP e **perguntar se você quer a skill em escopo local ou global**.

---

## 🚀 Como Usar

### Caminho 1: Via Skill do Projeto / Prompt para IA (Recomendado)
1. Use o prompt em **[`PROMPT_CONFIGURACAO_IA.md`](PROMPT_CONFIGURACAO_IA.md)** em qualquer IA para configurar o `.env`, gerar o token, subir o túnel Tailscale e o servidor MCP, e escolher entre skill **local** ou **global**.
2. Com a skill `gemini-sync-antigravity` ativa no projeto, ao rodar a skill ela já verifica o ambiente, cria/atualiza o `.env` com token se precisar, sobe o servidor MCP e abre o túnel Tailscale de forma idempotente.
3. No Gemini Web, adicione o conector personalizado usando `<URL_TAILSCALE>/mcp`, `MCP_CLIENT_ID` e `MCP_API_TOKEN` (e, se quiser, ative também a skill `projetos-locais-mcp`).

### Caminho 2: Passo a Passo Manual / Separado

#### 1. Clonar o projeto
Clone o repositório em seu computador e entre na pasta `gemini-sync-antigravity`.

#### 2. Abrir o Túnel Tailscale
Em um terminal separado, rode:
`tailscale funnel 8000`
Copie a URL HTTPS gerada.

#### 3. Configurar Variáveis (`.env` e Token)
Copie `.env.example` para `.env` e preencha (ou gere um token forte):
```env
MCP_BASE_URL=coloque_sua_url_aqui
MCP_API_TOKEN=crie_uma_senha_super_secreta
MCP_CLIENT_ID=gemini-mcp-client
```

#### 4. Ligar o Servidor MCP (O Motor)
No Windows, execute:
`.\start.ps1`
Ou manualmente: instale as dependências de `requirements.txt` e rode `python server.py`.

#### 5. Conectar no Gemini Web (O Cérebro)
1. Acesse o Gemini Web.
2. Vá em **Configurações > Extensões > Adicionar Conector personalizado**.
3. Preencha com os dados do seu `.env` (URL terminando em `/mcp`).
