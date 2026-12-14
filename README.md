# CORE-Updates

Repositório oficial de distribuição do CORE. Aqui ficam **somente** manifesto, notas,
documentação e pacotes compilados. Nenhum código-fonte do CORE é publicado neste repositório.

## Versão mais recente

- Versão: **3.1.2**
- Data: **2026-12-14**
- Manifesto: `manifest.json`
- Download: `releases/download/v3.1.2/CORE-3.1.2-win-x64.zip`
- SHA-256: `a3ece8dbada14f3573ee72bc9d0d9be94cc389e4938ef43f4f2943b587e0fd9c`

## Como funciona

1. O CORE consulta `manifest.json` por HTTPS ao abrir e quando o usuário clica em **Verificar atualizações**.
2. Se a versão do manifesto for maior, o aplicativo mostra a nova versão e as notas.
3. Em **Atualizar agora**, o CORE baixa o ZIP, valida o SHA-256 e extrai o pacote.
4. O `CORE-Updater.exe` substitui os arquivos com o CORE fechado, preserva `%LOCALAPPDATA%\CORE`
   e restaura um backup se a instalação falhar.

## Requisitos

Windows 10 ou 11, x64, .NET 8 (os pacotes são self-contained).

## Segurança

Somente URLs HTTPS e hashes SHA-256 são aceitos. Tokens do GitHub nunca são enviados ao aplicativo;
a autenticação existe apenas no ambiente de desenvolvimento, para publicação.