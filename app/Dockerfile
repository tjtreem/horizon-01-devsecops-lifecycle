FROM golang:1.27.5 AS builder
WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download
COPY . .

RUN CGO_ENABLED=0 go build -o chirpy .

FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app

COPY --from=builder /app/chirpy ./
COPY --from=builder /app/public/ ./public/

USER 65532:65532

EXPOSE 8080
CMD ["./chirpy"]
