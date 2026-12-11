#Stage 1: Build
FROM golang:alpine AS builder
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

#Stage 2: Runtime

FROM alpine:3.21
RUN adduser -D -H -u 10001 appuser
WORKDIR /app

COPY --from=builder /app/server /app/server
USER appuser

EXPOSE 8082
CMD ["/app/server"]


