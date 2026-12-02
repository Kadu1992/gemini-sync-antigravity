# Gemini Local MCP via Tailscale

<p align="center">
  <img src="capa.jpg" alt="Arquitetura Gemini Web Local MCP">
</p>

Conecte o Gemini Web (`gemini.google.com`) diretamente a qualquer pasta local do seu computador para escrever código, buscar arquivos e executar comandos de terminal na sua máquina, com total segurança via OAuth 2.0 e Tailscale.

## �‍♂️ Requisitos
1. Python 3.10+
2. Conta gratuita no [Tailscale](https://tailscale.com/) para gerar o túnel seguro.

## 🚀 Como Instalar e Rodar

### Passo 1: Instalação
Clone o repositório e acesse a pasta:
```bash
git clone https://github.com/Kadu1992/gemini-sync-antigravity.git
cd gemini-sync-antigravity
```J

### Passo 2: O Túnel Tailscale
Abra um terminal separado e ligue o Funnel do Tailscale para expor a porta local de forma segura:
```bash
tailscale funnel 8000
```
Isso vai gerar uma URL parecida com `https://seu-pc.tailXXXXX.ts.net`. Copie essa URL.

### Passo 3: Configuração
Crie o `.env` copiando o `.env.example` e preencha com seus dados.

### Passo 4: Ligar o Servidor (O Motor)
Você pode usar o script de atalho para instalar dependências e rodar de uma vez:
```powershell
.\start.ps1
```

### Passo 5: Conectando no Gemini Web e Instalando a Skill (O Cérebro)
1. Abra [gemini.google.com](https://gemini.google.comi).
2. Vá no gerenciador de Extensões / Conectores personalizados.
3. Insira os dados do seu arquivo `.env`:
   - **URL do Servidor:** `<Sua URL Tailscale>/mcp`
   - **ID do Cliente:** `gemini-mcp-client`
   - **Chave Secreta:** `<Seu MAP_API_TOKEN>`

**Finalizando:** Copie o texto do arquivo `setup_prompt.md` e cole no chat do Gemini. Ele criará a skill permanente.
