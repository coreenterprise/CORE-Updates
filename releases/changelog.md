# CORE 3.1.4

Data: 2026-12-14

## Novidades e correções

# CORE V3 — versão 3.1.4

Correção do instalador em computadores com conta padrão.

## Correções

- O instalador agora solicita permissão de administrador ao ser aberto, evitando falhas silenciosas ao gravar em `Arquivos de Programas`.
- Quando a instalação interna falha, o erro exibido passa a incluir o código de saída e os detalhes do log, em vez de uma mensagem genérica.
- O log completo do instalador é salvo em `%LocalAppData%\CORE\installer-error.log` para diagnóstico.

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 148 aprovados, 0 falhas.
- Instalador gerado com manifesto de elevação e log ativado.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.4-win-x64.zip | 73148163 bytes | `2cd13d9887da6c3fe4709dafa56093e38997ac758ecfdc6e44b3c0ee302aa0bc` || CORE-Setup-3.1.4.exe | 216817113 bytes | `4bd4afdabd6b5bfe00014e2066d741f5a531369a45b4c6f095dcae2ccee2f1e3` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.