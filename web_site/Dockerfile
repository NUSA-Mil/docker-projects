# Используем Nginx для раздачи статических файлов
FROM nginx:alpine

# Копируем все HTML файлы в стандартную папку Nginx
COPY . /usr/share/nginx/html/

# Порт 80 открыт по умолчанию в образе nginx