# CORE 3.1.5

Data: 2026-12-14

## Novidades e correções

# CORE V3 — versão 3.1.5

Correção definitiva da atualização automática.

## Correções

- O atualizador também mantinha `CORE-Updater.dll` aberto dentro da pasta de instalação. Esse arquivo passou a ser ignorado com segurança durante a substituição, junto com os DLLs de runtime.
- A falha que fazia o atualizador restaurar o backup e deixar o CORE na versão anterior foi eliminada.
- Rodapé da interface: o texto fixo `v3` foi substituído pela versão real instalada (por exemplo, `v3.1.5`).

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 148 aprovados, 0 falhas.
- Teste real com `clrjit.dll` e `CORE-Updater.dll` travados: atualização concluída e arquivos do aplicativo substituídos.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.5-win-x64.zip | 73148185 bytes | `c01707c65c38e0560e413110a3fde8cee63cd793add6484be4fa542b337b11c3` || CORE-Setup-3.1.5.exe | 216829401 bytes | `6edcdacd0d6bb1cf5b9705a0570bb8b5d938aa2dd062cb5c8b2fdc34c2ed316d` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.