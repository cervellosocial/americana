# Final Point · Resultados Americana Individual

Aplicación estática para registrar los resultados de los tres grupos y calcular las clasificaciones automáticamente.

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub.
2. Sube `index.html` a la raíz del repositorio.
3. En **Settings → Pages**, selecciona **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
5. Abre la URL de GitHub Pages que te proporcione GitHub.

Los resultados se guardan en el almacenamiento local del navegador. Usa **Exportar resultados** para guardar una copia JSON y **Importar resultados** para recuperarla en otro dispositivo.

## Criterios
Puntos por partido: victoria = 3; derrota 1-2 = 2; derrota 0-2 = 1.
Desempate: enfrentamiento directo entre dos jugadores empatados; partidos ganados; diferencia de tie-breaks; tie-breaks ganados; menor número de puntos perdidos en todos los tie-breaks de la liga; sorteo.

## Puntos de los tie-breaks
Tras elegir el resultado de un partido aparecen los campos de cada tie-break (2 si el resultado es 2-0, 3 si es 2-1) para introducir los puntos de cada jugador. La columna **Pts perd.** suma los puntos que han ganado los rivales. Solo se usa como desempate si ambos jugadores tienen completos los puntos de todos sus tie-breaks (un asterisco indica datos pendientes). El JSON exportado incluye ahora también estos puntos.
