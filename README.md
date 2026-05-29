# Tigo-ConectaKA



# 🎮 Game Survey Campus — Guía Completa

## Requisitos previos
- Node.js 18+
- npm 9+
- Cuenta en [Supabase](https://supabase.com) (gratis)
- Cuenta en [Firebase](https://firebase.google.com) (gratis)
- Cuenta en [RAWG API](https://rawg.io/apidocs) (gratis)

---

## PASO 1 — Instalar Ionic CLI y Capacitor

```bash
npm install -g @ionic/cli
npm install -g @capacitor/cli
```

---

## PASO 2 — Crear el proyecto Ionic

```bash
ionic start game-survey-campus blank --type=angular --capacitor
cd game-survey-campus
```

---

## PASO 3 — Instalar dependencias

```bash
npm install @supabase/supabase-js
npm install @capacitor/geolocation @capacitor/camera
npm install qrcode
npm install @ionic/pwa-elements
npx cap sync
```

---

## PASO 4 — Configurar Supabase

1. Ve a https://supabase.com → New Project
2. Anota tu `Project URL` y `anon key`
3. Ve a **SQL Editor** y ejecuta este SQL:

```sql
-- Tabla de encuestas
create table surveys (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id),
  alias text not null,
  age_range text,
  role text,
  favorite_game text not null,
  platform text,
  genre text,
  comment text,
  latitude float8,
  longitude float8,
  campus_location text,
  photo_url text,
  created_at timestamptz default now()
);

-- Permitir lectura pública del tablero
alter table surveys enable row level security;

create policy "Usuarios ven sus propias encuestas"
  on surveys for select using (auth.uid() = user_id);

create policy "Usuarios insertan sus propias encuestas"
  on surveys for insert with check (auth.uid() = user_id);

-- Política para tablero público (solo lectura, sin datos sensibles)
create policy "Lectura pública para dashboard"
  on surveys for select using (true);
```

4. En **Storage** → New bucket → `survey-photos` → Public

---

## PASO 5 — Copiar los archivos de código

Copia todos los archivos de las carpetas `src/` de este proyecto a tu proyecto Ionic.

Actualiza `src/environments/environment.ts` con tus credenciales reales.

---

## PASO 6 — Generar páginas

```bash
ionic generate page pages/login
ionic generate page pages/register
ionic generate page pages/home
ionic generate page pages/survey
ionic generate page pages/survey-detail
ionic generate page pages/invite
ionic generate service services/supabase
ionic generate service services/game-api
ionic generate guard guards/auth
```

---

## PASO 7 — Configurar permisos en Android

En `android/app/src/main/AndroidManifest.xml` agrega:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

---

## PASO 8 — Agregar Android y construir

```bash
npx cap add android
ionic build
npx cap copy
npx cap open android
```

En Android Studio: Build → Generate Signed APK

---

## PASO 9 — Desplegar tablero en Firebase

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# Selecciona carpeta: dashboard
firebase deploy
```

---

## PASO 10 — Generar QR de descarga

Sube tu APK a GitHub Releases y usa la URL en la página de invitación.

---

## Estructura del proyecto

```
src/
├── app/
│   ├── pages/
│   │   ├── login/          # Inicio de sesión
│   │   ├── register/       # Registro de cuenta
│   │   ├── home/           # Feed de encuestas
│   │   ├── survey/         # Formulario nueva encuesta
│   │   ├── survey-detail/  # Detalle de una encuesta
│   │   └── invite/         # Pantalla de invitación + QR
│   ├── services/
│   │   ├── supabase.service.ts   # Auth + DB + Storage
│   │   └── game-api.service.ts   # RAWG API
│   └── guards/
│       └── auth.guard.ts         # Protección de rutas
├── environments/
│   └── environment.ts            # ← PON TUS CREDENCIALES AQUÍ
dashboard/
└── index.html                    # Tablero Firebase Hosting
```
