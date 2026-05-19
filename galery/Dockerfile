# Stage 1: Compilar o binário Go
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Instalar certificados CA e git se necessário
RUN apk --no-cache add git ca-certificates

# Copiar os arquivos de dependência e fazer download
COPY go.mod go.sum ./
RUN go mod download

# Copiar os códigos fonte
COPY . .

# Compilar o binário Go otimizado (sem informações de debug para reduzir tamanho)
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o /app/galery .

# Stage 2: Imagem minimalista de execução
FROM alpine:3.19

RUN apk --no-cache add ca-certificates

WORKDIR /app

# Copiar o binário do estágio de compilação
COPY --from=builder /app/galery /app/galery

# Expor a porta que a galeria de websockets escuta
EXPOSE 8081

# Rodar como usuário não-privilegiado por motivos de segurança
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Comando para iniciar o serviço
CMD ["/app/galery"]
