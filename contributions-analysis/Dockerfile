# Stage 1: Compilar a API Go
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Instalar ca-certificates e git se necessário
RUN apk --no-cache add git ca-certificates

# Copiar os arquivos de dependência e fazer download
COPY go.mod go.sum ./
RUN go mod download

# Copiar os códigos fonte
COPY . .

# Compilar o binário da API Go otimizado
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o /app/api ./cmd/api

# Stage 2: Imagem minimalista de execução
FROM alpine:3.19

RUN apk --no-cache add ca-certificates

WORKDIR /app

# Copiar o binário do estágio de compilação
COPY --from=builder /app/api /app/api

# Copiar o .env.example como .env de fallback padrão
# Isso garante que a chamada do Go 'godotenv.Load(".env")' não falhe por falta de arquivo.
# Na VPS, as variáveis de ambiente passadas pelo Docker Compose continuarão sobresscrevendo as configurações.
COPY --from=builder /app/.env.example /app/.env

# Expor a porta em que a API escuta (definida no env ADDRESS=:8080)
EXPOSE 8080

# Rodar como usuário não-privilegiado
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Comando para iniciar a API apontando para o arquivo .env padrão
CMD ["/app/api", "-env", "/app/.env"]
