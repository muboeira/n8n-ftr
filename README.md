# ClimatusBot - Telegram Weather Chatbot

Chatbot no Telegram que retorna a temperatura atual de qualquer cidade usando a API da OpenWeather.

## Como funciona

O usuário envia o nome de uma cidade no Telegram e o bot responde com a temperatura atual em graus Celsius.

**Fluxo do workflow:**

```
Telegram Trigger → Formatar Cidade → OpenWeather Request → Validar Resposta
                                                              ├── ✅ Formatar Resposta → Enviar Temperatura
                                                              └── ❌ Enviar Erro
```

1. **Telegram Trigger** — recebe mensagens de texto do bot
2. **Formatar Cidade** (Code) — normaliza o texto: remove acentos, espaços extras e converte para minúsculas
3. **OpenWeather Request** (HTTP Request) — consulta a API com parâmetros `q`, `units=metric`, `lang=pt_br` e `appid`
4. **Validar Resposta** (IF) — verifica se `cod == 200`
5. **Formatar Resposta** (Code) — extrai e arredonda a temperatura, monta a mensagem
6. **Enviar Temperatura** / **Enviar Erro** (Telegram) — responde ao usuário

## Pré-requisitos

- Instância do n8n rodando (via Docker/Portainer)
- Bot do Telegram criado via [@BotFather](https://t.me/BotFather)
- Chave da API do [OpenWeather](https://openweathermap.org/api)
- [ngrok](https://ngrok.com/) para expor o n8n externamente

## Deploy com Docker (Portainer)

O arquivo `docker-compose.yml` inclui n8n + PostgreSQL + Redis.

1. Vá em **Stacks → Add stack** no Portainer
2. Cole o conteúdo do `docker-compose.yml`
3. Adicione a variável de ambiente `WEBHOOK_URL` com a URL do ngrok (ex.: `https://xxxx.ngrok-free.app/`)
4. Clique em **Deploy the stack**

O `.env` contém apenas a variável `WEBHOOK_URL`.

## Importação do workflow

1. Abra sua instância do n8n
2. Vá em **Workflows → Import from File**
3. Selecione o arquivo `workflow-telegram-chatbot.json`

## Configuração das credenciais

Após importar o workflow, configure as credenciais diretamente na interface do n8n:

### Telegram (`TELEGRAM_BOT_TOKEN`)

1. Vá em **Settings → Credentials → Add Credential**
2. Busque por **Telegram**
3. Cole o token do bot (obtido no @BotFather)
4. Salve a credencial
5. Abra o workflow e selecione essa credencial nos 3 nós do Telegram:
   - **Telegram Trigger**
   - **Enviar Temperatura**
   - **Enviar Erro**

### OpenWeather (`OPENWEATHER_API_KEY`)

1. Abra o workflow e clique no nó **OpenWeather Request**
2. No parâmetro `appid` em **Query Parameters**, substitua o valor placeholder pela sua chave da API
3. Salve o workflow

## Exemplo de uso

**Usuário envia:** `Belo Horizonte, BR`

**Bot responde:** `🌤️ A temperatura em Belo Horizonte é de 25°C.`

**Cidade inválida:** `❌ Cidade não encontrada. Use o formato Cidade,BR (ex.: São Paulo,BR).`