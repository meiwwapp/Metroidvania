# Penumbra: A Lanterna Perdida

Metroidvania 2D **original** (arte, personagens, mapa e historia proprios) feito em HTML5.
Roda em qualquer celular, inclusive aparelhos antigos de 32 bits.

## Jogar agora (sem instalar nada)
Abra `app/index.html` no navegador do celular (modo paisagem).
No Chrome: menu ⋮ > "Adicionar a tela inicial" para virar um app em tela cheia (PWA, funciona offline
quando o arquivo esta hospedado em https).

## Gerar o APK pelo proprio celular (gratis, sem PC)
1. Crie uma conta e um repositorio vazio no GitHub.
2. Envie o conteudo desta pasta (mantenha `.github`, `android` e `app`).
3. Aba **Actions** > **Gerar APK** > **Run workflow**.
4. Quando terminar (uns 4-6 min), abra a execucao e baixe o arquivo **penumbra-apk** (zip com o .apk).
5. Extraia, abra o .apk e permita "instalar de fontes desconhecidas".

## Gerar o APK no PC
Abra a pasta `android/` no Android Studio e use Build > Build APK(s).
Antes, copie `app/index.html` para `android/app/src/main/assets/index.html` se voce editar o jogo.

## Sobre 32 bits e desempenho
- O APK nao tem codigo nativo: e so Java + WebView + HTML, entao nao depende de arquitetura
  (funciona em armeabi-v7a/32 bits e em 64 bits). Minimo: Android 5.0.
- Resolucao interna 384x224 (pixel art), salas pre-renderizadas em cache, sem alocacoes no laco do jogo,
  passo fixo de 60 Hz e modo de qualidade Automatica/Alta/Econômica (desliga a iluminacao se o FPS cair).
- Tamanho final: poucas centenas de KB.

## Controles
Toque: setas, ⤒ pular, ⚔ atacar (segure ▲ para golpe para cima), ⚡ avancar, ▲ perto da chama = descansar/salvar.
Teclado: setas/WASD, Z pular, X atacar, C avancar, M mapa, P pausa.

## Editar o mundo
As salas ficam em `ROOMDEF` dentro de `app/index.html` (grade 24x14, retangulos de tiles). Adicione salas novas
com a chave "x,y" e abra uma passagem nas bordas alinhadas.
