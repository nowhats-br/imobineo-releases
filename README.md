# ImobiNeo Desktop Releases

Canal publico de instaladores e atualizacoes automaticas do **ImobiNeo Desktop**.

- Feed consultado pelo aplicativo:
  `https://github.com/nowhats-br/imobineo-releases/releases/latest/download/latest.yml`
- O servidor `https://imobineo.com.br/api/desktop/updates/*` redireciona para este
  canal quando o painel nao tem arquivos enviados manualmente.

## Como publicar uma nova versao

1. `cd desktop` e suba a `version` em `package.json`.
2. Gere os artefatos: `pnpm dist:win`.
3. Crie um release com tag `vX.Y.Z` marcado como **latest** e anexe:
   - `latest.yml`
   - `ImobiNeo-Setup-X.Y.Z.exe`
   - `ImobiNeo-Setup-X.Y.Z.exe.blockmap`
4. Os clientes verificam na abertura ou pelo menu do tray
   ("Verificar Atualizacoes").

Nao edite os arquivos de um release ja publicado: publique sempre uma versao nova.
