# Portal Coopersign

[![CI](https://github.com/sidneyoliveiraj/Portal-Coopersign/actions/workflows/ci.yml/badge.svg)](https://github.com/sidneyoliveiraj/Portal-Coopersign/actions/workflows/ci.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=sidneyoliveiraj_Portal-Coopersign&metric=alert_status)](https://sonarcloud.io/dashboard?id=sidneyoliveiraj_Portal-Coopersign)

Sistema web de gestão da produção da **Coopersign**, cooperativa de comunicação visual (impressão digital de grandes formatos e recorte eletrônico).

- **Produção:** https://coopersign.chilecentral.cloudapp.azure.com
- **Documentação:** [Wiki](https://github.com/sidneyoliveiraj/Portal-Coopersign/wiki)

## Motivação

Os pedidos da Coopersign são controlados em papel, WhatsApp e planilhas, e as informações divergem entre essas fontes. O resultado são erros no cálculo de metragem e valor, fila de produção sem registro, retrabalho sem custo apurado e clientes sem acompanhamento do pedido. O sistema centraliza o pedido, do lançamento à conclusão.

## Funcionalidades

1. **Registro do pedido** com cálculo de metragem e valor (cobrança mínima de 1 m² por peça) e leitura das medidas do arquivo de arte.
2. **Validação técnica** pelo finalizador: aprovação com escolha da máquina ou rejeição com motivo.
3. **Fila de produção por máquina**, ordenada por prazo e atualizada em tempo real.
4. **Retrabalho** com motivo e custo.
5. **Fechamento de conta** dos clientes que pagam no fim do período, com comprovante para impressão.
6. **Relatórios e indicadores**: receita, pedidos por máquina e material, gasto com retrabalho e tempo médio de produção.
7. **Portal do cliente** para acompanhamento dos próprios pedidos.

## Arquitetura

[![Diagrama de containers (C4, nível 2)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel2-containers.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel2-containers.png)

*Diagrama de containers (C4, nível 2).*

Cliente-servidor: SPA em React e API REST em Node.js/Express, com PostgreSQL. A API é organizada em camadas (`routes` → `controllers` → `services` → `repositories`) e isola os dados de cada organização por `organizacao_id`, aplicado em todas as consultas. Contexto, componentes, implantação, modelo de dados e atributos de qualidade estão em [Arquitetura](https://github.com/sidneyoliveiraj/Portal-Coopersign/wiki/Arquitetura).

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, TypeScript, Vite, Mantine, Socket.io client |
| Backend | Node.js 22, TypeScript, Express 5, Prisma 7, Socket.io, JWT, bcrypt |
| Banco | PostgreSQL 16 |
| Infra | Docker, GitHub Actions, Caddy, Azure |
| Qualidade | Vitest, Testing Library, Biome, ESLint, SonarCloud |
| Observabilidade | Prometheus, Grafana |

## Como rodar localmente

Pré-requisitos: Node.js 22 e Docker.

```bash
docker compose up -d                  # PostgreSQL na porta 5432

cd backend
npm install
npm run prisma:generate               # gera o cliente do Prisma (não vai para o Git)
cp .env.example .env
npx prisma migrate deploy
npx tsx prisma/seed.ts                # usuários de teste, senha senha123
npm run dev                           # API em http://localhost:3000

# em outro terminal, na raiz do repositório
cd frontend
npm install
npm run dev                           # http://localhost:5173
```

Usuário de teste: `admin@coopersign.dev` / `senha123`. Outros perfis e alteração do banco: [Execução local](https://github.com/sidneyoliveiraj/Portal-Coopersign/wiki/Execucao-Local).

## Testes

Na raiz do repositório:

```bash
cd backend
npm run test:coverage                 # 288 testes, 94,6% das linhas

cd ../frontend
npm run test:coverage                 # 68 testes, acima de 45% das linhas
```

O CI executa lint, build, testes com cobertura e análise do SonarCloud em cada pull request e em cada push na `main`. Detalhes: [Testes e qualidade](https://github.com/sidneyoliveiraj/Portal-Coopersign/wiki/Testes-e-Qualidade).

## Deploy

Cada push na `main` aprovado no CI é publicado pelo workflow **Deploy**: as imagens Docker recebem a tag do commit, são publicadas no GitHub Container Registry e a VM é atualizada. Rollback: executar o mesmo workflow informando o commit. Secrets, monitoramento e backup: [Deploy e operação](https://github.com/sidneyoliveiraj/Portal-Coopersign/wiki/Deploy-e-Operacao).

## Decisões técnicas

Registradas como ADRs em [Decisões técnicas](https://github.com/sidneyoliveiraj/Portal-Coopersign/wiki/Decisoes-Tecnicas): stack do backend, Prisma, multi-tenant, cobrança mínima de 1 m², leitura das medidas no navegador, retrabalho, tempo real, concorrência, hospedagem, deploy, linter e limite de tentativas de login.

## Estrutura do repositório

```
backend/     API (src/routes, controllers, services, repositories, lib, middlewares) e prisma/
frontend/    SPA (src/pages, components e funções puras testadas)
deploy/      docker-compose de produção, Caddyfile, Prometheus e painel do Grafana
.github/     CI, deploy e modelo de pull request
```

## Como contribuir

Abra uma issue, crie uma branch a partir da `main`, escreva o teste antes do código e abra um pull request. O CI e o Quality Gate do SonarCloud precisam passar.

## Licença

Código sob a licença [MIT](LICENSE).

## Licenças de terceiros

Bibliotecas: MIT (React, Mantine, Express, Socket.io, bcrypt, helmet, jsonwebtoken, Recharts, pdf-lib), Apache 2.0 (Prisma, prom-client), BSD-2-Clause (dotenv) e MIT-0 (Nodemailer). Infraestrutura: PostgreSQL (PostgreSQL License), Caddy e Prometheus (Apache 2.0) e Grafana (AGPL 3.0, sem modificação).

## Autor

Sidney Cardoso de Oliveira Junior. Projeto de Portfólio e PAC Extensionista VIII, Engenharia de Software, Católica SC, 2026, em parceria com a Coopersign.
