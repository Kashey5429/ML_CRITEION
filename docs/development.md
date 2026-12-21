# Запуск стенда

Выполните команды из корня репозитория в Docker с поддержкой Linux-контейнеров. При первом запуске сборка Apache MADlib из исходного кода может занять несколько минут.

```powershell
docker compose --profile bench up -d --build bench-db
docker compose up -d --build api worker frontend
docker compose ps -a
```

Сервис `migrate` применяет миграции перед запуском приложения. Настройки локального стенда приведены в [.env.example](../.env.example).

Откройте [приложение](http://localhost:8080) или [справочник HTTP API](http://localhost:8000/docs). Если приложение недоступно, проверьте [готовность управляющей БД](http://localhost:8000/health/ready) и журналы командой `docker compose logs --tail 50 api worker migrate`.

Для остановки с сохранением данных выполните `docker compose --profile bench down`.
