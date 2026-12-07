# SmartPark IoT

Estacionamento inteligente com mapa, escolha de vaga, reserva antecipada, pagamento online (Mercado Pago, modo teste), cancela controlada por ESP32 (simulado no Wokwi) e notificações no Telegram.

**Teste sem instalar nada:**

- Site: https://smartpark-iot-five.vercel.app
- Cancela no Wokwi (modo simulado): https://wokwi.com/projects/482773658508468225

![Fluxo de reserva: mapa, estacionamento e escolha de vaga](docs/img/fluxo.gif)

## Funcionalidades

- Mapa com os estacionamentos, preço por hora e vagas livres no período escolhido
- Escolha da vaga no mapa do estacionamento
- Login com e-mail e senha ou com Google (Firebase Auth)
- Reserva com preço calculado no servidor e pagamento pelo Mercado Pago (Checkout Pro, modo teste)
- Ticket da reserva com o código usado na cancela
- "Minhas reservas" e cancelamento de reservas ainda não pagas
- Painel do operador: indicadores, ocupação por unidade, reservas, alertas e dispositivos
- Cancela com ESP32: sensores ultrassônicos, LCD, servo, LEDs e botão de manutenção
- Notificações no Telegram: pagamento, entrada, saída com comprovante e alertas operacionais

<p align="center">
  <img src="docs/img/painel-admin.jpg" alt="Painel do operador" width="100%">
</p>
<p align="center">
  <img src="docs/img/ticket.jpg" alt="Ticket da reserva" width="49%">
  <img src="docs/img/minhas-reservas.jpg" alt="Minhas reservas" width="49%">
</p>

## Arquitetura

```
Navegador ──> Frontend Angular (Vercel)
                    │
                    v
              Backend Spring Boot (Render) ──> Firebase Firestore
               ^            ^          │
               │            │          ├──> Telegram Bot API
               │            │          └──> API do Mercado Pago
               │            │
   ESP32 no Wokwi      Webhook do Mercado Pago
```

- O preço é sempre calculado no backend. A vaga escolhida no navegador é validada de novo no servidor, dentro de uma transação.
- As rotas do usuário exigem o token do Firebase Auth. O painel só abre para os e-mails em `ADMIN_EMAILS`.
- O ESP32 se autentica com `X-Device-Id` e `X-Device-Secret`. O backend guarda apenas o hash SHA-256 do segredo.
- O webhook do Mercado Pago tem a assinatura `x-signature` validada, e o pagamento é consultado na API antes de confirmar a reserva.

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Backend | Java 21, Spring Boot 4.1.2, Maven, Lombok, firebase-admin 9.11.0 |
| Front-end | Angular 22, Leaflet 1.9.4, Firebase Auth |
| Banco | Firebase Firestore |
| Pagamento | Mercado Pago Checkout Pro (teste), chamado via API REST |
| Notificações | Telegram Bot API |
| IoT | ESP32-S2 no Wokwi (Arduino C++) |
| Hospedagem | Vercel (front), Render (backend, Docker) |
| Execução local | Docker Compose |

## Estrutura de pastas

```
backend/     API Spring Boot (Dockerfile incluso)
frontend/    Angular: mapa, escolha de vaga, login, ticket, minhas reservas e painel
firmware/    sketch.ino, diagram.json e libraries.txt do Wokwi
docs/        Modelo do Firestore, relatório de testes, diagrama do circuito e imagens
docker-compose.yml
.env.example
```

## Deploy

Hospedado nos planos gratuitos da Vercel e do Render, com um cronjob no cron-job.org para manter o backend ligado.

### Backend no Render

Web Service com **Language: Docker**, **Root Directory: `backend`** e plano **Free**.

Variáveis de ambiente:

| Variável | Valor |
|---|---|
| `PORT` | `8080` |
| `GOOGLE_APPLICATION_CREDENTIALS` | `/etc/secrets/firebase-key.json` |
| `FIREBASE_PROJECT_ID` | Id do projeto Firebase |
| `APP_BASE_URL` | URL pública do backend, sem barra no final |
| `DEVICE_SHARED_SECRET` | Segredo dos portões |
| `MERCADOPAGO_ACCESS_TOKEN` | Access token **de teste** |
| `MERCADOPAGO_WEBHOOK_SECRET` | Assinatura secreta do webhook |
| `TELEGRAM_BOT_TOKEN` | Token do bot |
| `TELEGRAM_DEFAULT_CHAT_ID` | Chat que recebe as mensagens |
| `ADMIN_EMAILS` | E-mails dos operadores, separados por vírgula |
| `SMARTPARK_SEED_ENABLED` | `true` cria os dados de demonstração |
| `JAVA_TOOL_OPTIONS` | `-Xmx300m -XX:+UseSerialGC` (cabe nos 512 MB do plano grátis) |

A chave do Firebase vai em **Secret Files** com o nome `firebase-key.json`.

O plano grátis desliga o serviço após 15 minutos sem acesso. Um cronjob no [cron-job.org](https://cron-job.org) chama `/actuator/health` a cada 10 minutos para mantê-lo ligado, o que também mantém os jobs agendados rodando.

### Frontend na Vercel

Projeto com **Root Directory: `frontend`**, preset **Angular** e **Output Directory: `dist/frontend/browser`**. O `frontend/vercel.json` redireciona todas as rotas para o `index.html`.

O endereço do backend fica em `frontend/src/app/config.ts`, e a origem do front precisa estar liberada no CORS em `WebConfig.java`.

### Integrações

- **Firebase:** em *Authentication → Settings → Authorized domains*, adicione o domínio da Vercel.
- **Mercado Pago:** em *Webhooks*, use `https://SEU-BACKEND/webhooks/mercadopago` com o evento *Pagamentos*.

## Rodando localmente (Docker)

1. Instale e abra o **Docker Desktop**.
2. Copie o arquivo de exemplo e preencha com as suas credenciais:
   ```powershell
   Copy-Item .env.example .env
   notepad .env
   ```
   Em `FIREBASE_KEY_PATH` use barras normais, por exemplo `C:/chaves/firebase.json`. A chave fica **fora** da pasta do projeto.
3. Suba tudo:
   ```bash
   docker compose up --build -d
   ```
4. Acesse `http://localhost:4200`. Para o front usar o backend local, `API_BASE_URL` em `frontend/src/app/config.ts` deve apontar para `http://localhost:8080`.

O compose também sobe um túnel ngrok (para o webhook do Mercado Pago) e um túnel Cloudflare (para o ESP32), porque nesse modo o backend roda só no seu computador.

## Credenciais

Cada pessoa usa as próprias contas. Nada disso vem no repositório.

1. **Firebase:** crie um projeto, ative o **Firestore** e o **Authentication** (e-mail/senha e Google). Em *Configurações do projeto → Contas de serviço*, gere uma chave privada (`.json`).
2. **Mercado Pago:** em *Suas integrações*, crie uma aplicação e copie o *Access Token de teste*. Configure o webhook e copie a assinatura secreta. Crie contas de teste (vendedor e comprador).
3. **Telegram:** crie um bot com o @BotFather e copie o token. Mande uma mensagem para o bot e abra `https://api.telegram.org/botSEU_TOKEN/getUpdates` para descobrir o `chat.id`.
4. **Segredo do dispositivo:** gere um valor aleatório longo para `DEVICE_SHARED_SECRET` e use o mesmo valor no `DEVICE_SECRET` do firmware.

## Endpoints

| Método e rota | Uso | Proteção |
|---|---|---|
| `GET /api/parking-lots` | Lista locais, vagas totais e livres agora | Pública, só campos públicos |
| `GET /api/parking-lots/{id}/availability?from=&to=` | Vagas livres no período | Datas validadas no servidor (máx. 24 h) |
| `GET /api/parking-lots/{id}/spaces?from=&to=` | Vagas do local com estado no período | Datas validadas no servidor |
| `GET /api/me` | Dados do usuário logado | Token do Firebase |
| `POST /api/reservations` | Cria reserva `PENDING_PAYMENT` | Token; datas, horário e conflito validados em transação; preço calculado no servidor |
| `GET /api/reservations/mine` | Reservas do usuário | Token |
| `GET /api/reservations/{id}` | Consulta reserva | Token, só o dono |
| `POST /api/reservations/{id}/cancel` | Cancela reserva ainda não paga | Token, só o dono |
| `POST /api/reservations/{id}/checkout` | Cria checkout no Mercado Pago | Token; valor vem do banco |
| `POST /webhooks/mercadopago` | Notificação de pagamento | Assinatura validada, consulta à API, idempotente |
| `GET /payments/return` | Página de retorno do pagamento | Pública |
| `GET /api/admin/overview` | Indicadores do painel | Token + e-mail em `ADMIN_EMAILS` |
| `GET /api/admin/reservations` | Reservas para o operador | Token + e-mail em `ADMIN_EMAILS` |
| `POST /api/iot/access-request` | Entrada/saída pela cancela | Autenticação do dispositivo, idempotente por `event_id` |
| `POST /api/iot/telemetry` | Sinal de vida do dispositivo | Autenticação do dispositivo |

## Regras de negócio

- Tarifa por hora com preço fixo antecipado, mínimo de 1 hora, arredondando para cima. Valores em centavos.
- Reserva só dentro do horário de funcionamento (06:00 às 22:00, fuso `America/Bahia`), no mesmo dia, com no máximo 24 h.
- Pagamento em até 15 minutos. Depois disso a reserva expira (job a cada minuto).
- Só reservas ainda não pagas podem ser canceladas. Reservas pagas e não utilizadas expiram ao fim do período, sem reembolso.
- Entrada liberada de 15 minutos antes da chegada até a saída prevista, só para reserva `CONFIRMED` no estacionamento do portão.
- A saída é sempre liberada para quem está dentro. Ela gera o ticket (`tickets/{reservationId}`) e o comprovante no Telegram. Tolerância de 10 minutos; o excedente é registrado e gera alerta, sem segunda cobrança.
- Eventos repetidos (mesmo `event_id`) devolvem o mesmo resultado sem novo efeito.
- Mensagens do Telegram que falham ficam `PENDING_RETRY` e são reenviadas a cada minuto (até 5 tentativas).
- Portão sem sinal por mais de 2 minutos gera alerta no Telegram.

Status da reserva: `PENDING_PAYMENT`, `CONFIRMED`, `CHECKED_IN`, `COMPLETED`, `EXPIRED`, `CANCELLED`.

## Firmware (Wokwi)

Projeto: https://wokwi.com/projects/482773658508468225

O link abre em **modo simulado** (`FORCAR_SIMULADO = true`), sem depender do backend: digite `a`, `n` ou `f` no Monitor Serial e use os botões ou os sensores.

Para ligar ao backend, faça uma cópia do projeto (*Save a copy*) e ajuste:

```cpp
const char* BASE_URL = "https://SEU-BACKEND";
const char* DEVICE_ID = "portao-shopping";
const char* DEVICE_SECRET = "SEU_DEVICE_SHARED_SECRET";
const bool FORCAR_SIMULADO = false;
```

O Wi-Fi do Wokwi passa por um gateway na nuvem, que às vezes demora ou falha para conectar. O firmware espera até 40 segundos e, se não conseguir, mostra "Sem Wi-Fi..." no LCD e continua tentando a cada 30 segundos, sem abrir a cancela enquanto estiver offline.

![Diagrama de ligação](docs/diagrama-wokwi.png)

| Componente | Pino |
|---|---|
| HC-SR04 entrada (TRIG/ECHO) | 4 / 5 |
| HC-SR04 saída (TRIG/ECHO) | 6 / 7 |
| LCD I2C 16x2 (SDA/SCL), endereço 0x27 | 8 / 9 |
| Servo da cancela | 10 |
| LED verde / LED vermelho | 11 / 12 |
| Botões entrada / saída / manutenção (ao GND) | 33 / 34 / 35 |

- Sensores: um carro a menos de 30 cm por 0,6 s dispara o pedido de entrada ou saída.
- Botões de entrada e saída: fazem o mesmo manualmente.
- Botão de manutenção: trava a cancela (LED vermelho piscando) até ser apertado de novo.
- Estados: `PRONTO`, `CONSULTANDO`, `ABERTA`, `NEGADO`, `FALHA_REDE` (cancela fechada) e `MANUTENCAO`.

Portões cadastrados pelo seed (cada um só abre para reservas do seu local; reserva de outro local aparece como "OUTRO LOCAL"):

| `DEVICE_ID` | Estacionamento |
|---|---|
| `portao-shopping` | Unidade Shopping |
| `portao-centro` | Unidade Centro |

Comandos no Monitor Serial:

- `r:CODIGO_DA_RESERVA` define a reserva lida no portão (representa um leitor de QR Code).
- `a`, `n` e `f` simulam autorizado, negado e falha de rede (só no modo simulado).

## Pagamento de teste

Pague numa **janela anônima** usando a **conta de teste comprador** do Mercado Pago. Cartão de teste Visa `4235 6477 2802 5682`, CVV `123`, validade `11/30`, CPF `12345678909`. Titular `APRO` aprova e `OTHE` recusa.

## Segurança

- `.env`, `.idea` e chaves do Firebase estão no `.gitignore` e nunca são versionados.
- Segredos só em variáveis de ambiente (Render) ou no `.env` local. Se algum vazar, ele deve ser revogado e gerado de novo.
- O projeto público do Wokwi não contém o segredo do dispositivo.
- Logs e mensagens do Telegram não incluem tokens nem dados de cartão.

## Limitações conhecidas

- Reservas pagas não têm cancelamento com reembolso.
- O Telegram envia tudo para um chat fixo (`TELEGRAM_DEFAULT_CHAT_ID`).
- Os dois portões usam o mesmo `DEVICE_SHARED_SECRET`; o ideal seria um segredo por dispositivo.
- No plano grátis do Render, o backend fica alguns minutos fora do ar a cada novo deploy.
- O gateway público de Wi-Fi do Wokwi é instável: às vezes a conexão demora ou falha, e é preciso reiniciar a simulação.

## Documentação

- `docs/modelo-firestore.md`: coleções, campos e exemplos.
- `docs/relatorio-testes.md`: testes T01 a T15, com entradas, resultados e correções.