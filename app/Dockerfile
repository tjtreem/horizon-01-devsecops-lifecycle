FROM golang:1.27.5 AS builder
WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download
COPY . .

RUN go build -o chirpy .

FROM debian:bookworm-slim
WORKDIR /app

RUN groupadd --gid 10001 chirpy && \
    useradd --uid 10001 --gid chirpy --no-create-home \
    --shell /usr/sbin/nologin chirpy

COPY --from=builder /app/chirpy ./
COPY --from=builder /app/public/ ./public/

USER chirpy:chirpy
EXPOSE 8080
CMD ["./chirpy"]
