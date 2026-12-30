# 𝐍𝐄𝐗𝐔𝐒𝐗 — Painel APO flutuante (hospedagem GitHub)

Esta pasta contém o arquivo único `index.html` do painel APO flutuante do app 𝐍𝐄𝐗𝐔𝐒𝐗.
O aplicativo carrega esse HTML numa janela de sobreposição (arrastável, com botão de
minimizar e fechar) e conversa com o app por uma ponte JavaScript (`ApoHost`).

## Como hospedar (sem refazer o APK)

1. Crie um repositório **público** no GitHub (ex.: `nexus-apo`).
2. Envie `index.html` para a raiz do repositório (branch `main`).
3. Ative o **GitHub Pages** em Settings → Pages → Source: `Deploy from a branch` →
   Branch: `main` / `/ (root)`.
4. A URL do painel fica `https://SEU_USUARIO.github.io/nexus-apo/`
   (ou `https://SEU_USUARIO.github.io/nexus-apo/index.html`).
5. No app: abra o painel (`+` da sala ou bolinha → `⚔ Painel APO flutuante`),
   vá na aba `⚙`, cole a URL no campo e toque em **SALVAR E CARREGAR**.

Também funciona com URL “raw” do GitHub
(`https://raw.githubusercontent.com/SEU_USUARIO/nexus-apo/main/index.html`) —
o app intercepta esse domínio e força o tipo `text/html` — e com o espelho
jsDelivr (`https://cdn.jsdelivr.net/gh/SEU_USUARIO/nexus-apo@main/index.html`).

Se a URL falhar (offline/404), o app cai automaticamente no HTML local embutido
no APK (`assets/apo_panel.html`, cópia idêntica a este arquivo).

## Atualizar o painel depois

Edite `index.html` no GitHub (ou envie uma nova versão). No app, a janela recarrega
ao abrir; na aba `⚙` use **RECARREGAR**. Nada de reconstruir o APK.

## O que o painel controla (painel do membro)

- **VOZ**: presets (20 efeitos), perfis 1/2/3, ganho, motor, mudo, monitor,
  anti-abafa, modos especiais (Supremo/Ultra/Inferno/Bizarra/Krost/Fantasma/IA Mestre…).
- **MÚSICA**: tocar/pausar, próxima/anterior, parar, volume, repetir, automática,
  música na call, playlist (tocar/remover/adicionar).
- **TEMA**: Tema MC, interface natal, Discord, convite.
- **SALA**: mic, alto-falante, parar compartilhamento, copiar ID, sair; dono:
  trancar assentos, silenciar/liberar todos, aviso fixo, quantidade de assentos.
- **⚙**: URL do GitHub, recarregar, usar HTML local, tamanho da janela.

A página continua funcionando como demonstração visual se aberta direto no
navegador (sem a ponte, usa um estado simulado).
