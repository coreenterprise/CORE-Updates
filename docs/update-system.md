# Sistema de atualizações do CORE

O manifesto `manifest.json` é a fonte da verdade. O CORE compara `version` com a versão
do assembly instalado usando comparação semver-like. `assets` lista os arquivos publicados
com URL, SHA-256, tamanho e tipo (`package` ou `installer`).

Estados exibidos: atualizado, nova versão disponível e servidor indisponível. Falta de conexão
nunca bloqueia o uso do aplicativo. O download é cancelável e validado por SHA-256 antes da instalação.

Publicação: `scripts\release\Prepare-Release.ps1` prepara e valida; `Publish-Release.ps1`
publica somente com `-ConfirmPublish` e um token em variável de ambiente.
