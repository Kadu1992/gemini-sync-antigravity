# Gemini Local MCP via Tailscale

<p align="center">
  <img src="capa.jpg" alt="Arquitetura Gemini Web Local MCP">
</p>

Conecte o Gemini Web diretamente a qualquer pasta local do seu computador para escrever código, buscar arquivos e executar comandos de terminal na sua máquina, com total segurança via OAuth 2.0 e Tailscale.

## 🧠 Como funciona a arquitetura

Como o **Gemini Web** roda na nuvem, ele não consegue abrir pastas locais nem rodar comandos no seu computador nativamente. A conexão acontece em 3 camadas:

1. **Servidor MCP (`server.py`):** Sobe localmente e trava todas as operações na pasta do projeto. Expõe ferramentas de leitura, escrita e terminal para a IA.
2. **Tailscale Funnel:** Expõe a porta do seu PC em uma URL HTTPS fixa, permitindo que a nuvem alcance o seu MCP sem precisar de IP fixo.
3. **OAuth 2.0 Padrão:** O próprio servidor implementa a segurança exigida pelo Gemini, barrando qualquer acesso não autorizado através de um Token definido por você.

---

## 🛠️ Requisitos
1. Python 3.10+
2. Conta gratuita no Tailscale

## 🚀 Como Instalar e Rodar

### 1. Instalação
Clone este repositório no seu PC.

### 2. O Túnel Tailscale
Abra um terminal e ligue o Funnel para expor a porta local:
`tailscale funnel 8000`
Copie a URL HTTPS gerada.

### 3. Configuração
Copie o arquivo `.env.example` para `.env` e preencha com a URL gerada e crie uma senha forte:
```env
MCP_BASE_URL=coloque_sua_url_aqui
MCP_API_TOKEN=sua_senha_super_secreta
MCP_CLIENT_ID=gemini-mcp-client
```

### 4. Ligar o Servidor (O Motor)
No Windows, você pode rodar o script rápido que instala as dependências e liga o servidor de uma vez:
`.\start.ps1`
Ou, manualmente: `pip install -r requirements.txt` e depois `python server.py`.

### 5. Configurar no Gemini Web (O Cérebro)
1. Acesse o Gemini.
2. Vá em Configurações > Extensões > Adicionar Conector personalizado.
3. Preencha com os dados do seu `.env` (Lembre-se que a URL do servidor deve terminar com `/mcp`).

**Criando a Inteligência da IA:**
Para que o Gemini saiba operar seu projeto com cuidado, copie todo o texto do arquivo `setup_prompt.md` e envie no chat. Ele criará a skill permanente `projetos-locais-mcp` na sua conta.
