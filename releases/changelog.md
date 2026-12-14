# CORE 3.1.2

Data: 2026-12-14

## Novidades e correções

# CORE V3 — versão 3.1.2

Correção de estabilidade sobre a versão 3.1.1.

## Correções

- **Travamentos do CORE:** otimizações que varriam processos, liam `MainModule`, calculavam hashes ou gravavam relatórios passaram a executar fora da thread de interface. O CORE continua respondendo durante a execução.
- **Comandos sem fim:** `winget`, `sfc`, `DISM`, `chkdsk`, `defrag`, `net`, `sc`, `bcdedit` e operações com prompt de elevação agora têm limite de tempo. Ao exceder, o processo é encerrado e uma falha clara é exibida.

## Melhorias

- Botão **Cancelar** disponível durante a execução de uma otimização, com tokens de cancelamento repassados aos comandos quando seguro.
- Limites de tempo por tipo de operação: 2 minutos para comandos comuns, 5 minutos para `winget` e 15 minutos para verificações longas do sistema.
- Uso de execução assíncrona sem alterar o objetivo, o risco ou a reversibilidade de nenhuma otimização.

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 148 aprovados, 0 falhas.
- Teste real de timeout: comando longo encerrado em menos de 5 segundos com mensagem de falha.

Nenhuma funcionalidade foi removida; Central de Recuperação, planos Basic/Plus e atualizador automático permanecem intactos.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.2-win-x64.zip | 73147370 bytes | `a3ece8dbada14f3573ee72bc9d0d9be94cc389e4938ef43f4f2943b587e0fd9c` || CORE-Setup-3.1.2.exe | 216829401 bytes | `7d8f9e8ec2e3a12808e0f48ba1943e058865d08e25b4cf4ccbc961ea64737668` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.