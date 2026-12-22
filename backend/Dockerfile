# ---------- Этап 1: сборка ----------
# Используем образ с компилятором Go только для компиляции бинарника, чтобы он не попал в финальный образ
FROM golang:1.22-alpine AS builder

WORKDIR /build

# Сначала копируем только файл зависимостей: этот слой кэшируется при изменении исходного кода
COPY go.mod go.sum ./
RUN go mod download

# Копируем остальной исходный код и собираем статический бинарник без отладочной информации для уменьшения размера
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/app ./main.go

# ---------- Этап 2: исполнение ----------
# distroless/static:nonroot не содержит shell и пакетного менеджера, и запускает процесс не от root (безопасность и малый вес)
FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app

# Переносим только готовый скомпилированный бинарник со стадии сборки
COPY --from=builder /out/app /app/app

EXPOSE 8080

# ENTRYPOINT фиксирует запускаемый бинарник приложения
ENTRYPOINT ["/app/app"]
