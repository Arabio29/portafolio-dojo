# Portafolio de Eliasib Cantor

Portafolio interactivo en negro y amarillo, con estilo de videojuego de pelea, letras japonesas y jiu-jitsu brasileño. Está en español e inglés.

## Qué tiene

- **Modo historia:** un recorrido 3D donde cada torii es un trabajo.
- **Somete al bug:** una pelea que se gana arreglando código de C#, EF Core, Blazor, Angular y SQL.
- **Corre al dojo:** un juego de saltar y rodar.
- **Open mat:** el camino de una petición por una API de ASP.NET Core, y la misma función en Angular y en Blazor.
- **Cinturón blanco:** quien visita la página gana cuatro grados jugando.

## Cómo abrirlo

No hay que instalar ni compilar nada. Abre `index.html` en el navegador, o sirve la carpeta:

```bash
npx serve .
```

## Cómo está hecho

HTML, CSS y JavaScript en `index.html`, con dos librerías en `lib/`:

- [Three.js](https://threejs.org) 0.149.0 para el recorrido 3D (MIT)
- [Matter.js](https://brm.io/matter-js/) 0.19.0 para la gravedad de los stickers (MIT)

Las tipografías vienen de Google Fonts. Con la opción de reducir movimiento activada, el recorrido 3D se muestra como una lista.
