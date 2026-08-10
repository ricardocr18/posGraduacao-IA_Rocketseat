# 🌤️ Bot de Clima no Telegram com N8N

Chatbot no Telegram que informa a temperatura atual de qualquer cidade do Brasil, utilizando a API gratuita do OpenWeather orquestrada via N8N.

---

## 📋 Descrição do Projeto

O usuário envia o nome de uma cidade no formato `Cidade,UF,BR` pelo Telegram e o bot responde com a temperatura atual e a condição climática. Em caso de cidade não encontrada ou erro, o bot retorna uma mensagem amigável de orientação.

**Exemplo de uso:**
- Entrada: `São Paulo,SP,BR`
- Saída: `🌤️ A temperatura em São Paulo é de 28°C.`

Exemplo de uso do 🤖 Bot Clima Tempo, depois que foi criado, conforme orientações do projeto.

<img width="591" height="572" alt="Captura de tela 2026-08-10 124805" src="https://github.com/user-attachments/assets/ffbcf769-0451-4651-9554-72e4e99e8c85" />


---

## 🗂️ Estrutura do Repositório

```
modulo-02/
├── workflow-chatbot-telegram.json   # Workflow exportado do N8N
├── docker-compose.yml               # Configuração Docker para rodar o N8N localmente
└── README.md                        # Este arquivo
```

---

## ⚙️ Variáveis de Ambiente Necessárias

| Variável               | Descrição                                 | Onde obter                                |
|------------------------|-------------------------------------------|-------------------------------------------|
| `OPENWEATHER_API_KEY`  | Chave da API do OpenWeather               | https://openweathermap.org/api            |
| `TELEGRAM_BOT_TOKEN`   | Token do bot criado via @BotFather        | https://t.me/BotFather                    |

> ⚠️ **Nunca suba chaves reais no repositório.**

---

## 🐳 Como Executar Localmente com Docker

### Pré-requisitos
- Docker e Docker Compose instalados
- Conta no OpenWeather (gratuita): https://openweathermap.org/api
- Bot criado no Telegram via @BotFather
- Conta no ngrok com domínio estático: https://dashboard.ngrok.com

### Passo 1 — Clone o repositório

Este projeto está dentro do repositório geral da Pós-Graduação. O clone baixa o repositório completo — navegue até a pasta do módulo após clonar:

```bash
git clone https://github.com/ricardocr18/posGraduacao-IA_Rocketseat.git
cd posGraduacao-IA_Rocketseat/modulo-02
```

> 💡 **Alternativa — baixar só a pasta modulo-02** (clone esparso):
> ```bash
> git clone --no-checkout --depth=1 --filter=blob:none https://github.com/ricardocr18/posGraduacao-IA_Rocketseat.git
> cd posGraduacao-IA_Rocketseat
> git sparse-checkout set modulo-02
> git checkout
> cd modulo-02
> ```

### Passo 2 — Configure as variáveis no docker-compose.yml

Edite o arquivo `docker-compose.yml` e substitua os valores indicados:

```yaml
OPENWEATHER_API_KEY: "SUA_CHAVE_AQUI"
NGROK_AUTHTOKEN: "SEU_TOKEN_NGROK_AQUI"
WEBHOOK_URL: "https://SEU_DOMINIO.ngrok-free.app"
```

### Passo 3 — Suba o N8N

```bash
docker compose up -d
```

Acesse o N8N em: **http://localhost:5678**

---

## 📥 Como Importar o Workflow no N8N

1. Abra o N8N no navegador (`http://localhost:5678`)
2. Clique em **"+ New Workflow"**
3. Clique nos três pontinhos `...` no canto superior direito → **"Import from File"**
4. Selecione o arquivo `workflow-chatbot-telegram.json`
5. Clique em **"Import"**

---

## 🔑 Como Inserir as Credenciais no N8N

### Credencial do Telegram

1. No N8N, vá em **Settings → Credentials → Add Credential**
2. Busque por **"Telegram"** e selecione **"Telegram API"**
3. No campo **"Access Token"**, cole o token do @BotFather
4. Salve com o nome `Telegram Bot`
5. No workflow, vincule essa credencial nos nós:
   - **Telegram Trigger**
   - **Enviar Resposta Telegram**
   - **Enviar Erro Telegram**

### Variável de Ambiente do OpenWeather

A API key é lida via `$env.OPENWEATHER_API_KEY` — configurada diretamente no `docker-compose.yml` conforme o Passo 2 acima.

### Registrar o Webhook do Telegram

Após subir o N8N e ativar o workflow, registre o webhook manualmente:

```bash
TOKEN="SEU_TOKEN_DO_BOT"
DOMINIO="SEU_DOMINIO.ngrok-free.app"

curl -X POST "https://api.telegram.org/bot${TOKEN}/setWebhook" \
  -d "url=https://${DOMINIO}/webhook/telegram-weather-bot"
```

---

## 🔄 Fluxo do Workflow

```
[Telegram Trigger]
      ↓
[Formatar Entrada]        → normaliza texto → variável "queue"
      ↓
[Consultar OpenWeather]   → GET /data/2.5/weather?q=cidade,UF,BR
      ↓
[Verificar Resposta] ─── status ≠ 200 ──→ [Mensagem de Erro] → [Enviar Erro Telegram]
      ↓ status = 200
[Extrair Dados do Clima]  → temperatura, nome da cidade, descrição
      ↓
[Montar Mensagem de Sucesso]
      ↓
[Enviar Resposta Telegram]
```

---

## 🧪 Como Testar o Chatbot

### Formato de entrada esperado

```
Cidade,UF,BR
```

### Exemplos de teste

| Entrada               | Saída esperada                                        |
|-----------------------|-------------------------------------------------------|
| `São Paulo,SP,BR`     | `🌤️ A temperatura em São Paulo é de 28°C.`           |
| `Curitiba,PR,BR`      | `❄️ A temperatura em Curitiba é de 18°C.`            |
| `Salvador,BA,BR`      | `☀️ A temperatura em Salvador é de 32°C.`            |
| `Grifnória,XX,BR`     | `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).` |

### Testando o tratamento de erro

Envie uma cidade inexistente:
```
Grifnoria,XX,BR
```

Resposta esperada:
```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

---

## 📌 Observações de Segurança

- O arquivo `workflow-chatbot-telegram.json` **não contém** nenhum token ou chave real
- As credenciais do Telegram são gerenciadas pelo sistema de credenciais do N8N
- A API key do OpenWeather é lida como variável de ambiente (`$env.OPENWEATHER_API_KEY`)
- Nunca commite o `docker-compose.yml` com valores reais — use variáveis ou um `.env` ignorado pelo git

---

## 🛠️ Versões Utilizadas

- **N8N:** 1.114.3
- **Docker Compose:** v2
- **ngrok:** latest
