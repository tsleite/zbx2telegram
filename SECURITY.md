# Segurança

## Como relatar uma falha

Achou uma vulnerabilidade no zbx2telegram? Use o **reporte privado** do GitHub: [Report a vulnerability](https://github.com/tsleite/zbx2telegram/security/advisories/new). Se preferir, escreva para **tsleite26@proton.me** com o assunto "Segurança zbx2telegram".

- **Não abra uma issue pública** com os detalhes antes da correção.
- Conte a versão do Zabbix, o passo a passo para reproduzir e o impacto que você enxerga.
- Não inclua URLs de webhook, tokens, senhas ou dados reais de servidores. Use dados de teste.

A resposta inicial vem em até 7 dias. A correção sai no próprio repositório e o relato é creditado, se você quiser.

## Versões cobertas

Só a versão mais recente do branch `main` recebe correções.

## Boas práticas ao usar

- **Nunca grave o token do bot no parâmetro do media type.** Use a macro `{$TELEGRAM_TOKEN}` como *Secret text*.
- Se um token vazar, revogue no [@BotFather](https://t.me/BotFather) com `/revoke` e atualize a macro.
- O parâmetro `http_proxy` vem vazio. Preencha só no seu Zabbix, sem publicar o endereço do proxy.
- Restrinja o bot aos grupos necessários e, nos prints que compartilhar, oculte nomes de host, IPs e nomes de pessoas.
