# Gemini Local MCP via Tailscale

<p align="center">
  <img src="capa.jpg" alt="Arquitetura Gemini Web Local MCP">
</p>

Conecte o Gemini Web diretamente a qualquer pasta local do seu computador para escrever código, buscar arquivos e executar comandos de terminal na sua máquina, com total segurança via OAuth 2.0 e Tailscale.

## 🧠 Como funciona a arquitetura

Como o **Gemini Web** roda na nuvem, ele não consegue abrir pastas locais nem rodar comandos nativamente. Resolvemos isso em 3 camadas:

1. **O Servidor MCP (`server.py`):** Sobe localmente e trava todas as operações na pasta do projeto. Expõe ferramentas de leitura, escrita e terminal.
2. **Tailscale Funnel:** Expõe a porta do seu PC em uma URL HTTPS fixa.
3. **OAuth 2.0 Padrão:** O servidor implementa a segurança exigida pelo Gemini, barrando acessos não autorizados.

---

## 🧩 As Skills (O Cérebro e o Motor)

Para que a integração seja perfeita, o ecossistema é dividido em duas Skills. Você pode clicar abaixo para ler o código-fonte de cada uma:

* ⚙️ **[gemini-sync-antigravity](skills/gemini-sync-antigravity/SKILL.md):** É a skill/automação **local**. Responsável por ligar o servidor, abrir o túnel e manter tudo rodando de forma idempotente no seu PC.
* 🧠 **[projetos-locais-mcp](skills/projetos-locais-mcp/SKILL.md):** É a skill do **Gemini Web**. Ela ensina a IA a sempre mapear a sua pasta e ler regras (`AGENTS.md`, `.cursorrules`) antes de sair apagando ou codificando arquivos cegamente.

---

## 🚀 Instalação e Uso

### 1. Clonar o projeto
Clone o repositório em seu computador.

### 2. Abrir o Túnel Tailscale
Em um terminal separado, rode: `tailscale funnel 8000` e copie a URL gerada.

### 3. Configurar Variáveis
Copie o arquivo `.env.example` para `.env` e preencha:
```env
MCP_BASE_URL=coloque_sua_url_aqui
MCP_API_TOKEN=crie_uma_senha_super_secreta
MCP_CLIENT_ID=gemini-mcp-client
```

### 4. Ligar o Motor
No Windows, basta rodar o script que instala as dependências e inicializa tudo sozinho: `.\start.ps1`.

### 5. Configurar o Gemini Web
1. Acesse o Gemini.
2. Vá em **Configurações > Extensões > Adicionar Conector personalizado**.
3. Preencha com os dados do seu `.env` (a URL do servidor deve terminar com `/mcp`).

---

## 🤖 Instalar a Inteligência (Prompt de Setup)
Para que o Gemini saiba operar o seu projeto com cuidado, **copie o texto abaixo e envie no chat do seu Gemini**. Ele usará a própria ferramenta interna para salvar a inteligência na sua conta:

> "Gemini, acabei de conectar um servidor MCP local na minha máquina. Quero que você crie e salve uma nova Skill permanente na minha conta chamada `projetos-locais-mcp` usando o seu criador de skills.
> 
> **Descrição da Skill:** Atua sempre que o usuário acionar o servidor MCP local. Garante a leitura do contexto antes de qualquer modificação.
> 
> **Instruções:**
> 1. Antes de responder, sugerir códigos ou editar arquivos, chame `listar_pasta` para entender a estrutura local.
> 2. Procure ativamente por arquivos de regras (como `AGENTS.md`, `README.md` ou `.cursorrules`). Se existirem, use `ler_arquivo` para absorver as regras e obedeça rigorosamente.
> 3. Verifique pastas de contexto como `.specs/` ou `wiki/` antes de alterar arquiteturas.
> 4. Nunca apague arquivos ou execute comandos destrutivos no terminal sem confirmação."
