# 🔐 ARA 3186 · Verificador de Integridade por Hash

![ARA 3186](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Calcule o hash de texto ou arquivo localmente e compare. (Backup e segurança · ARA 31xx)

## O que faz
Uma ferramenta interativa de verdade (Verificador de integridade por hash), dicas de campo e notas. Interface completa em inglês, português e espanhol, com preferência de idioma salva. Tudo que você digita fica só no seu navegador (localStorage); nada é enviado a lugar algum.

## Como usar
Abra `index.html` em qualquer navegador. Sem build, sem conta, sem servidor. Repositório: https://github.com/allyxzs/ara3186

## Testes
`node tests/run.mjs`

## Limites honestos
Uma utilidade local-first pequena para uso pessoal, não uma referência profissional completa. Os dados vivem só neste navegador e somem se os dados do site forem apagados — exporte o que for importante. CI e GitHub Pages não são afirmados como ativos neste README; se `.github/workflows/` estiver presente, confira o estado na aba Actions.

O hash é calculado no seu navegador; arquivos nunca são enviados. Hash igual mostra que o conteúdo não mudou desde o cálculo original.

MIT · ARA 31xx · Hub da família: https://github.com/allyxzs/ara3199
