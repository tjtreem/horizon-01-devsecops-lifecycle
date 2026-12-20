FROM golang:1.24.5 AS builder
WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download
COPY . .

RUN go build -o chirpy .

FROM debian:bookworm-slim
WORKDIR /app

COPY --from=builder /app/chirpy ./
COPY --from=builder /app/public/ ./public/

EXPOSE 8080
CMD ["./chirpy"]
