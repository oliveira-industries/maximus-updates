# MAXIMUS PARK — site, download e atualização

Jogo de terror 3D em primeira pessoa para Windows. Capítulo 1 — Otto e
Crock. Criador e diretor: Artur Oliveira — Oliveira Industries.

Esta pasta (`godot/repo/`) é o conteúdo pronto para o repositório
público **`oliveira-industries/maximus-updates`** (branch `main`), que
guarda três coisas:

- `index.html` — site de download (GitHub Pages), cartaz de parque
  gasto. O jogo em si é um programa nativo para Windows; a página é só
  a vitrine.
- `manifesto.json` + `atualizacao/v<versão>/parte-*.txt` — pacote da
  atualização automática que o jogo instalado baixa ao abrir
  (protocolo: `../build/updater_spec.md`).
- `personagens/`, `prints/`, `icone.png`, `favicon.*` — imagens do site.

## Publicar a v2.0.0 (ordem exata)

Pré-requisito: export Windows da Godot 3.6.1 em `godot/export/`
(`MaximusPark.exe` + `MaximusPark.pck`, "Embed Pck" desligado).

1. Gerar o instalador:
   `cd ~/workspace/maximus-park && python3 godot/build/make_installer.py`
   → `godot/build/MaximusPark-Instalador.exe`.
2. Gerar o pacote de atualização da mesma versão:
   `python3 godot/build/make_update.py --versao 2.0.0`
   → `godot/repo/manifesto.json` + `godot/repo/atualizacao/v2.0.0/`.
3. Copiar as prints reais do jogo Godot para `godot/repo/prints/`
   (nomes que o site já espera: `carregamento.png`, `instalador.png`,
   `menu.png`, `portao.png`, `carrossel.png`, `praca.png`; print que
   não existir é escondida sozinha pela página).
4. Enviar o conteúdo desta pasta (`godot/repo/`) para a raiz da branch
   `main` do `oliveira-industries/maximus-updates`. Não enviar
   `godot/export/`, `game.zip` nem os payloads do build.
5. No GitHub, **Settings → Pages**: *Deploy from a branch*, branch
   `main`, pasta `/ (root)`. Site em
   `https://oliveira-industries.github.io/maximus-updates/`.
6. Criar a release `v2.0.0` no mesmo repo anexando o
   `MaximusPark-Instalador.exe`. O botão de baixar do site aponta para
   `https://github.com/oliveira-industries/maximus-updates/releases/latest`;
   para trocar, edite `LINK_DOWNLOAD` no topo do `index.html`.
7. Conferir no navegador: site abre, botão baixa o instalador da
   release, e
   `https://raw.githubusercontent.com/oliveira-industries/maximus-updates/main/manifesto.json`
   responde com a versão publicada.

## Lançar uma atualização depois (2.0.1, 2.1.0...)

Quem já instalou **não baixa instalador de novo**: o jogo lê o
manifesto ao abrir, baixa as partes do `.pck` novo, confere o SHA-256,
guarda backup do pacote anterior e aplica na reabertura. Offline ou
qualquer falha: abre normal na versão atual.

1. Subir `VERSAO` em `godot/scripts/atualizador.gd` para a versão nova
   e exportar de novo para `godot/export/`.
2. `python3 godot/build/make_update.py --versao 2.0.1 --notas "O que mudou;Outra mudança"`
   (ele apaga a pasta `atualizacao/v<anterior>/` local; o commit leva a
   remoção junto).
3. Commitar `manifesto.json` + `atualizacao/` na `main`. Pronto: na
   próxima abertura, quem tem o jogo recebe a atualização.
4. Instalador novo só se o `MaximusPark.exe` mudar (Godot nova,
   ícone, suporte): gerar com `make_installer.py`, publicar release
   nova e, se a versão do `.pck` exigir o exe novo, gerar o pacote com
   `--requer-instalador` (o jogo avisa e aponta para a release em vez
   de baixar as partes).

## Aviso do Windows

O instalador não tem assinatura digital paga, então o SmartScreen pode
mostrar “O Windows protegeu o computador”. Para instalar, clique em
“Mais informações” e depois em “Executar assim mesmo”. O aviso também
está no site e na tela do instalador.
