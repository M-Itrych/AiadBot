# AIAD Discord Bot

Bot Discord dla wydziału AIAD umożliwiający tworzenie raportów, wystawianie kar i rejestrowanie kontroli.

## 🚀 Funkcje

- `/raport` - Tworzenie raportów (automatyczne numerowanie, zdjęcia, thread)
- `/wystaw_kare` - Wystawianie kar funkcjonariuszom (tiery, dowody, thread)
- `/kontrola` - Rejestrowanie kontroli (kto, komu, kiedy, thread)
- `/config` - Konfiguracja kanałów (tylko dla administratorów)

## 📋 Wymagania

- Node.js 18+
- Bot Discord z [Discord Developer Portal](https://discord.com/developers/applications)

## ⚙️ Instalacja

### 1. Sklonuj lub skopiuj pliki

```bash
cd d:\AIAD
```

### 2. Zainstaluj zależności

```bash
npm install
```

### 3. Skonfiguruj zmienne środowiskowe

Skopiuj `.env.example` do `.env` i uzupełnij:

```bash
copy .env.example .env
```

Uzupełnij wartości:
- `DISCORD_TOKEN` - Token bota z Developer Portal
- `CLIENT_ID` - ID aplikacji (Application ID)
- `GUILD_ID` - ID serwera Discord (dla testów)

### 4. Zarejestruj komendy

```bash
npm run deploy
```

### 5. Uruchom bota

```bash
npm start
```

## 🔧 Konfiguracja kanałów

Po uruchomieniu bota, administrator musi skonfigurować kanały używając `/config`:

```
/config raport kanal:#raporty
/config kary kanal:#kary
/config kontrole kanal:#kontrole
/config pokaz
```

## 🔐 Uprawnienia bota

Bot wymaga następujących uprawnień:
- Send Messages
- Create Public Threads
- Send Messages in Threads
- Embed Links
- Attach Files
- Read Message History
- Add Reactions

## 📁 Struktura plików

```
d:\AIAD\
├── package.json
├── .env                  # Twój plik konfiguracyjny (utwórz z .env.example)
├── .env.example
├── .gitignore
├── README.md
├── index.js              # Główny plik bota
├── deploy-commands.js    # Skrypt rejestracji komend
├── config.json           # Konfiguracja kanałów (generowana automatycznie)
├── counters.json         # Liczniki raportów/kar/kontroli
└── commands/
    ├── config.js
    ├── raport.js
    ├── wystaw-kare.js
    └── kontrola.js
```

## 📝 Licencja

ISC
