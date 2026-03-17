# oAssistenteFinanceiroBot 🤖💰

<p align="center">
  <img width="1308" src="https://github.com/user-attachments/assets/629ef198-51d5-47eb-9192-f28deb84b076" alt="Banner n8n Workflow">
</p>

### 🚀 Sobre o Projeto
**oAssistenteFinanceiroBot** é um ecossistema inteligente de gestão financeira pessoal e de clientes, operando inteiramente via Telegram. Diferente de planilhas estáticas, ele utiliza IA para entender a linguagem natural e gerenciar transações.

### 🌟 Diferenciais do Produto
* **Inteligência Artificial Nativa:** Equipado com o modelo **Llama-3.3-70b-versatile**, o bot interpreta frases comuns (ex: "gastei 40 reais com sushi hoje") e as converte em dados estruturados automaticamente.

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/843b2db1-f42b-499a-9cf9-7418d55cb3bb" alt="Interação Telegram">
</p>

* **Relatórios Customizados:** O sistema gera relatórios detalhados por categoria sob demanda. Você pode solicitar o período que desejar (ex: "quanto gastei essa semana?") e receber o resumo instantaneamente via chat.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/27640248-73ec-459e-bf04-b1aa7894cc52" alt="Relatório de Gastos">
</p>

* **Modelo de Negócio (SaaS Integrado):** O bot possui um sistema autônomo para gerenciamento da própria assinatura. Ele monitora o ciclo de vida do usuário (Ativo, Pendente, Inativo) e dispara avisos de suspensão de acesso automaticamente caso a renovação do serviço não seja detectada.
* **Infraestrutura n8n:** Utiliza **n8n Data Tables** para alta performance no gerenciamento de credenciais e estados dos usuários.

---

### 📊 Visualização de Dados (Notion Dashboard)
O bot alimenta um dashboard robusto no Notion com múltiplas camadas de visualização:

* **Tabela Geral:** Histórico completo e detalhado de todas as transações.
<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/f6b001b8-d690-457a-b58b-016e8f932b96" alt="Tabela Geral Notion">
</p>

* **Calendário Mensal:** Visualização temporal de gastos e vencimentos.
<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/a8286ee0-f6c3-455a-9ef3-50154cce3cfb" alt="Calendário Notion">
</p>

* **Gastos por Categoria:** Agrupamento inteligente para identificar consumo.
<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/41478e34-b030-4ae9-b2b1-c6114127d810" alt="Gastos por Categoria">
</p>

* **Gráficos Dinâmicos:** Acompanhamento visual de metas e limites.
<p align="center">
  <img width="300" src="https://github.com/user-attachments/assets/ee552f12-ca47-45a9-b310-c1c165e2732e" alt="Gráficos Notion">
</p>

---

### 🛠️ Arquitetura Técnica
* **Orquestração:** n8n (Back-end)
* **Interface:** Telegram Bot API
* **Processamento de Linguagem:** Llama 3.3 (via Groq/Cloud)
* **Banco de Dados Local:** n8n Data Table
* **Registro de Transações:** Notion API

### 📚 Materiais de Apoio
* **[Template do Notion](https://oassistentefinaceirobot.notion.site/2b8d1c1d90b5818e96acc46688532dd3?v=2b8d1c1d90b581eb9568000cd716a440):** Estrutura completa.
* **[Guia de Configuração 1.0](https://drive.google.com/file/d/1F9Si2xVUWCPCoxqYulp4c5MJgU3BFOTn/view?usp=sharing):** Tutorial passo a passo (PDF).
* **[Demonstração no LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7402442212665524225/):** Post detalhado sobre a visão do projeto.

### 🔒 Segurança e Propriedade Intelectual
Este repositório é uma vitrine técnica. O código-fonte (JSON) e as chaves de API estão protegidos em um repositório privado para garantir a segurança dos dados dos usuários e a integridade da propriedade intelectual.

---
<p align="center">Desenvolvido como uma solução robusta de automação e IA.</p>
