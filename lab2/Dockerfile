FROM ubuntu:22.04 AS builder

# Установка зависимостей
RUN apt-get update && \
    apt-get install -y cmake g++ git && \
    rm -rf /var/lib/apt/lists/*

# Рабочая директория
WORKDIR /app

# Копируем весь проект внутрь контейнера
COPY . .

# Сборка (указываем папку lab2 как источник)
RUN rm -rf build && \
    cmake -S lab2 -B build && \
    cmake --build build --target matrix_calculator

# Финальный минимальный образ
FROM ubuntu:22.04
WORKDIR /app

# Копируем только бинарник
COPY --from=builder /app/build/matrix_calculator .

# Запускаем программу
CMD ["./matrix_calculator"]
