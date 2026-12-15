# CORE 3.1.6

Data: 2026-12-15

## Novidades e correções

# CORE V3 — versão 3.1.6

Adição do link de compra do Core Plus.

## Novidades

- Botão **Comprar Core Plus** na aba Conta, dentro do card “Plano ativo”, mantendo o layout atual.
- Ao clicar, o navegador abre a autorização do Discord; após autorizar a conta, o fluxo existente do backend direciona ao Mercado Livre para a compra.
- O parâmetro `state` da autorização passa a ser gerado de forma aleatória e segura a cada clique, sem valor fixo ou vazio.

## Observação

Nenhuma alteração no login Discord, na verificação de cargos, no pagamento, no backend ou no redirecionamento existente para o Mercado Livre.

## Verificação

- Build Release: 0 erros.
- Testes automatizados: 148 aprovados, 0 falhas.

## Arquivos

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| CORE-3.1.6-win-x64.zip | 73148578 bytes | `ebeaf51f7ccb752351b3890ae584cbe11f1c9e0eb5b0635cc154c436bf5136c6` || CORE-Setup-3.1.6.exe | 216833497 bytes | `473770de3370fa43e37bc9a0ac4102b6c470557de4aeb1db7307f40a3bff3915` |

## Instalação

O próprio CORE verifica este repositório e instala a atualização. O pacote ZIP contém
Core.App.exe, CORE-Updater.exe e as bibliotecas necessárias. Configurações, contas e
dados locais em `%LOCALAPPDATA%\CORE` são preservados.