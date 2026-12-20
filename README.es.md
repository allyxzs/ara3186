# 🔐 ARA 3186 · Verificador de Integridad por Hash

![ARA 3186](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Calcula el hash de texto o archivo localmente y compáralo. (Copia de seguridad y seguridad · ARA 31xx)

## Qué hace
Una herramienta interactiva de verdad (Verificador de integridad por hash), consejos de campo y notas. Interfaz completa en inglés, portugués y español, con preferencia de idioma guardada. Todo lo que escribes queda solo en tu navegador (localStorage); nada se envía a ningún sitio.

## Cómo usarlo
Abre `index.html` en cualquier navegador. Sin build, sin cuenta, sin servidor. Repositorio: https://github.com/allyxzs/ara3186

## Pruebas
`node tests/run.mjs`

## Límites honestos
Una utilidad local-first pequeña para uso personal, no una referencia profesional completa. Los datos viven solo en este navegador y desaparecen si se borran los datos del sitio — exporta lo importante. CI y GitHub Pages no se afirman como activos en este README; si `.github/workflows/` está presente, comprueba su estado en la pestaña Actions.

El hash se calcula en tu navegador; los archivos nunca se suben. Un hash igual muestra que el contenido no cambió desde el cálculo original.

MIT · ARA 31xx · Centro de la familia: https://github.com/allyxzs/ara3199
