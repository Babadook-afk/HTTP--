
```markdown
# Простой HTTP-сервер для раздачи файлов на базе Nginx

## Важные замечания
- ❗ **Никогда не используйте русские имена файлов и каталогов!**
- ❗ **Никогда не используйте пробелы и спец.символы в именах файлов и каталогов!**
- ❗ **Перед созданием проекта убедитесь, что порт 8082 не занят другим приложением!**

## Проверка занятости порта 8082

### Windows (CMD)
```cmd
netstat -ano | findstr :8082
```

### Windows (PowerShell)
```powershell
Get-NetTCPConnection -LocalPort 8082 -ErrorAction SilentlyContinue
```

### Linux/Mac/WSL 2.0
```bash
sudo lsof -i :8082
# или
netstat -tuln | grep :8082
```

Если порт занят, завершите процесс или используйте другой порт.

## Создание тестового файла

### Windows (CMD)
```cmd
echo Hello from HTTP server > test.txt
```

### Windows (PowerShell)
```powershell
"Hello from HTTP server" | Out-File -FilePath test.txt -Encoding utf8
```

### Linux/Mac/WSL 2.0
```bash
echo "Hello from HTTP server" > test.txt
```

## Запуск HTTP-сервера

### Windows (CMD)
```cmd
docker run -d ^
  --name http-server ^
  -p 8082:80 ^
  -v %cd%:/usr/share/nginx/html ^
  nginx:alpine
```

### Windows (PowerShell)
```powershell
docker run -d `
  --name http-server `
  -p 8082:80 `
  -v ${PWD}:/usr/share/nginx/html `
  nginx:alpine
```

### Linux/WSL 2.0/Mac
```bash
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```

## Проверка работы сервера

### Windows (CMD/PowerShell)
```cmd
curl http://localhost:8082/test.txt
```

### Linux/Mac/WSL 2.0
```bash
curl http://localhost:8082/test.txt
```

Ожидаемый результат:
```
Hello from HTTP server
```

## Дополнительные команды

### Просмотр логов контейнера
```bash
docker logs http-server
```

### Остановка сервера
```bash
docker stop http-server
```

### Удаление контейнера
```bash
docker rm http-server
```

### Перезапуск сервера
```bash
docker restart http-server
```

### Проверка запущенных контейнеров
```bash
docker ps
```

## Тестирование доступа к файлам

Создайте несколько тестовых файлов и проверьте доступ к ним:

```bash
# Создание HTML файла
echo "<h1>Hello from HTML</h1>" > test.html

# Создание JSON файла
echo '{"message": "Hello from JSON"}' > test.json

# Проверка доступа
curl http://localhost:8082/test.html
curl http://localhost:8082/test.json
```

## Возможные проблемы и их решение

### 1. Ошибка "port is already allocated"
**Решение:** Освободите порт или измените порт в команде запуска:
```bash
docker run -d -p 8083:80 --name http-server -v $(pwd):/usr/share/nginx/html nginx:alpine
```

### 2. Ошибка "file not found"
**Решение:** Проверьте путь к файлу и его наличие в текущей директории:
```bash
# Проверка текущей директории
pwd  # Linux/Mac
cd   # Windows

# Список файлов
ls -la  # Linux/Mac
dir     # Windows
```

### 3. Проблемы с правами доступа в Linux/Mac
**Решение:** Если возникают проблемы с правами, попробуйте:
```bash
chmod 644 test.txt
```