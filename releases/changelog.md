# CORE 3.1.0

Data: 2026-12-13

## Novidades e correções

# CORE V3 — versão 3.1.0 (primeira versão pública)

Primeira versão pública do CORE V3. Windows 10 e 11, x64, .NET 8 self-contained.
Foco: otimização do Windows com segurança, reversibilidade e baixo consumo de recursos.

## O que o CORE faz

- **Dashboard:** CPU, memória, rede e histórico com leitura real do sistema.
- **Otimizações:** catálogo com nível de risco explícito, confirmação, auditoria, verificação de estado e reversão quando possível.
- **Central de Recuperação:** desfazer alterações, gerenciar pontos de restauração e restaurar quarentena. Fica acessível dentro de Otimizações e também no menu lateral.
- **Limpeza inteligente:** prévia antes de agir; arquivos são movidos para quarentena com mapa de origem e podem ser devolvidos ao caminho exato. Esvaziar lixeira exige confirmação extra.
- **Hardware e Processos:** sensores, unidades e os processos que mais consomem memória; gerenciador de inicialização.
- **Segurança / Privacidade:** ações de telemetria, serviços e configurações do Windows com backup e auditoria.
- **Configurações:** aparência (preto/grafite com vermelho), efeitos, desempenho do próprio CORE (Essencial / Equilibrado / Dinâmico / Personalizado), monitor na barra de tarefas, idioma pt-BR/en-US e opção de fechar completamente o aplicativo.

## Recursos Plus

- **Debloat avançado** com prévia e remoção segura de apps pré-instalados.
- **Segundo Plano Inteligente** e **Modo Jogo Automático** com limites configuráveis.
- **Perfis de otimização para jogos:** GTA V, EA SPORTS FC 26, Roblox, Minecraft Java, Minecraft Bedrock, MTA:SA / GTA San Andreas e Free Fire. Perfis **Básico** e **Potato**; o Potato sempre pede confirmação.
- Jogos com anti-cheat nunca têm arquivos do jogo alterados; ações manuais são apenas exibidas, nunca simuladas.
- As otimizações só escrevem chaves/nós que **já existem**; detects jogos abertos e pede para fechá-los antes de editar configuração; faz backup com nome único e gravação atômica.

## Conta e planos

- Login pelo Discord com OAuth2 Authorization Code + **PKCE S256**, sem Client Secret, retorno em `http://127.0.0.1/callback`.
- Token criptografado com DPAPI do usuário, fora de `settings.json`.
- Plus é concedido somente após verificação do cargo no servidor oficial; a cada 10 minutos o cargo é revalidado e o Plus é removido automaticamente se o cargo deixar de existir.
- Sem internet ou com falha na API, o app continua em **Basic** sem apagar a conta. O login Google permanece desativado na interface.

## Atualizador

- Consulta ao manifesto público por HTTPS, comparação de versão, download com progresso e cancelamento.
- **Integridade verificada por SHA-256** antes de instalar; manifestos sem hash válido são bloqueados.
- Extração protegida contra *zip-slip*; `CORE-Updater.exe` substitui arquivos com o CORE fechado, mantém journal, backup e restauração se algo falhar.
- Corrigido o bug que comparava o hash do ZIP com o do executável e impedia toda atualização real.

## Instalador

- Instalador visual próprio do CORE, em preto e vermelho, com a logo oficial transparente e animação vetorial leve criada em código (sem imagens externas).
- Todas as etapas — abertura, termos, destino, progresso e conclusão — usam o mesmo tema, com contraste correto e rolagem funcional.
- O progresso reflete os **bytes realmente copiados**. O pacote Inno Setup roda em modo silencioso; a desinstalação preserva `%LocalAppData%\CORE` e remove as chaves de registro criadas.

## Qualidade e verificação

- Build Release da solução: 0 erros.
- Testes automatizados: **147 aprovados, 0 falhas**.
- Instalador testado por instalação e desinstalação silenciosas no Windows 11.
- Correções de segurança: backup preservado mesmo em execução parcial, restauração em ordem inversa, serviços do Windows e Explorer sempre reiniciados após limpeza, confirmação extra para ações irreversíveis, três controles de interface corrigidos e vazamento de handlers eliminado.

## Limitações conhecidas

- A execução no **Windows 10** não foi validada neste ambiente (disponível apenas Windows 11); o alvo de build é `net8.0-windows` e o instalador declara suporte a Windows 10/11.
- O instalador **não possui assinatura digital**; o Windows SmartScreen pode exibir aviso na primeira execução.
- Os perfis de jogos não foram aplicados em instalações reais de jogos neste ambiente; a validação foi de código e testes automatizados.
- IDs de servidor/cargo do Discord e a URL do manifesto são configurações públicas, não segredos; a publicação exige token apenas na máquina de desenvolvimento.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.0-win-x64.zip | 73146384 bytes | `91e44be8a641e1c285bffa96844b12d472e200ab79c151f2905630557ed9d631` || CORE-Setup-3.1.0.exe | 216829401 bytes | `aefe56d80fa50a7200d078baf17f86a181e3f62c55447fabd603d4052583b754` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.
