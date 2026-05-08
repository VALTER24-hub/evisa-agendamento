# CHANGELOG — JARVIS eVisa Agendamento

## [2.0.0] — 2026-05-08

### ✨ Features Adicionadas

#### 1. Dashboard Visual em Tempo Real
- **arquivo**: `dashboard.js`
- Renderização automática a cada 1 segundo
- Estado atual do passo com duração
- Timeline dos últimos 5 eventos com timestamps
- Métricas (reinícios, redirects)
- Próximas ações previstas dinamicamente
- Relatório final colorido ao encerrar (CTRL+C)
- Arquivo de relatório salvo automaticamente

#### 2. Persistência SQLite
- **arquivo**: `db-manager.js`
- 4 tabelas criadas automaticamente:
  - `executions` — Rastreamento de sessões
  - `steps` — Timeline completa de passos
  - `retries` — Log de tentativas
  - `slots` — Slots encontrados/agendados
- Session ID único por execução
- Timestamps e duração de cada operação
- Índices para queries rápidas

#### 3. Retry Exponencial com Backoff
- **arquivo**: `retry-manager.js`
- Backoff exponencial: 5s, 10s, 20s, 40s, 80s-300s
- Jitter inteligente (±20%) para espaçamento natural
- Diferenciação entre erros críticos e transientes
- Limite configurável (padrão: 4 tentativas)
- Logging estruturado de cada tentativa

#### 4. Ferramentas CLI
- **arquivo**: `db-inspector.js`
  - Visão geral do banco de dados
  - Inspeção de execução recente (`-r`)
  - Execução específica por ID (`-s`)
  - Estatísticas consolidadas (`-c`)
  
- **arquivo**: `db-clear.js`
  - Limpeza segura de todas as tabelas

### 🔄 Mudanças em Arquivos Existentes

#### main.js
- Integração com `DBManager`, `Dashboard`, `RetryManager`
- Session ID único gerado no startup
- Handler SIGINT para relatório final
- Logging estruturado v2.0

#### package.json
- Versão atualizada para 2.0.0
- Novas dependências:
  - `chalk` — Cores no terminal
  - `sqlite3` — Base de dados
  - `strip-ansi` — Limpeza de formatação
- Novos scripts:
  - `npm run inspect` — Visão geral
  - `npm run inspect:last` — Última execução
  - `npm run inspect:stats` — Estatísticas
  - `npm run clear:db` — Limpar BD

### 📚 Documentação

- **README.md** — Guia completo de uso e features
- **CHANGELOG.md** (este arquivo) — Histórico de versões
- **config.json.example** — Template de configuração

### 🛡️ Segurança

- **`.gitignore`** — Credenciais, DB e cookies ignorados
- Sem sincronização remota de dados sensíveis
- Logs sem informações confidenciais

### 📊 Métricas Rastreadas

Por Execução:
- Session ID, timestamps, status, duração
- Número de passos, retries, slot agendados

Por Passo:
- Nome, timestamp, duração, detalhes, erro

Por Retry:
- Número tentativa, motivo, backoff aplicado

Por Slot:
- Data, período, status, timestamps

### 🔗 Integração Completa

- Dashboard renderiza em tempo real durante execução
- Banco de dados atualizado para cada passo/retry
- Retry manager integrado com automação
- Session ID passado para todas as operações
- Relatório final gerado automaticamente ao encerrar

---

## [1.0.0] — 2026-04-15

### ✨ Features Iniciais

- Automação Puppeteer com Stealth Plugin
- Login com 2Captcha (reCAPTCHA Enterprise)
- Preenchimento automático de questionário + formulário
- Verificação de slots de agendamento
- Scheduler de verificação periódica
- Watchdog de redirect com reinício automático
- Gerenciamento de cookies persistidos
- Logging estruturado em terminal

### 📦 Stack

- Node.js + Puppeteer
- node-cron para scheduling
- 2Captcha para reCAPTCHA
- Cookies em JSON local

---

## 🎯 Roadmap Futuro

### v2.1.0 (Planejado)
- [ ] Notificações por email/Telegram ao encontrar slots
- [ ] Interface web alternativa (Dashboard web em localhost:3000)
- [ ] Exportação de relatórios em PDF/CSV
- [ ] Gráficos de tendências (slots/retries ao longo do tempo)
- [ ] Configuração de padrões de retry por tipo de erro

### v2.2.0 (Planejado)
- [ ] Suporte a múltiplas contas em paralelo
- [ ] API REST para controle remoto
- [ ] Autenticação OAuth para config remota
- [ ] Cache de reCAPTCHA resolvido (15min)
- [ ] Pool de proxies para rotação automática

### v3.0.0 (Visão)
- [ ] Docker + Docker Compose para deployment
- [ ] GitHub Actions para agendamento em cloud
- [ ] Sincronização em tempo real com servidor remoto
- [ ] Machine Learning para predição de disponibilidade
- [ ] Interface gráfica com Electron v3

---

## 🐛 Bug Fixes & Melhorias Recentes

### v2.0.0
- ✅ Tratamento robusto de chrome-error:// URLs
- ✅ Evita força-navegação após redirect JS
- ✅ Jitter em backoff para evitar thundering herd
- ✅ Detecção de sessão perdida pré-agendamento
- ✅ Watchdog com limite de redirects

### v1.0.0 → v2.0.0
- ✅ Dashboard visual em tempo real
- ✅ Persistência de dados em SQLite
- ✅ Retry exponencial configurável
- ✅ Relatórios automáticos
- ✅ Ferramentas CLI de inspeção

---

## 📝 Notas Importantes

### Quebras Compatibilidade
- **v1.0 → v2.0**: Formato de logging mudou (agora com timestamps nos passos)
  - Relatórios antigos v1.0 precisam ser migrados manualmente para SQLite

### Migrações Recomendadas
- Executar `npm run clear:db` ao atualizar para v2.0.0
- Reconfigur `config.json` se necessário

### Recursos Descontinuados
- Nenhum (v2.0 é retrocompatível em funcionalidades)

---

## 🙏 Contribuidores

- **VALTER24-hub** — Desenvolvimento principal v2.0

---

**Última atualização**: 2026-05-08
**Versão atual**: 2.0.0 ✅ Production Ready
