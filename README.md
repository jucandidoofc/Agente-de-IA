# Agente de IA no n8n — Caso 1: Integração via Link na Web

[Meu-Primeiro-Agente-de-IA.json](./Meu-Primeiro-Agente-de-IA.json)

Este projeto apresenta um **Agente de IA** desenvolvido no **n8n** com interface visual *No-Code*, disponibilizado por meio de um **link compartilhado na web** para interação com usuários e com registro automático das perguntas feitas em uma planilha do **Google Sheets**.

## Visão Geral da Solução

* **Acesso via Web:** link compartilhável que permite aos usuários iniciarem conversas diretamente com o Agente de IA: [é apenas uma demonstração](https://agenteiaofc1.app.n8n.cloud/webhook/2c6e76d8-a09b-4291-aa79-4f5be2dd0f7c/chat).
* **Registro de Conversas:** as perguntas enviadas ao agente são armazenadas em uma planilha no Google Sheets para acompanhamento e histórico: [histórico de mensagens no Google Sheets](https://docs.google.com/spreadsheets/d/1QdoVCokiSEOgugi8kie9YZbVrHm_sp-QliQb0QCGXgM/edit?gid=0#gid=0).
* **Arquitetura Visual (No-Code):** fluxo construído por meio de *nodes* (nódulos) conectados em sequência, unindo *inputs* (dados de entrada), ações e *outputs* (dados de saída) a partir de dados vindos de *nodes* precedentes.

## Principais Conceitos Aplicados

* **Gatilho Inicial (`Chat Trigger`):** toda automação começa com um gatilho (*trigger*) que dispara o fluxo — neste caso, o chat que recebe a mensagem inicial do usuário (como um `"Oi"`) e cria uma interface de conversa na web: baseado no chatinput.
* **Transformação e Padronização de Dados:** utilização de *node* de edição de campos para limpar dados desnecessários (descartando campos como `action`, quando não relevantes para o fluxo seguinte) e manter apenas os campos essenciais com nomes padronizados e sem caracteres especiais:
  * `sessionid` → `id_conversa`
  * `chatinput` → `mensagem`
* **Registro no Google Sheets:** adição de uma nova linha na planilha a cada interação, exigindo propriedade ou permissão adequada na planilha configurada.
* **Componentes de um Agente de IA:**
  * **LLM (Grande Modelo de Linguagem):** base de inteligência do agente (como GPT, Llama, Claude, Gemini ou modelos via **Groq**).
  * **Prompt Padrão:** instruções gerais que definem comportamento, persona e regras de resposta do agente.
  * **Memória:** capacidade de reter contexto (curto/longo prazo) para que a conversa faça sentido ao longo das interações.
  * **RAG e Ferramentas (*Tools*):** bases de conhecimento (`.txt`, `.pdf`, URLs) e ações externas (APIs, e-mail, WhatsApp, bancos de dados) quando aplicável.

## Fluxo / Passo a Passo de Construção

1. **Configurar o Gatilho:** adicionar o gatilho de chat para receber a entrada do usuário via link na web.
2. **Tratar os Campos de Entrada:** filtrar e renomear os dados recebidos (`id_conversa` e `mensagem`) para manter o fluxo limpo e parametrizado.
3. **Configurar o Modelo e o Agente de IA:**
   - Configurar o modelo na **Groq**.
   - Definir o **Prompt Padrão**: Você é um Super Agente que oferece Suporte, seja educado, engraçado, didático e use emoji em suas respostas para torná-las humanizadas.
   - Adicionar **memória** e **ferramentas**: memória simples do próprio N8N; ferramentas: calculadora e Wikipedia.
4. **Registrar na Planilha:** conectar o *node* do **Google Sheets** para adicionar uma nova linha com os dados da interação.

## n8n: Cloud vs. Self-Hosted

* **n8n Cloud:** versão paga e gerenciada.
* **n8n Self-Hosted:** uso do código-fonte disponibilizado pelo n8n em servidores ou máquinas próprias, com economia nos custos de assinatura em troca da responsabilidade pela infraestrutura e manutenção.

## Como Executar / Importar

1. Tenha uma instância do **n8n** em funcionamento (Cloud ou Self-Hosted).
2. Importe o arquivo `.json` do workflow correspondente a este fluxo no editor do n8n.
3. Configure suas credenciais (como a chave da **Groq** e a autorização do **Google Sheets** com acesso à planilha de destino).
4. Ative o fluxo e compartilhe o link do chat para testar as interações e conferir os registros na planilha.

<img width="1919" height="564" alt="Captura de tela 2026-12-06 203809" src="https://github.com/user-attachments/assets/90c52ea9-fd38-4013-9256-be7a862282f0" />
<img width="1919" height="780" alt="Captura de tela 2026-12-06 203737" src="https://github.com/user-attachments/assets/c3f79042-97c1-4a08-b5c4-e1a3ca02f856" />
<img width="1916" height="593" alt="Captura de tela 2026-12-06 203712" src="https://github.com/user-attachments/assets/5fd1aa7e-dfde-46e3-ab00-ea770cc938bc" />
<img width="767" height="941" alt="Captura de tela 2026-12-06 203616" src="https://github.com/user-attachments/assets/14f4f376-092c-486e-82b6-1edf01c41bf1" />
