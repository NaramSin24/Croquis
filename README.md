# Croquis

Croquis de accidentes de tráfico sobre mapa real (ortofoto o plano), con unidades, señales, marcas, cotas y exportación a PDF A4.

- Fondo: PNOA / IGN, Ortofoto ICV o plano IGN (servicios WMS públicos), o hoja en blanco con plantillas de vía.
- Funciona como app web (añadir a pantalla de inicio). Los croquis se guardan en el dispositivo.
- Los fondos cartográficos son © IGN / PNOA / Institut Cartogràfic Valencià; la atribución se imprime en el PDF.

## Buscador de calles
Autocompleta con el callejero del Ajuntament de València (lib/vias.js, sin conexión). Muestra la calle en el mapa, admite número de portal y cruce con otra calle. Geocodificación: Nominatim (OpenStreetMap).
