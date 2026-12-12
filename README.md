# Hangman — el ahorcado

Juego del ahorcado en el navegador, en español e inglés.

## Funcionalidades

- Palabras en español o en inglés, con cambio de idioma en cualquier momento.
- Teclado en pantalla y teclado físico.
- Se pierde a los 6 errores; `Enter` empieza otra partida.
- Puntaje de la partida y puntaje máximo.

## Stack

React 18 · TypeScript · Vite · CSS Modules

## Cómo ejecutarlo

```bash
pnpm install
pnpm dev         # servidor de desarrollo
pnpm build       # comprueba tipos y genera dist/
```

## Estructura

```
src/
├── components/         # tablero, teclado, dibujo, palabra, idioma y mensajes
├── styles/             # CSS Modules
├── wordList.json       # palabras en inglés
└── palabrasLista.json  # palabras en español
```
