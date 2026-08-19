# XGAMES — Sistema de Rastreamento e Gerenciamento Logístico

Portal completo de rastreamento de pedidos da XGAMES, com área pública somente
leitura (`/rastrear`) e painel administrativo protegido por login (`/admin`)
para gerenciar pedidos e a timeline logística.

## Stack

- **Next.js 16** (App Router, TypeScript, Turbopack)
- **Tailwind CSS v4** — identidade visual XGAMES (azul `#0958DB` / azul escuro `#133566`)
- **SQLite** via `better-sqlite3` + **Drizzle ORM** (zero dependências de rede/engine binária — funciona 100% offline)
- **jose** (JWT) + **bcryptjs** para autenticação do painel administrativo
- **Zod** para validação de entrada em todas as rotas de API
- **lucide-react** para ícones

Não há dependência de serviços externos (banco de dados, autenticação ou
storage na nuvem) — todo o sistema roda localmente com um único arquivo
SQLite.

## Como rodar

```bash
npm install
cp .env.example .env   # se o arquivo .env ainda não existir
# edite SESSION_SECRET no .env (ou gere um novo com: openssl rand -base64 32)

npm run db:seed        # cria as tabelas, etapas padrão da timeline,
                        # um usuário admin e 3 pedidos de exemplo

npm run dev             # http://localhost:3000
```

Ao rodar `npm run db:seed` pela primeira vez, um usuário administrador é
criado com uma **senha gerada aleatoriamente**, exibida uma única vez no
terminal. Guarde-a — ela não é armazenada em texto puro em nenhum lugar
(apenas o hash bcrypt é salvo no banco). Se perdê-la, apague o arquivo
`data/xgames.db` e rode `npm run db:seed` novamente, ou defina
`SEED_ADMIN_USERNAME` / `SEED_ADMIN_PASSWORD` no `.env` antes de rodar o seed.

Para produção:

```bash
npm run build
npm run start
```

## Fluxo do sistema

**Cliente:** acessa `/rastrear` → digita o código de rastreio → o sistema
localiza o pedido e exibe apenas os dados públicos (cliente, código,
cidade/UF, produto, transportadora, previsão e status) e a timeline
completa da entrega. A página atualiza automaticamente a cada 30 segundos
para refletir novas etapas sem precisar recarregar.

**Administrador:** login em `/admin` → dashboard com estatísticas e tabela
de pedidos → "Novo pedido" cadastra cliente, endereço, produto,
transportadora, rota e configuração de tentativas de entrega → a timeline é
gerada automaticamente a partir das etapas configuradas em "Configurar
timeline" → o administrador pode editar qualquer etapa, pausar/retomar a
timeline, reprogramar (antecipar/atrasar) etapas futuras, definir a previsão
de entrega manualmente e consultar o histórico completo de alterações.

## Arquitetura

```
src/
  app/
    page.tsx                  Landing pública
    rastrear/page.tsx         Área pública de rastreamento (somente leitura)
    admin/
      login/page.tsx          Login administrativo (fora da proteção de rota)
      (protected)/            Grupo de rotas protegido (dashboard, pedidos, timeline)
    api/
      track/route.ts          API pública (somente dados necessários ao cliente)
      admin/**                APIs administrativas (todas exigem sessão válida)
  components/                 Componentes compartilhados (Timeline, StatusBadge, ...)
  components/admin/           Componentes do painel administrativo
  lib/
    db/                       Schema Drizzle, acesso a dados, seed
    timeline/engine.ts        Motor de cálculo da timeline (puro, sem I/O)
    timeline/defaultSteps.ts  Configuração padrão das etapas (editável via UI)
    auth/                     Sessão (JWT em cookie httpOnly) e hashing de senha
  proxy.ts                    Proxy (ex-middleware) — 1ª camada de proteção das rotas /admin
```

### Separação entre público e privado

- A API pública (`/api/track`) nunca retorna endereço completo, e-mail,
  telefone ou qualquer identificador interno — apenas os campos exigidos
  pela área do cliente.
- Toda rota `/admin/**` e `/api/admin/**` passa por duas camadas de
  verificação: uma checagem otimista no Proxy (`src/proxy.ts`, verifica a
  presença do cookie de sessão) e uma verificação criptográfica completa em
  cada rota (`requireAdmin()` em `src/lib/auth/dal.ts`, valida o JWT).
- Senhas de administrador são armazenadas apenas como hash bcrypt (nunca em
  texto puro).
- A API pública de rastreio tem rate limiting por IP (`src/lib/rateLimit.ts`)
  para reduzir consultas automatizadas abusivas.

### Timeline automática e configurável

Nenhum horário fica fixo no código. Cada etapa padrão
(`src/lib/timeline/defaultSteps.ts`, editável em `/admin/timeline-template`)
define apenas um **deslocamento em horas a partir da criação do pedido**
(`offsetHours`). Ao criar um pedido, `buildEventsForOrder()`
(`src/lib/timeline/engine.ts`) clona as etapas ativas e calcula
`scheduledAt = placedAt + offsetHours`.

O "status atual" de um pedido nunca é gravado como um campo fixo: ele é
sempre derivado comparando a hora atual com `scheduledAt` de cada evento
(`currentEvent()`). Isso é o que permite a atualização automática da área
pública — a cada nova consulta (ou a cada 30s de polling), o status mais
recente já é calculado, sem qualquer job em segundo plano.

- **Pausar/retomar:** ao pausar, o "agora" usado no cálculo fica congelado
  no instante da pausa. Ao retomar, todas as etapas ainda não atingidas são
  deslocadas pelo tempo total em que ficaram pausadas.
- **Reprogramar:** desloca em massa todas as etapas futuras em X horas
  (positivo = atrasar, negativo = antecipar).
- **Tentativas de entrega:** o número máximo de tentativas e o intervalo
  entre elas são configuráveis por pedido; alterar essa configuração
  regenera automaticamente as etapas de tentativa (preservando qualquer
  etapa que o administrador já tenha editado manualmente).
- **Edição manual:** qualquer etapa pode ser editada individualmente
  (nome, descrição, data/hora, localização, ícone, status, cancelamento).
  Toda alteração manual é marcada como tal e registrada no histórico do
  pedido (`change_history`), com data/hora e o administrador responsável.

### Preparado para integração futura com transportadora

A camada de dados (`src/lib/db/orders.ts`) e o motor de timeline são
desacoplados de qualquer transportadora específica. Para integrar uma API
real de rastreamento no futuro, o ponto de extensão natural é:

1. Um job/rota que consulta a API da transportadora e chama
   `updateOrderEvent()` para marcar etapas como concluídas com os dados
   reais recebidos (`isManual: false` continuaria representando "gerado
   automaticamente", mas por uma fonte externa em vez do cálculo por
   offset).
2. Ou um novo campo `carrierTrackingCode` + um adaptador por transportadora
   que traduz o payload da API externa para o formato de `OrderEventDTO`.

## Segurança

- Sessão administrativa: JWT assinado (HS256) armazenado em cookie
  `httpOnly`, `secure` (em produção) e `sameSite=lax`, com expiração de 8h.
- Todas as rotas de mutação validam o corpo da requisição com Zod.
- Código de rastreio e número de pedido são únicos (verificação de colisão
  na geração).
- `SESSION_SECRET` deve ser único por ambiente — nunca reutilize o valor de
  exemplo em produção.

## Dados de exemplo

O seed cria 3 pedidos com códigos de rastreio aleatórios, em diferentes
estágios da timeline (preparação, trânsito, rota de entrega), para testar a
área pública imediatamente. Rode o seed e veja os códigos no terminal, ou
consulte a lista completa em `/admin` após logar.
