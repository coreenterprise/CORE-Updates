# CORE 3.1.1

Data: 2026-12-13

## Novidades e correções

# CORE V3 — versão 3.1.1

Correção de manutenção sobre a versão 3.1.0.

## Correção

- **Instalador:** o botão **Voltar** na etapa de escolha do destino da instalação não funcionava — ele mantinha o usuário na mesma tela. Agora ele retorna corretamente à tela de Termos de Uso, permitindo navegar normalmente entre as etapas.

## Demais alterações

Nenhuma. Todas as funcionalidades da versão 3.1.0 foram preservadas, incluindo o instalador visual preto/vermelho, a animação vetorial, a logo oficial, o progresso real de cópia, a desinstalação que preserva `%LocalAppData%\CORE`, o login Discord com PKCE, os perfis de jogos, a Central de Recuperação e o atualizador automático.

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 147 aprovados, 0 falhas.
- Navegação do instalador validada por automação: Boas-vindas → Termos → Destino → **Voltar** → Termos.

Atualização recomendada para todos os usuários da versão 3.1.0.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.1-win-x64.zip | 73146388 bytes | `2695a1522ff4456b3fe891804674162bca27d91d3aff7ccf5ece73020b769852` || CORE-Setup-3.1.1.exe | 216829401 bytes | `f83071ec1d3e8cc7195748feb8b44f88f663493997e0a19dbcdd3b9faf46b01b` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.