1. POBRANIE PROJEKTU

👉 ktoś robi:

git clone https://github.com/twoj-repo.git

👉 potem otwiera folder w:

✔ Visual Studio
albo
✔ VS Code

🟦 2. BACKEND (.NET)

👉 otwórz folder np.:

AuthService
ReportService
W Visual Studio:

👉 kliknij:

✔ „Open Folder” albo „Open Project” (.sln jeśli masz)

POTEM:

👉 w terminalu:

dotnet restore

👉 a potem:

dotnet run

✔ backend się uruchomi
✔ zobaczysz np.:

Now listening on: http://localhost:5041
🟦 3. BAZA DANYCH (POSTGRESQL)

👉 ktoś musi:

mieć PostgreSQL
stworzyć bazę (np. CityProblems)
📁 w appsettings.json ustawić:
"ConnectionStrings": {
  "DefaultConnection": "Host=localhost;Database=CityProblems;Username=postgres;Password=haslo"
}
👉 potem:
dotnet ef database update

👉 to stworzy tabele

🟦 4. FRONTEND (React)

👉 wchodzimy do:

frontend
w terminalu:
npm install
potem:
npm run dev

✔ frontend odpali się np.:

http://localhost:5173
