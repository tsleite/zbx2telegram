<div align="center">

# 📨 zbx2telegram

### Zabbix → Telegram com webhook nativo

**Alertas legíveis em segundos: severidade por cor, contexto completo e um toque para abrir o evento no Zabbix**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Zabbix](https://img.shields.io/badge/Zabbix-7.0%2B-red.svg)](https://www.zabbix.com)
[![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4.svg)](https://core.telegram.org/bots/api)
[![Webhook](https://img.shields.io/badge/Webhook-nativo%20(sem%20script)-E45959.svg)](#-instalação-em-4-passos)

<br>

<img src="assets/alert-flow.gif" alt="Animação: pico de CPU no Zabbix, o alerta chega no Teams e no Telegram, é atualizado e resolvido (dados fictícios)" width="100%">

<br><br>

<a href="https://github.com/tsleite/zbx2telegram/raw/main/mediatype/zbx2telegram_mediatype_v2.yaml"><b>⬇ Baixar o webhook (zbx2telegram_mediatype_v2.yaml)</b></a>

</div>

---

## 🎯 Por que existe

No plantão, o alerta precisa responder rápido: **o quê**, **onde** e **quão grave**. O zbx2telegram entrega isso em linhas curtas, com a cor da severidade e botões que abrem o evento direto no Zabbix.

É um **Media Type do tipo Webhook**, executado pelo próprio Zabbix Server: sem script, sem permissão de arquivo, sem dependência externa.

## ✨ O que a mensagem entrega

| Recurso | Detalhe |
|---|---|
| 🎨 Severidade por cor | Disaster 🔥 · High 🔴 · Average 🟠 · Warning 🟡 · Information 🔵 · Não classificado ⚪ |
| 🔁 Três estados | Problema, Atualização (acknowledge com usuário e mensagem) e Resolvido (com duração e horário de recuperação) |
| 📋 Contexto completo | Projeto, host, IP, grupo, alarme, severidade, início, último valor, chave do item, tags e descrição da trigger |
| 🔘 Botões diretos | Abrir Evento, Últimos Dados e Ver Gráfico, apontando para o seu Zabbix |
| 👥 @menções | Por tag do evento, por severidade ou global, com várias pessoas por alerta |
| 🧵 Tópicos | Envia para um tópico específico de supergrupo via tag `telegram_topic` |
| 🌐 Proxy | Proxy HTTP de saída opcional |
| 🛡️ Resiliência | Macros não resolvidas são ignoradas, texto escapado em MarkdownV2 e log no Zabbix (nível 4 para debug, 3 para erro) |

<p align="center">
  <img src="assets/telegram-preview.svg" alt="Mensagens do zbx2telegram: desastre, problema, atualização e resolução (dados fictícios)" width="100%">
  <br><sub>Prévia gerada a partir da saída real do webhook, com dados fictícios.</sub>
</p>

## 🚀 Instalação em 4 passos

1. **Crie o bot** no [@BotFather](https://t.me/BotFather) e guarde o token.
2. **Importe o webhook**: *Alerts → Media types → Import* e selecione `zbx2telegram_mediatype_v2.yaml`.
3. **Defina as macros globais** (*Administration → Macros*):
   - `{$TELEGRAM_TOKEN}` com o token do bot (marque como *Secret text*)
   - `{$ZABBIX.URL}` com a URL do frontend, para os botões funcionarem
4. **Conecte o destino**: no usuário do Zabbix, adicione a mídia *Telegram – Custom Workflow v2* com o **Chat ID** no campo *Send to* (em grupos o ID costuma ser negativo, como `-1001234567890`) e envie para esse media type numa Trigger Action, nas operações de problema, recuperação e atualização.

> 🔐 **Nunca grave o token do bot direto no parâmetro do media type.** Use a macro `{$TELEGRAM_TOKEN}` como *Secret text*. Se um token já foi exposto, revogue e gere outro no @BotFather (`/revoke`).

## ⚙️ Macros e tags (opcionais)

| Macro ou tag | Para que serve |
|---|---|
| `{$TELEGRAM_MENTION}` | Menção padrão (fallback) |
| `{$TELEGRAM_MENTION_DISASTER}`, `_HIGH`, `_AVERAGE`, `_WARNING`, `_INFO` | Menção por severidade |
| Tag `telegram_mention` na trigger | Menção específica do alerta (maior prioridade) |
| Tag `telegram_topic` na trigger | ID do tópico do supergrupo |
| Tag `projeto` na trigger | Exibe a linha **Projeto** no topo da mensagem |
| Parâmetro `http_proxy` | Proxy de saída (vazio = sem proxy) |

**Formatos de menção** (separe vários por vírgula):

- `Ana Souza <111111111>`: menção clicável pelo ID numérico do usuário
- `111111111`: só o ID (aparece como *Responsável*)
- `@ana_souza`: menção textual pelo username

A menção pelo ID só fica clicável se a pessoa já tiver falado com o bot ou estiver no mesmo grupo. A prioridade é tag do evento → macro da severidade → macro global.

## 🧪 Teste rápido

Em *Alerts → Media types*, abra *Telegram – Custom Workflow v2* e use **Test**. Preencha `telegram_token` e `telegram_chat_id` com valores reais e, para simular um problema, `event_value = 1`, `event_update_status = 0`, `event_nseverity = 4` e `event_severity = High`. O resultado esperado é `OK`; em caso de erro, a resposta da API do Telegram aparece na tela e no log do Zabbix.

## 💬 Também para Microsoft Teams

O [zbx2teams](https://github.com/tsleite/zbx2teams) usa a mesma lógica (severidade, menções e botões) em Adaptive Cards. Notificações reais no Teams:

<p align="center"><img src="https://raw.githubusercontent.com/tsleite/zbx2teams/main/assets/cards_real_teams.gif" alt="Notificações reais do zbx2teams no Microsoft Teams" width="100%"></p>

## 🤝 Contribua

Encontrou um caso não coberto ou tem uma ideia de evolutiva? Abra uma *issue* ou um *pull request*. A ideia é evoluir junto com a comunidade e tirar trabalho repetitivo de quem opera.

## 📄 Licença

MIT © [Tiago Silva Leite](https://github.com/tsleite)
