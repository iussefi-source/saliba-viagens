[README_CI.md](https://github.com/user-attachments/files/22156455/README_CI.md)
# SALIBA VIAGENS — Gerar .EXE automaticamente (GitHub Actions)

Este repositório já está pronto para gerar o **instalador do Windows (.exe)** na nuvem.

## Passos
1. Crie um repositório no GitHub (pode ser privado).
2. Envie **todos os arquivos** desta pasta para o repositório.
3. Vá na aba **Actions** e execute o workflow **Build Windows Installer** (ou faça um commit/push).
4. Quando o job terminar, entre nele e baixe em **Artifacts → SALIBA-VIAGENS-Installer** o arquivo `.exe`.

> O workflow usa Node 20, roda `npm install`, `npm run build`, e empacota com `electron-builder` para NSIS.
> O `.env.local` é preenchido com `DEMO_MODE=true` por padrão. Você pode ajustar depois, se quiser dados reais.
