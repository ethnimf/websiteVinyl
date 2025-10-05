
# VinylRec.Web (ASP.NET Core 8 MVC + Identity + EF Core)

## Быстрый старт
1. Установите .NET 8 SDK и SQL Server (LocalDB/Express).
2. В `appsettings.Development.json` проверьте строку подключения `Default`.
3. В корне:
   ```bash
   dotnet restore
   dotnet run
   ```
   Приложение поднимется на `http://localhost:5188` (см. `Properties/launchSettings.json`).

При первом запуске база создаётся через `EnsureCreated()` и выполняется сид `Seed.RunAsync` (создаёт роли и пользователя админа `admin@vinylrec.local` / `Adm1n!Pass`, а также 3 пластинки).

## Полезное
- Swagger: `http://localhost:5188/swagger`
- Получение JWT:
  ```http
  POST /api/auth/login
  {
    "email": "admin@vinylrec.local",
    "password": "Adm1n!Pass"
  }
  ```

## Роли
- Client, Seller, Admin, Courier.
Политики доступа описаны в `Program.cs`.

## Миграции
Для продакшена используйте миграции:
```bash
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
dotnet ef database update
```
И замените `EnsureCreated()` на `Migrate()`.

## Минимальные функции
- Каталог (`/Vinyls`), фильтрация/сортировка.
- Создание записи в каталоге (роль `Seller`).
- Простое API: `/api/catalog`, `/api/orders` (создать заказ, требуется JWT), `/api/orders/{id}/delivered` (роль `Courier`).

## Учётка администратора
Email: `admin@vinylrec.local`  
Пароль: `Adm1n!Pass` (смените).
# websiteVinyl
