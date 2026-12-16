# Mosconautas

Libs TypeScript modulares para construir aplicações: cada pacote resolve uma coisa e combina com os demais.

> As libs estão em fase **alpha**: a API pode mudar entre versões, e os pacotes ainda não foram publicados no npm.

## Libs

### Fundamentos

| Lib | Descrição |
|---|---|
| [types.js](https://github.com/mosconautas/types.js) | Tipos utilitários e mixins para TypeScript |
| [error.js](https://github.com/mosconautas/error.js) | Hierarquia de exceções para aplicações TypeScript: argumento, domínio, sistema e não encontrado |
| [either.js](https://github.com/mosconautas/either.js) | Tipo Either (Left/Right) para tratar sucesso e falha sem lançar exceções |
| [disposable.js](https://github.com/mosconautas/disposable.js) | Contrato e classe base para liberação de recursos (Disposable) |
| [dependency-injection.js](https://github.com/mosconautas/dependency-injection.js) | Injeção de dependências para TypeScript, baseada em injection-js |
| [coercion.js](https://github.com/mosconautas/coercion.js) | Coerção de valores para tipos primitivos, datas, arrays e objetos |
| [data.js](https://github.com/mosconautas/data.js) | Mappers, DTOs, view models e serializadores para conversão de dados |
| [validation.js](https://github.com/mosconautas/validation.js) | Validação de dados com uma interface única para Zod e Joi |
| [text.js](https://github.com/mosconautas/text.js) | Manipulação de texto: conversão de case, formatação, normalização, tokenização e similaridade |
| [time.js](https://github.com/mosconautas/time.js) | Datas, horários, durações e intervalos com suporte a fuso horário, baseado em date-fns |
| [crypto.js](https://github.com/mosconautas/crypto.js) | Identificadores (UUID, ULID, KSUID, CUID), JWT/JWS e compressão |
| [test.js](https://github.com/mosconautas/test.js) | Utilitários de teste: abstrações de mock e spy para Jest |
| [chrono.js](https://github.com/mosconautas/chrono.js) | Extração de datas e horários a partir de texto |

### Configuração e infraestrutura

| Lib | Descrição |
|---|---|
| [config.js](https://github.com/mosconautas/config.js) | Carregamento e leitura de configurações com suporte a YAML, TOML e XML |
| [env.js](https://github.com/mosconautas/env.js) | Carregamento e leitura de variáveis de ambiente com dotenv |
| [logger.js](https://github.com/mosconautas/logger.js) | Interface de logging com implementação para console |
| [io.js](https://github.com/mosconautas/io.js) | Abstração de sistema de arquivos para Node.js, Bun e navegador |
| [cli.js](https://github.com/mosconautas/cli.js) | Execução de comandos shell e montagem de argumentos de linha de comando |
| [caching.js](https://github.com/mosconautas/caching.js) | Abstração de cache com suporte a Redis e decorator Cacheable |
| [queue.js](https://github.com/mosconautas/queue.js) | Abstração de filas com implementações em Bull e em memória |
| [storage.js](https://github.com/mosconautas/storage.js) | Contratos para armazenamento de arquivos: upload, download, URL assinada e exclusão |
| [in-memory.js](https://github.com/mosconautas/in-memory.js) | Implementações em memória de cache, fila e repositório |

### Web e autenticação

| Lib | Descrição |
|---|---|
| [http.js](https://github.com/mosconautas/http.js) | Cliente HTTP com implementações em Axios e Fetch e erros tipados |
| [router.js](https://github.com/mosconautas/router.js) | Roteamento HTTP para Express e Fastify com geração de OpenAPI |
| [mvc.js](https://github.com/mosconautas/mvc.js) | Controllers prontos para CRUD, autenticação, cache, upload e health check |
| [auth.js](https://github.com/mosconautas/auth.js) | Tokens de autenticação Basic e Bearer |
| [oauth2.js](https://github.com/mosconautas/oauth2.js) | Contratos para fluxos de autenticação OAuth2 |
| [otp.js](https://github.com/mosconautas/otp.js) | Geração e verificação de senhas de uso único (HOTP e TOTP) |

### Banco de dados

| Lib | Descrição |
|---|---|
| [database.js](https://github.com/mosconautas/database.js) | Abstrações de banco de dados: repositório, unit of work, transação, filtros e paginação |
| [sql.js](https://github.com/mosconautas/sql.js) | Construtor e compilador de consultas SQL |
| [knex.js](https://github.com/mosconautas/knex.js) | Repositório, transações, migrations e seeds com Knex |
| [mongodb.js](https://github.com/mosconautas/mongodb.js) | Repositório, transações, unit of work e cache para MongoDB |
| [firestore.js](https://github.com/mosconautas/firestore.js) | Repositório, transações, unit of work e cache para Google Firestore |
| [bigquery.js](https://github.com/mosconautas/bigquery.js) | Repositório, migrations e seeds para Google BigQuery, com integração ao Knex |
| [elasticsearch.js](https://github.com/mosconautas/elasticsearch.js) | Cliente, mapper e repositório para Elasticsearch |

### Mensageria e notificações

| Lib | Descrição |
|---|---|
| [mail.js](https://github.com/mosconautas/mail.js) | Envio de e-mails com Nodemailer |
| [sms.js](https://github.com/mosconautas/sms.js) | Envio de SMS com Zenvia |
| [push.js](https://github.com/mosconautas/push.js) | Contratos para envio de notificações push |
| [chat.js](https://github.com/mosconautas/chat.js) | Contratos e modelos de mensagem para integrações de chat |
| [whatsapp.js](https://github.com/mosconautas/whatsapp.js) | Integração com WhatsApp via Baileys |

### Integrações

| Lib | Descrição |
|---|---|
| [google.js](https://github.com/mosconautas/google.js) | Integrações Google: Gemini, Calendar, Pub/Sub, Logging, OAuth2 e compras no Android |
| [firebase.js](https://github.com/mosconautas/firebase.js) | Integração com Firebase: autenticação, push e storage |
| [apple.js](https://github.com/mosconautas/apple.js) | Integração com Apple: tokens de autenticação e compras |
| [youtube.js](https://github.com/mosconautas/youtube.js) | Cliente da YouTube Data API: vídeos, canais, busca e legendas |
| [purchase.js](https://github.com/mosconautas/purchase.js) | Contratos e modelo de transação para validação de compras |
| [worksheet.js](https://github.com/mosconautas/worksheet.js) | Leitura de planilhas Google Sheets, XLSX e CSV |
| [avtoolkit.js](https://github.com/mosconautas/avtoolkit.js) | Ferramentas de áudio e vídeo com FFmpeg |
| [calendar.js](https://github.com/mosconautas/calendar.js) | Modelos e contratos para calendários e eventos |

### Inteligência artificial

| Lib | Descrição |
|---|---|
| [llm.js](https://github.com/mosconautas/llm.js) | Contratos para modelos de linguagem: prompts, saída estruturada, agentes e ferramentas |
| [langchain.js](https://github.com/mosconautas/langchain.js) | Implementação de LLM, agentes e embeddings com LangChain |
| [classifier.js](https://github.com/mosconautas/classifier.js) | Classificação de texto com embeddings, protótipos e LLM |

### Em desenvolvimento

| Lib | Descrição |
|---|---|
| [admin.js](https://github.com/mosconautas/admin.js) | Pacote administrativo da Mosconautas (em desenvolvimento) |
| [tiktok.js](https://github.com/mosconautas/tiktok.js) | Integração com TikTok (em desenvolvimento) |

## Contribuindo

Para criar uma nova lib, use o [plugin.template.js](https://github.com/mosconautas/plugin.template.js).

Cada repositório tem seu próprio `CONTRIBUTING.md`. Para reportar uma vulnerabilidade, siga o `SECURITY.md` do repositório em vez de abrir uma issue pública.
