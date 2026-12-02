# 🏋️ FTraining

Es una app para anotar lo que entrenás en el gym, pero con un toque de competencia: cada kilo que levantás suma, vas subiendo de rango y te podés comparar con tus amigos y con la gente de tu gimnasio.

👉 **Probala acá:** https://app-entrenamiento-iota.vercel.app (se puede instalar en el celu como una app)

## ¿Qué se puede hacer?

- **Armar tus rutinas** con una biblioteca de ejercicios y editarlas cuando quieras.
- **Registrar el entreno en vivo**: vas cargando series, peso y repes mientras entrenás. Si se te cierra la app, el borrador se recupera solo.
- **Ver tu progreso**: récords personales, 1RM estimado, sesiones hechas y kilos totales.
- **Subir de rango**: según los kilos que vas acumulando pasás por Hierro 🛡️, Bronce 🥉, Plata 🥈, Oro 🥇, Platino, Diamante y Elite.
- **Rankings** con filtros, por ejemplo para ver quién mueve más volumen en tu gimnasio.
- **Comunidad**: seguís a otros atletas, ves sus perfiles y lo que van entrenando.
- **Perfil** con foto, bio, gimnasio e Instagram.

Al registrarte hay un onboarding corto donde cargás tu peso, tus datos y el gimnasio donde entrenás.

## ¿Con qué está hecho?

- **React + Vite**, con **Tailwind** para los estilos y **Framer Motion** para las animaciones
- **Supabase** para el login (mail o Google) y la base de datos
- **Zustand** para manejar el estado
- **PWA**, así se instala en el celu
- Deploy en **Vercel**

## Correrla en tu compu

```bash
npm install
npm run dev
```

Necesitás un archivo `.env` con los datos de tu proyecto de Supabase:

```
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```
