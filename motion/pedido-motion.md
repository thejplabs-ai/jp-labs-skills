# Pedido pronto: vídeo do teu produto com o Claude Code

Do vídeo "Quanto um editor cobraria pra fazer o vídeo do teu produto assim?" (JP Labs).
Troca o que está entre colchetes e cola no Claude Code, um bloco por vez.

## 1. Abre o Claude Code numa pasta nova

```
mkdir video-produto && cd video-produto
claude
```

## 2. Descreve a cena como um diretor

```
Cria um vídeo de 8 segundos do meu produto, [nome do produto], da [nome da loja].
Tipografia cinética: o nome entra letra por letra, com peso.
Transição suave entre as cenas.
O [produto] em 3D, girando devagar no centro.
A câmera chega perto no fim e para no nome da loja.
Cores da marca: [cor principal] e [cor de apoio], fundo [claro ou escuro].
Faz tudo num arquivo HTML.
```

## 3. Cada quadro como uma conta do tempo

```
Escreve cada elemento como uma função do número do quadro: window.render(quadro) desenha
o quadro inteiro, e window.TOTAL diz quantos quadros o vídeo tem. Nada de relógio, nada de
aleatório sem semente, nada de animação CSS que roda sozinha. O mesmo quadro tem que sair
igual toda vez.
```

## 4. O render

```
Renderiza em MP4 a 60 quadros por segundo: abre o HTML num navegador sem tela (Playwright),
chama render(quadro) pra cada quadro, fotografa e junta tudo com o ffmpeg. Instala o que faltar.
```

## 5. Ajusta falando

```
Deixa a transição mais suave.
Troca a cor pra [cor].
Desacelera o trecho do nome.
Faz o final emendar no começo.
```

## Bônus: a versão vertical

```
Agora a versão 1080x1920 pro Reels. Não corta do meio: recompõe cada cena pra tela em pé,
com texto maior e nada importante nos 250px de cima nem nos 400px de baixo.
```
