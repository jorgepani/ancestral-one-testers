# Guía para testers — Ancestral One

Una sola página estática, sin dependencias externas, publicada con GitHub Pages:

**https://jorgepani.github.io/ancestral-one-testers/**

## Cómo se actualiza

La fuente de verdad es el monorepo, no este repositorio:

- `GUIA-TESTERS.md` — el texto, para editarlo cómodamente.
- `guia-testers.html` — la versión web, autónoma.

Cuando cambie la guía, se copia aquí y se sube:

```
cp ~/AncestralOne/guia-testers.html index.html
git commit -am "actualiza la guía"
git push
```

Pages republica solo en un minuto, **manteniendo la URL**.

## Por qué existe este repositorio

El dominio propio (`joinancestralone.com`) no tenía certificado SSL, y Chrome en
Android sube los enlaces `http://` a `https://` por su cuenta: los testers
acababan en la página por defecto del hosting. Pages da HTTPS válido de serie.

Cuando el SSL del dominio esté activo, la guía puede volver a servirse desde ahí
y este repositorio deja de hacer falta.

## `.nojekyll`

GitHub Pages pasa los sitios por Jekyll salvo que exista ese fichero. Aquí no
hay nada que procesar —es un HTML suelto— y saltárselo evita sorpresas.
