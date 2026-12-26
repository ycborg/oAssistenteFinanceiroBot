# oAssistenteFinanceiroBot 🤖💰

> **Projeto encerrado.** O bot está desativado, não está à venda e não recebe atualizações. Este repositório fica como registro histórico.
> A ideia continuou e virou o **Fin**, um app de finanças pessoais com assistente de IA que eu uso hoje.

<p align="center">
  <img width="1308" src="https://github.com/user-attachments/assets/629ef198-51d5-47eb-9192-f28deb84b076" alt="Banner do fluxo no n8n">
</p>

## O que era

Um bot de Telegram para anotar gastos conversando. Você mandava *"gastei 40 reais com sushi hoje"*, a IA entendia e o bot registrava o lançamento numa base do Notion, que servia de painel.

Foi um teste: queria ver até onde dava para ir com n8n e um modelo de linguagem. Cheguei a pensar em transformá-lo num produto por assinatura, mas ficou só no experimento.

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/843b2db1-f42b-499a-9cf9-7418d55cb3bb" alt="Conversa com o bot no Telegram">
</p>

## O que ele fazia

- **Lançamentos em linguagem natural**, interpretados pelo **Llama 3.3 70B Versatile** (via Groq).
- **Relatórios por período e categoria** pedidos no chat, como *"quanto gastei essa semana?"*.
- **Painel no Notion** com tabela geral, calendário mensal, gastos por categoria e gráficos.
- **Controle de assinatura** dos usuários (ativo, pendente, inativo), pensado para a versão comercial que não chegou a existir.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/27640248-73ec-459e-bf04-b1aa7894cc52" alt="Relatório de gastos no Telegram">
</p>

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/41478e34-b030-4ae9-b2b1-c6114127d810" alt="Gastos por categoria no Notion">
</p>

## Como era feito

- **Orquestração:** n8n
- **Interface:** Telegram Bot API
- **IA:** Llama 3.3 70B Versatile, via Groq (o modelo foi descontinuado pelo Groq em 2026)
- **Estado dos usuários:** n8n Data Tables
- **Lançamentos e painel:** Notion API

O código dos fluxos nunca foi publicado e não será.

## O que veio depois

O bot me ensinou o que funcionava (anotar conversando) e o que não funcionava (depender do Notion como banco e do Telegram como única tela). Daí nasceu o **Fin**, um app próprio, instalável no celular e com banco Postgres.

A ideia de anotar conversando continua lá, mas ele foi bem além do bot:

- **Assistente dentro do app**, por texto ou áudio: registra gastos, responde perguntas sobre os dados e só grava depois que você confirma.
- **Bancos conectados via Open Finance**: os lançamentos chegam numa fila de revisão e só entram depois de aprovados.
- **Servidor MCP**: uma IA como o Claude consulta as minhas contas e responde perguntas sobre elas, com acesso só de leitura e uma chave que posso revogar quando quiser.
- **Dinheiro guardado**: caixinhas e reservas de cada banco, com o rendimento do mês.
- **Contas do mês**: o que já foi pago, o que vence, o que atrasou e a previsão do saldo no fim do mês.
- **Compras parceladas**, com cada parcela no seu mês.
- **Gastos por categoria**, comparados com a média dos últimos 12 meses.
- **Notificações no celular**, como conta que vence amanhã e o resumo do mês.
- **Calendário, busca, filtros e exportação** em CSV e PDF.
- **Mais de um usuário**, cada um com o próprio login e vendo só os próprios dados.

Esse sim está em uso, mas o código é fechado.

Para a história completa do começo, veja o [post no LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7402442212665524225/) da época.
