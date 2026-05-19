# Stage 1: Dependências e Compilação
FROM node:20-alpine AS builder

WORKDIR /app

# Instalar dependências necessárias para compilação (ex: python, make, g++ se houver pacotes nativos)
RUN apk add --no-cache libc6-compat

# Copiar arquivos de dependências
COPY package*.json ./
RUN npm ci

# Copiar todo o código
COPY . .

# Argumentos de Build para variáveis de ambiente públicas do Next.js
ARG NEXT_PUBLIC_API_URL
ARG NEXT_PUBLIC_ENABLE_TOKEN_GATING=true

ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_ENABLE_TOKEN_GATING=$NEXT_PUBLIC_ENABLE_TOKEN_GATING
ENV NEXT_TELEMETRY_DISABLED=1

# Gerar o cliente Prisma
RUN npx prisma generate

# Executar a build do Next.js (com suporte ao standalone configurado no next.config.ts)
RUN npm run build

# Stage 2: Imagem de execução final
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copiar arquivos necessários do build standalone
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=builder --chown=nextjs:nodejs /app/prisma ./prisma

USER nextjs

EXPOSE 3000

# Executar o servidor Next.js standalone compilado
CMD ["node", "server.js"]
