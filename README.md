# NewGamE Manager — versão web / app Android

`web/` é uma versão leve, **só pra consulta + presença diária**, pra usar no
celular. É uma página web única (HTML + JS, sem build) que fala direto com o
Supabase (mesma chave publishable que o `.exe`), já preparada como **PWA** —
então dá pra "instalar" no Android sem precisar de loja, OU empacotar como
`.apk` de verdade (instruções abaixo).

## Arquivos
- `index.html` — o app inteiro (login, ranking, feed, perfil, presença diária).
- `manifest.json` + `sw.js` + `icons/` — o que torna isso uma PWA instalável.

## O que o app faz
- **Login** com o mesmo nickname/senha do programa (verifica o bcrypt no
  navegador — mesmo modelo do app desktop).
- **🏆 Ranking** (top 100, cargo + pontos).
- **📰 Feed** (últimos 40 eventos).
- **👤 Perfil** (nick, cargo, pontos, posição no ranking, bio).
- **📅 Presença diária** — botão que chama o RPC `rpc_daily_claim` do servidor
  (a lógica de streak/pontos é toda do banco).
- "Lembrar de mim" (sessão no `localStorage`).

Loja, cosméticos, trades, leilões, apostas, quests, eventos da semana, painel
admin etc. continuam só no programa do PC.

## Passo 1 — hospedar (precisa pra QUALQUER opção)
A página tem que ser servida por HTTPS (`file://` não funciona direito por causa
de CORS e do service worker). Opções gratuitas:
- **GitHub Pages** — suba o conteúdo de `web/` num repositório, ative Pages →
  vira `https://SEU_USER.github.io/REPO/`.
- **Netlify Drop** — https://app.netlify.com/drop → arraste a pasta `web/` →
  ganha uma URL `https://algo.netlify.app`.
- **Cloudflare Pages** — parecido, também free.

Já dá pra usar assim: abre o link no Chrome do Android → menu ⋮ → **"Instalar
app" / "Adicionar à tela inicial"** → fica com ícone próprio, abre em tela cheia.
Tecnicamente é uma PWA, não um `.apk`, mas pro usuário final é igual a um app.

## Passo 2 — gerar um `.apk` de verdade

### Opção A — PWABuilder (mais fácil, sem instalar nada)
1. Hospede o `web/` (passo 1) e pegue a URL.
2. Vá em **https://www.pwabuilder.com**, cole a URL, clique em analisar.
3. Aba **Android** → "Generate Package" → baixa um `.zip` com o `.apk` (e o
   `.aab` pra Play Store, se um dia quiser publicar) já assinado.
4. Manda o `.apk` pra galera instalar (precisa permitir "fontes desconhecidas"
   no Android).
> Ele gera um TWA (Trusted Web Activity): é o Chrome rodando o site em tela
> cheia dentro de um app. Funciona offline pro "shell" graças ao `sw.js`.

### Opção B — Capacitor (local, controle total — precisa de ferramentas)
Requer **Node.js**, **JDK 17+** e **Android Studio** (com o Android SDK). Numa
pasta nova, ao lado de `web/`:
```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "NewGamE Manager" "com.newgame.manager" --web-dir "../web"
npx cap add android
npx cap sync
npx cap open android        # abre o Android Studio
# no Android Studio: Build > Build APK(s)  →  app/build/outputs/apk/debug/app-debug.apk
```
(ou, sem abrir a IDE: `cd android && ./gradlew assembleDebug`)

> ⚠ Nota: nesta máquina de desenvolvimento NÃO tem o Android SDK instalado e o
> Java é o 8 (Capacitor/Gradle moderno quer JDK 17+), então o `.apk` não foi
> gerado aqui — é preciso rodar isso numa máquina com Android Studio. Por isso o
> mais rápido é a Opção A (PWABuilder), que faz tudo na nuvem.

## "Mas eu queria um app nativo de verdade"
As opções acima (PWA / TWA / Capacitor) entregam um `.apk` instalável, mas a
interface por dentro é a página web. Um app **nativo de verdade** (UI mobile
caprichada, Play Store, push notification) seria reescrever o front-end inteiro
em Flutter ou React Native (o backend Supabase se reaproveita 100%). Isso é um
projeto à parte, de várias semanas — não dá pra "converter" o programa atual.

## Segurança
URL + chave publishable ficam no HTML, exatamente como já ficam dentro do `.exe`.
O RLS está desligado de propósito (decisão do projeto). Nada que já não esteja
exposto. Pra endurecer: ligar RLS + migrar pra Supabase Auth (valeria pro
desktop e pro mobile juntos).
