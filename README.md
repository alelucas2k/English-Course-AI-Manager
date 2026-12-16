# English Course AI Manager

ERP conversacional para uma escola de inglês. Um time de agentes de IA cuida de notas, mensalidades e comunicação com os alunos a partir de pedidos escritos em linguagem natural, sem formulário nenhum.

Construí para administrar o meu próprio curso de inglês: em vez de abrir a planilha e preencher células, eu escrevo "cadastre a Maria com 8, 7 e 9 e gere o boletim dela" e o sistema resolve.

## Como funciona

A interface é um chat em Streamlit. Cada pedido vira uma Task entregue a uma Crew hierárquica do CrewAI: um LLM gerente interpreta a solicitação, divide em etapas e delega para os agentes certos. Nenhum agente é chamado diretamente pelo usuário.

| Agente | Responsabilidade |
|---|---|
| Secretário Acadêmico | Cadastro de alunos (individual ou em lote), consulta e atualização de notas, remoção de registros, boletim em PDF |
| Diretor Financeiro | Registro de pagamentos, atualização de status, lista de inadimplentes, recibo em PDF |
| Coordenador de Comunicação | Avisos de texto e envio dos PDFs gerados para o grupo do Telegram |
| Assistente Virtual | Tutorial do sistema e ajuda para formular os comandos |

Os dados ficam em uma planilha do Google Sheets, com as abas `Notas` e `Financeiro`, acessada por service account via gspread. A barra lateral mostra total de alunos, pendências financeiras e média geral, calculadas direto da planilha.

## Stack

- **Orquestração:** CrewAI (`Process.hierarchical`, com manager LLM)
- **Modelo:** Gemini 2.5 Flash via OpenRouter
- **Interface:** Streamlit
- **Dados:** Google Sheets (gspread + google-auth)
- **Documentos:** fpdf2 para boletins e recibos
- **Notificações:** API do Telegram

## Exemplos de comandos

```
Cadastre o aluno João Pedro com Listening 8, Speaking 7 e Reading 9
Quais alunos estão inadimplentes?
Gere o boletim da Maria e envie no Telegram
Atualize o pagamento do Carlos para pago
Liste todos os alunos com as notas
```

## Instalação

```bash
git clone https://github.com/alelucas2k/English-Course-AI-Manager.git
cd English-Course-AI-Manager
pip install -r requirements.txt
```

## Configuração

Crie um arquivo `.env` na raiz:

```
OPENROUTER_API_KEY=sua_chave
SPREADSHEET_ID=id_da_sua_planilha
TELEGRAM_BOT_TOKEN=token_do_bot
TELEGRAM_CHAT_ID=id_do_grupo
```

Coloque também o `credentials.json` da service account do Google Cloud na raiz do projeto, e compartilhe a planilha com o e-mail dessa service account. A planilha precisa ter duas abas, `Notas` e `Financeiro`.

> `.env` e `credentials.json` carregam segredos e não devem ser versionados.

## Executar

```bash
streamlit run app.py
```

Se a conexão com o Google Sheets falhar, o app sobe mesmo assim e avisa no console — o chat continua funcionando, só sem os dados.

## Estrutura

```
app.py        interface Streamlit, dashboard e montagem da Crew
agents.py     papéis, objetivos e backstories dos quatro agentes
tools.py      ferramentas de planilha, geração de PDF e Telegram
config.py     variáveis de ambiente, LLM e conexão com o Google Sheets
```

## Status

Projeto pessoal em evolução, usado na gestão real do curso.
