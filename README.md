# AV Downloader

TUI elegante para baixar vídeos e músicas na melhor qualidade, com fila de
downloads paralelos, progresso em tempo real, histórico e temas. Construído
com [Textual](https://textual.textualize.io/) + [yt-dlp](https://github.com/yt-dlp/yt-dlp).
Funciona no **Termux** (Android) e no **desktop** (Linux/macOS).

```
▄▀█ █░█ · █▀▄ █░░
█▀█ ░▀░ · █▄▀ █▄▄
vídeos & músicas · melhor qualidade sempre
```

## Recursos

- **Detecção automática de site** — YouTube, TikTok, Instagram, Twitter/X,
  Facebook, Twitch, Pinterest, Reddit, Vimeo, SoundCloud e qualquer outro site
  suportado pelo yt-dlp.
- **Fila com downloads paralelos** — vários downloads ao mesmo tempo, com
  barra de progresso, velocidade e ETA por item, ao vivo.
- **Playlists e canais** — cada item vira uma linha na fila, com pasta
  própria. Em links de vídeo dentro de playlist, você escolhe se quer só o
  vídeo ou a playlist inteira.
- **Sem Shorts junto** — ao baixar uma playlist ou um canal, os Shorts do
  YouTube ficam de fora (vídeo e áudio); eles só são baixados quando você
  cola o link do Short ou da aba `/shorts`. Desligável nas Configurações.
- **Sem lives junto** — transmissões ao vivo, agendadas e as gravações de
  lives encerradas também ficam de fora de playlists e canais; só entram
  quando você cola o link da live ou da aba `/streams`. Um filtro extra no
  download impede que uma transmissão no ar trave a fila.
- **Não baixa o que você já tem** — antes de montar a fila, o app lê a pasta
  de destino e pula o que já está lá (mostra "440 novos de 445"). Vale para
  arquivos baixados por versões anteriores e pelo script antigo.
- **Lotes com continuação** — a fila recebe no máximo um lote de itens por
  vez (500 por padrão, ajustável nas configurações). Se os primeiros já
  estiverem na pasta, o app avança para os seguintes do canal, e assim por
  diante — cole o link de novo depois para continuar de onde parou.
- **Qualidade sob controle** — melhor qualidade (vídeo+áudio mesclados) ou
  limite de 1080p/720p/480p/360p.
- **Conversão para MP3** — 128 a 320 kbps, com thumbnail e metadados
  incorporados.
- **Histórico persistente** — tudo que você já baixou, com data e tamanho.
- **Configurações persistentes** — pasta base, cookies, downloads
  simultâneos, qualidade do áudio.
- **Cookies** — suporte a `cookies.txt` (formato Netscape) para conteúdo
  que exige login, com validação do arquivo.
- **Atualização automática do yt-dlp** — ao iniciar, o app atualiza o yt-dlp
  em segundo plano (dentro da venv), mostrando o andamento na barra de
  status; desligável nas Configurações. Sites quebram extractors o tempo
  todo — manter o yt-dlp em dia é o que mais evita falha de download.
- **Temas** — o tema padrão `luna` segue a paleta dos meus programas
  (fundo `#0F0F0F` + azul `#019DEA`); alterne para tokyo-night, catppuccin,
  dracula, nord, gruvbox e outros com uma tecla.
- **Repete sozinho o que falhou** — falhas passageiras (rede, servidor,
  fragmento perdido) voltam para a fila automaticamente, até 3 tentativas,
  com pausas crescentes. O que não adianta repetir (vídeo de membros,
  privado, removido, bloqueado no país) para na primeira e mostra o motivo
  na própria fila.
- **Cancelar e repetir** — cancele itens da fila, repita um item (`r`) ou
  todos os erros de uma vez (`R`).

## Instalação

### Termux (Android)

```sh
pkg install python ffmpeg termux-api
termux-setup-storage
pip install -U yt-dlp textual
```

### Linux / macOS

A versão do Python do projeto está fixada em [`.python-version`](.python-version)
(3.13.14, via pyenv). Instale o ffmpeg pelo gerenciador de pacotes
(ex.: `pacman -S ffmpeg` / `apt install ffmpeg`) e depois crie a venv do
projeto (pasta `venv`, na raiz):

```sh
python -m venv venv
venv/bin/python -m pip install -r requirements.txt
```

> **Nota:** em discos NTFS/exFAT os scripts `venv/bin/pip` e `activate` não
> recebem bit de execução — por isso os comandos acima usam sempre
> `venv/bin/python -m pip`, que funciona em qualquer disco.

## Uso

```sh
python main.py
```

Não é preciso ativar a venv: o `main.py` detecta a pasta `venv/` ao lado dele
e **se re-executa sozinho com o python dela** (auto-bootstrap). Funciona
iniciado por qualquer interpretador, atalho ou `.desktop`. No Termux, sem
`venv/`, ele roda com o python do sistema normalmente.

Cole uma URL, aperte **Enter**, escolha o formato e pronto — o download entra
na fila. Downloads ficam em `~/Downloads/av-downloader` (desktop) ou
`/sdcard/Download/av-downloader` (Termux), organizados assim:

```
av-downloader/
├── videos/<Site>/     vídeos avulsos, por site
├── musicas/           MP3 avulsos
└── playlists/<Nome>/  playlists e canais completos
```

### Atalhos de teclado

| Tecla | Ação |
|-------|------|
| `Enter` | Analisar a URL digitada |
| `a` | Nova URL (focar o campo de digitação) |
| `Esc` | Ir para a fila (ativa os atalhos de letra) |
| `v` | Colar URL da área de transferência |
| `x` | Cancelar o item selecionado na fila |
| `r` | Repetir item com erro ou cancelado |
| `R` | Repetir todos os erros que valem a pena |
| `l` | Limpar itens concluídos da fila |
| `o` | Abrir a pasta de downloads |
| `h` | Histórico de downloads |
| `s` | Configurações |
| `t` | Alternar tema visual |
| `?` | Ajuda |
| `q` | Sair |

### Como os Shorts são identificados

Em playlists (inclusive na lista de uploads do canal) os Shorts aparecem como
vídeos comuns — a URL não os diferencia e a duração também não, já que um
Short pode ter até 3 minutos. O app resolve assim, do mais barato ao mais
caro:

1. URL contendo `/shorts/` — é Short, sem custo;
2. duração acima de 3 minutos — não é Short, sem custo (resolve a maioria);
3. só o que sobra é confirmado em `youtube.com/shorts/<id>`, que responde
   `200` para Short e redireciona para vídeo comum — em paralelo, ~0,2s por
   item.

Para URL de canal, o app usa a aba **Videos** (que já não contém Shorts),
sem custo nenhum.

### Como as lives são identificadas

Aqui é mais simples: o próprio yt-dlp informa o estado de cada item na
listagem — `is_live` (no ar), `is_upcoming` (agendada), `was_live` (gravação
de uma live encerrada) —, sem custo de rede. Em canais, as lives ficam numa
aba separada ("Live"), que o app simplesmente não abre.

Como rede de segurança, todo item vindo de playlist/canal leva um filtro que
faz o yt-dlp recusar o download se, na hora, o vídeo estiver ao vivo — caso
de uma transmissão que começou depois da listagem. O item aparece na fila
como **"Live ignorada"**, sem contar como erro.

### Como o app sabe o que já foi baixado

A verificação é feita **na própria pasta de destino**, combinando duas fontes:

1. **Nome do arquivo** — o título do vídeo é convertido em nome de arquivo com
   a mesma função do yt-dlp, então arquivos antigos (baixados antes desta
   funcionalidade, ou pelo `downloader.sh`) também são reconhecidos.
2. **Registro `.avd-baixados.json`** — arquivo oculto dentro da pasta, com o
   ID de cada vídeo baixado. Como acompanha a pasta, sobrevive a
   reinstalações; e como é por ID, continua valendo se o autor renomear o
   vídeo no YouTube (algo comum — canais testam títulos o tempo todo).

### Canais grandes: lotes

Um canal com milhares de vídeos não vira uma fila de milhares de itens. O app
trabalha em **lotes** — 500 itens por padrão, mudável em *Itens por lote* nas
configurações (`s`): percorre a lista de lote em lote, descartando o que já
está na pasta, até juntar um lote de itens que ainda faltam (ou até a lista
acabar). Se sobrou coisa, o painel avisa — *"lote de 500 — repita o link
depois para continuar"* — e basta colar o link outra vez para pegar os
próximos.

Lotes menores deixam a análise mais rápida e a fila mais curta (útil no
Termux); lotes maiores pegam mais de uma vez, ao custo de esperar mais na
busca.

Durante a busca o painel mostra o progresso (*"Procurando o que falta… 1500
vistos, 500 novos"*). Cada página seguinte custa mais tempo que a anterior
(o yt-dlp precisa percorrer a lista até o ponto pedido), então a procura para
sozinha após 20 páginas ou 3 minutos, entregando o que já encontrou. `Esc`
cancela a qualquer momento.

Regras que valem a pena saber:

- **Apagou o arquivo, baixa de novo**: o registro só conta se o arquivo ainda
  estiver na pasta.
- **Áudio e vídeo contam separado**: ter o MP4 não impede baixar o MP3.
- Para um vídeo avulso que você já tem, o botão vira **"Baixar de novo"** —
  a decisão continua sendo sua.

### Cookies (conteúdo com login)

Os cookies são usados **só quando fazem falta**: o app baixa tudo em paralelo
sem eles e, se algum item falhar (idade restrita, vídeo de membros, "confirme
que você não é um robô"), refaz **aquele item** com os cookies — um de cada
vez. Isso mantém a velocidade, expõe sua conta em menos requisições e, como
só um download escreve no `cookies.txt` por vez, evita corromper o arquivo (o
yt-dlp o regrava ao terminar, guardando os cookies renovados pelo servidor —
é o que faz o arquivo durar mais sem reexportar).

**No desktop (menor manutenção):** em Configurações (`s`), escolha
**"Ler direto do Firefox do sistema"**. Nada para exportar: enquanto você
estiver logado no Firefox, funciona.

**No celular (Termux):** o Android isola os dados do Firefox, então o app não
consegue lê-los — aqui é o `cookies.txt` mesmo. Para ele durar o máximo
possível, siga o procedimento oficial do yt-dlp:

1. Instale o add-on [cookies.txt no Firefox
   Android](https://addons.mozilla.org/en-US/android/addon/cookies-txt/);
2. Abra uma **aba privada** e faça login no YouTube;
3. Nessa mesma aba, vá para `youtube.com/robots.txt` (para não deixar
   nenhuma aba do YouTube aberta);
4. Exporte os cookies com o add-on (vai para a pasta Downloads, que é onde o
   app procura: `~/storage/downloads/cookies.txt`);
5. **Feche a janela privada** e não a reabra.

O motivo do passo a passo: o YouTube rotaciona os cookies de abas abertas do
YouTube por segurança, e é isso que invalida um arquivo exportado. Uma sessão
privada encerrada fica "congelada" e dura muito mais.

Em Configurações o app mostra o estado dos cookies — se há login válido,
quantos são e **em quantos dias expiram** —, para você reexportar antes de
falhar, não depois.

> **Aviso:** usar a conta pessoal em automação tem risco (a própria wiki do
> yt-dlp alerta para banimento temporário ou permanente). O recomendado é uma
> conta secundária.

### Quando um download falha

Muita falha é passageira e some ao tentar de novo — é o que acontece quando
você cola o link manualmente outra vez. O app faz isso sozinho: classifica o
erro pela mensagem do yt-dlp e, se valer a pena, devolve o item à fila (até 3
tentativas, esperando 5s, 20s e 60s). Enquanto isso o status mostra
**"↻ Nova tentativa 2/3"**.

Erros que **não** são repetidos, porque repetir não resolve — o motivo
aparece no lugar do "Erro" na fila:

| Motivo na fila | Quando acontece |
|----------------|-----------------|
| `Só p/ membros` | Vídeo exclusivo para membros do canal |
| `Privado` | Vídeo privado |
| `Removido` / `Indisponível` | Apagado ou fora do ar |
| `Bloqueado no país` | Restrição regional |
| `Restrito por idade` | Exige login verificado (já tentou com cookies) |
| `Limite do YouTube` | Rate limit — espere e use `R` mais tarde |
| `Direitos autorais` | Bloqueado por copyright |

A tecla **`R`** recoloca de uma vez todos os erros que valem a pena, deixando
de fora os que não têm jeito (e avisando quantos foram ignorados).

## Testes

```sh
venv/bin/python testes.py          # tudo (inclui consultas reais ao YouTube)
venv/bin/python testes.py rapidos  # só os que não usam internet
```

Os testes rodam com um `HOME` temporário — não tocam na sua configuração nem
nos seus downloads.

## Arquivos

- Configuração: `~/.config/av-downloader/config.json`
- Histórico: `~/.config/av-downloader/historico.json`
- Padrões de projeto: [`BRIEFING.md`](BRIEFING.md)

## Versão anterior

O script original em bash para Termux continua disponível em
[`downloader.sh`](downloader.sh).
