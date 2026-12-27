# FlexBeat Pro

Entrenador rítmico de flexiones para iPhone. React 19 + TypeScript + Vite + Tailwind CSS 4. Ligero, instalable y diseñado para entrenar siguiendo los carriles en perspectiva.

## Ejecutar
Requiere Node.js 22.12+.

```bash
npm install
npm run dev
```

Para validar la versión de producción: `npm run build`; para verla localmente: `npm run preview`.

## Publicar en GitHub Pages
1. Crea un repositorio GitHub y sube todos los archivos a la rama `main`.
2. En **Settings → Pages**, selecciona **GitHub Actions** como fuente.
3. El workflow `.github/workflows/deploy.yml` compila y publica automáticamente en cada push a `main`.
4. La dirección será `https://USUARIO.github.io/NOMBRE-REPO/`. Vite usa base relativa, por lo que también funciona en repositorios con subruta.

## Instalar en iPhone (Safari)
1. Abre la URL publicada en Safari y espera la primera carga completa.
2. Pulsa **Compartir → Añadir a pantalla de inicio** y confirma.
3. Abre FlexBeat desde el icono. La app almacena recursos estáticos para uso offline tras la primera visita.

## Uso
- Selecciona modo, repeticiones y BPM; toca **Empezar**.
- El audio se desbloquea con ese toque inicial (restricción de iOS).
- Sigue las etiquetas que avanzan por los carriles y la zona de hit.
- Registra reps manualmente con +1 o activa manos libres.
- El historial, el récord y preferencias se guardan en localStorage del dispositivo.
- El modo plio requiere confirmar preparación y condiciones seguras.

## Diseño para entrenar en el suelo
Pantalla completa, safe areas, controles táctiles grandes, alto contraste y textos amplios. Coloca el móvil estable, en vertical y fuera de la zona de impacto; usa el sonido para evitar levantar la cabeza. Vibración depende del soporte y de los permisos/limitaciones del navegador.

## Seguridad
Calienta antes. Usa superficie estable y antideslizante; no entrenes con dolor articular. En pliométricas, aterriza suave con codos flexionados. Detén la sesión ante dolor, mareo o malestar.
