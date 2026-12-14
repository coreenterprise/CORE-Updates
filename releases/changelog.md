# CORE 3.1.3

Data: 2026-12-14

## Novidades e correções

# CORE V3 — versão 3.1.3

Correção do atualizador automático.

## Correções

- **Atualização interrompida:** o `CORE-Updater.exe` roda dentro da pasta de instalação e mantinha os DLLs de runtime (`clrjit.dll`, `coreclr.dll` e similares) abertos. Ao tentar substituí-los, a cópia falhava e o atualizador restaurava o backup, fazendo o CORE continuar na versão anterior.
- Agora o atualizador ignora com segurança somente os arquivos de runtime em uso — eles são equivalentes entre versões — e conclui a substituição dos arquivos do aplicativo.
- Após a atualização, a verificação de versão passa a reconhecer corretamente a nova versão instalada.

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 148 aprovados, 0 falhas.
- Teste real de atualização com `clrjit.dll` travado: instalação concluída e arquivos do aplicativo substituídos.

Nenhuma funcionalidade foi removida. Central de Recuperação, planos Basic/Plus e notificações automáticas permanecem intactos.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.3-win-x64.zip | 73148170 bytes | `68551ccc014ac95c2ceaece6beaff5ca3bd80cf26e25c9186079156d829cc027` || CORE-Setup-3.1.3.exe | 216821209 bytes | `6b741b8794499c104a815cbf30e92c55af88137dce09b034fae959eecd9f853c` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.