# Manual de execução local

## 1. Pré-requisitos

- Git
- Node.js e pnpm
- Python 3.11 ou superior
- Docker com Docker Compose

## 2. Configurar ambiente

Na raiz do projeto, crie os arquivos locais de ambiente a partir dos exemplos:

```bash
cp .env.example .env
cp apps/server/.env.example apps/server/.env
cp apps/mobile/.env.example apps/mobile/.env
```

Ajuste os endereços e configurações locais necessários nos arquivos `.env`. Para usar o Expo Go em outro dispositivo, configure os endereços de API e Supabase para o IP da máquina na rede local.

Gere as chaves locais do Supabase:

```bash
pnpm supabase:keys
```

## 3. Instalar dependências

Na raiz do projeto:

```bash
pnpm install
```

## 4. Iniciar os serviços locais

Suba os serviços de banco e suporte definidos no Docker Compose:

```bash
docker compose up -d
```

Aplique as migrations do backend:

```bash
pnpm --filter @api/server db:migration:apply
```

## 5. Executar a aplicação

Inicie o backend e o aplicativo Expo em paralelo:

```bash
pnpm dev
```

Ou inicie cada parte separadamente, em terminais distintos:

```bash
pnpm dev:server
pnpm dev:mobile
```

O backend fica disponível em `http://localhost:3333`, a documentação da API em `http://localhost:3333/docs` e o Expo exibirá o endereço do Metro bundler.
