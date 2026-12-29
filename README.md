# Astemix — Meus jogos

Site perfil do Astemix: perfil, bio e lista de jogos com botão **Baixar** direto (o APK baixa do próprio site, sem ir para o GitHub).

## Jogos

- **Apocalypse Craft** — versão 1.4.0 (Android). Botão Baixar baixa `Apocalypse_Craft.apk` deste repositório; também dá para jogar no navegador.
- **Fazenda Craft** — em breve (ainda sem APK).

## Como publicar (GitHub Pages)

1. Enviar estes arquivos para a branch `main` do repositório do site: `index.html`, `Apocalypse_Craft.apk`, `README.md` e `.nojekyll`.
2. No repositório: **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
3. O site fica em `https://<usuario>.github.io/<repositorio>/`.

## Como atualizar

- **Nova versão do jogo:** substituir `Apocalypse_Craft.apk` pelo APK novo e atualizar o número da versão no `index.html`.
- **Aviso de atualização no jogo:** continua no repositório `apocalypse-craft` (`version.json`), sem mudança.
- **Novo jogo:** copiar um bloco `<article class="jogo">` no `index.html`, trocar nome, descrição, versão e o arquivo do botão Baixar.
