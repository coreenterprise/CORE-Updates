# CORE 3.1.1

Data: 2026-12-14

## Novidades e correções

# CORE V3 — versão 3.1.1

Atualização de manutenção sobre a versão 3.1.0.

## Correções

- **Instalador:** o botão **Voltar** na etapa de escolha do destino não funcionava e mantinha o usuário na mesma tela. Agora retorna corretamente aos Termos de Uso.
- **Travamentos do CORE:** otimizações que varriam processos, liam `MainModule`, calculavam hashes ou gravavam relatórios passaram a executar fora da thread de interface, eliminando a perda de resposta durante a execução.
- **Comandos sem fim:** `winget`, `sfc`, `DISM`, `chkdsk`, `defrag`, `net`, `sc`, `bcdedit` e comandos com prompt de elevação agora têm limite de tempo. Se excederem, o processo é encerrado e uma falha clara é exibida, sem deixar o CORE preso.

## Melhorias

- Botão **Cancelar** disponível durante a execução de uma otimização, com tokens de cancelamento repassados aos comandos quando seguro.
- Interface permanece responsiva desde o início até o fim de qualquer otimização.
- Limites de tempo distintos por tipo de operação: 2 minutos para comandos comuns, 5 para `winget` e 15 para verificações longas do sistema.
- Nenhuma otimização foi removida e o comportamento de cada uma foi preservado.

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 148 aprovados, 0 falhas.
- Teste real de timeout: comando longo encerrado em menos de 5 segundos com mensagem de falha.
- Navegação do instalador validada por automação: Boas-vindas → Termos → Destino → **Voltar** → Termos.

Atualização recomendada para todos os usuários da versão 3.1.0.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.1-win-x64.zip | 73147342 bytes | `a82a3255ab5b7cdeb48c3b5f35ac80867e75f3cea18f038a6e57efab4ce179b1` || CORE-Setup-3.1.1.exe | 216825305 bytes | `b1e5145f14734c8f375ea3945f899fb326560ceb4f8805b8c93ef757a334ff7b` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.