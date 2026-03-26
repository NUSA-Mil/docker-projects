# Используем образ с JDK для компиляции и запуска
FROM eclipse-temurin:21-jdk-alpine

WORKDIR /app

# Копируем исходный код
COPY calc.java game.java ./

# Компилируем оба файла при сборке образа
RUN javac calc.java game.java

# По умолчанию запускаем игру с угадыванием числа
CMD ["java", "game"]