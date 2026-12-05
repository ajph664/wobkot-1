# wobkot — pacote para GitHub Pages

Esta pasta está organizada para publicar o site pela raiz do repositório:
- `index.html` na raiz
- `src/` na raiz
- GitHub Pages: branch `main`, pasta `/(root)`

## Importante
Este pacote é apenas a estrutura de publicação. Os arquivos originais do projeto
(JavaScript e binários) não foram incluídos porque não estavam disponíveis como
arquivos nesta conversa. Para o host funcionar, copie os arquivos originais para
os caminhos correspondentes, sem renomear:

- `src/main.js`
- `src/kernel.js`
- `src/lapse.js`
- `src/misc.js`
- `src/thread.js`
- `src/userland.js`
- `src/worker.js`
- `src/ps4/afterglow.js`
- `src/ps4/impl.js`
- `src/ps4/payload.bin`
- `src/ps5/impl.js`
- `src/ps5/relapse.js`
- demais arquivos exigidos pelo README original do projeto.

Não publique este pacote esperando que o host esteja funcional antes de recolocar
os arquivos originais. O `payload.bin` não pode ser substituído por um arquivo vazio.
