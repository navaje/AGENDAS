# Agenda 2027 - versión carta, 2 páginas por hoja

`descargar_agenda_carta_2up.html`: abriéndolo en cualquier navegador (también descargándolo del repo y dando doble clic) descarga el PDF completo con un clic. Une las 10 partes de `pdf_parts/` y decodifica el base64 en tu equipo.

El PDF resultante (`agenda_2027_carta_2up.pdf`, 1.4 MB) tiene 49 hojas tamaño carta horizontal, con dos páginas de agenda lado a lado, en orden secuencial, para imprimir a doble cara y cortar.

Alternativa desde terminal:

```bash
for p in p00 p01 p02 p03 p04 p05 p06 p07 p08 p09; do
  curl -sL https://raw.githubusercontent.com/navaje/AGENDAS/main/2027/pdf_parts/$p.b64
done | base64 -d > agenda_2027_carta_2up.pdf
```
