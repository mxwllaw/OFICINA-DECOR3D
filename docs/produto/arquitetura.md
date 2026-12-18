# Procê: arquitetura de produto e UX

> Versão 0.1 (18/12/2026).

---

## 0. Resumo em 5 linhas

1. Produto: o cliente cria uma homenagem digital (texto, fotos, datas, música, tema), paga e recebe um link curto e um QR code para entregar. A página pode ficar trancada até uma data (ex.: meia-noite do aniversário).
2. Público: consumidor final, quase todo no celular, chegando pelo Instagram/WhatsApp. Projetar mobile-first, 360 px de largura como base.
3. Marca: tecnológica e ousada. Isso aparece na revelação animada, no contador ao vivo e nos temas, nunca às custas de velocidade ou acessibilidade.
4. Agora: protótipo 100% estático no repositório (HTML/CSS/JS puro, sem build, sem backend) para validar fluxo e encantamento.
5. Depois: produção com backend, pagamento Pix/cartão, armazenamento de mídia, link curto e liberação garantida pelo servidor.

---

## 1. Mapa do site e telas

```
/                       Home (proposta de valor, ocasiões, como funciona, exemplos, preços, FAQ)
/ocasioes               Lista de ocasiões (cards)
/criar?ocasiao=X        Editor passo a passo (inclui a etapa de pré-visualização)
/checkout?id=X          Resumo do pedido e pagamento (simulado no protótipo)
/sucesso?id=X           Link, QR code, compartilhar, status de liberação
/minhas                 Minhas homenagens (rascunhos, pagas, agendadas, publicadas)
/h/<id>                 Página pública da homenagem (produção)
/h/#v1.<payload>        Página pública da homenagem (protótipo, dados no fragmento)
/termos                 Termos de uso
/privacidade            Política de privacidade (LGPD)
/404                    Não encontrada / homenagem removida
```

### Lista de telas

| # | Tela | Objetivo | Elementos principais |
|---|------|----------|----------------------|
| T1 | Home | Converter visita em "Criar homenagem" | Hero com demo animada (prévia de uma homenagem real fictícia), CTA fixo no rodapé no celular, 6 ocasiões, "como funciona" em 3 passos, exemplos, preço, FAQ, rodapé legal |
| T2 | Ocasiões | Escolher o ponto de partida | Cards: Aniversário, Namoro, Dia das Mães, Amizade, Formatura, Memória/luto. Cada card leva ao editor com tema e textos sugeridos já aplicados |
| T3 | Editor (passos 1 a 7) | Montar a homenagem | Barra de progresso, um assunto por tela, botões Voltar/Continuar fixos embaixo, indicador "Rascunho salvo" |
| T4 | Pré-visualização (passo 8 do editor) | Revisar como o homenageado verá | Renderização real em moldura de celular, botão "Ver como o homenageado" (tela cheia com revelação), lista de pendências, "Editar" por seção |
| T5 | Checkout | Pagar | Resumo, preço, e-mail do comprador, aceite de termos e consentimento de imagem, Pix (QR + copia e cola) ou cartão. Protótipo: botão "Simular pagamento aprovado" |
| T6 | Sucesso | Entregar o presente | Link curto copiável, QR code (baixar PNG), botões WhatsApp/compartilhar nativo, status ("Libera em 25/12 às 00:00"), "Imprimir cartão com QR" |
| T7 | Página pública: trancada | Gerar expectativa | Nome do homenageado, frase-teaser, contagem regressiva D/H/M/S, "Adicionar ao calendário" (.ics), nada do conteúdo vaza |
| T8 | Página pública: revelação | Momento "uau" | "Toque para abrir" (o toque libera o áudio), animação de 2 a 3 s com botão Pular, depois o conteúdo |
| T9 | Página pública: conteúdo | Emocionar | Título, contador "juntos há X dias" ao vivo, mensagem, galeria, linha do tempo de datas, player de música, rodapé "Feito com Procê, crie a sua" |
| T10 | Página pública: expirada/removida | Encerrar com dignidade | Mensagem neutra, sem dados pessoais, CTA discreto |
| T11 | Minhas homenagens | Gerenciar | Lista com status, continuar rascunho, ver link/QR, duplicar, excluir. Protótipo: só deste aparelho. Produção: login por código no e-mail |
| T12 | Termos / Privacidade | Conformidade | Texto legal, data de vigência, contato do encarregado (DPO) |

---

## 2. Fluxos

### 2.1 Fluxo do criador (editor)

```
Home/Ocasiões -> [P1 Ocasião] -> [P2 Para quem] -> [P3 Mensagem] -> [P4 Fotos]
 -> [P5 Datas] -> [P6 Música] -> [P7 Tema e entrega] -> [P8 Revisão/Prévia]
 -> Checkout -> Sucesso (link + QR)
```

| Passo | Campos | Validação | Observações UX |
|-------|--------|-----------|----------------|
| P1 Ocasião | ocasião (obrigatória) | uma das 6 | Pré-selecionada se veio de `?ocasiao=`. Trocar a ocasião troca sugestões, não apaga o que foi digitado |
| P2 Para quem | nome do homenageado (obrig.), título (obrig.), assinatura "De:" (opcional) | nome 1 a 40 caract.; título 3 a 60 | Título sugerido por ocasião ("Feliz aniversário, {nome}!"), editável |
| P3 Mensagem | texto | 1 a 2.000 caract. (protótipo: aviso acima de 600, ver 4.a.5) | Contador de caracteres, 3 sugestões de texto por ocasião, quebras de linha preservadas, sem HTML |
| P4 Fotos | até 10 fotos (protótipo: até 6), legenda opcional, ordem | formatos JPEG/PNG/WebP/HEIC (HEIC: só se o navegador decodificar); mínimo 0 | Redimensionar no cliente (lado maior 1280 px, JPEG 0,8), o que também remove EXIF/GPS. Arrastar para ordenar, escolher capa. Checkbox obrigatório se houver fotos: "Tenho autorização das pessoas que aparecem nas fotos" |
| P5 Datas | 0 a 5 datas marcantes: rótulo, data, tipo (contador desde / contador até / marco simples) | data válida; "desde" no passado, "até" no futuro | Uma pode ser marcada como "contador principal" (ex.: "Juntos há 1.234 dias"). Para luto, o padrão é "marco" e não contador |
| P6 Música | opcional: faixa da biblioteca Procê ou link (YouTube/Spotify) | URL de domínio permitido | Pré-escuta. Aviso: a música só toca após o toque em "Abrir" (regra dos navegadores) |
| P7 Tema e entrega | tema visual; liberação: "imediata" ou "agendada" (data, hora, fuso); validade | agendada deve ser no mínimo 5 min no futuro e no máximo 1 ano | Temas filtrados por ocasião (luto: temas sóbrios, sem confete). Fuso padrão America/Sao_Paulo, mostrado explicitamente |
| P8 Revisão | (sem campos) | Lista de pendências bloqueia o avanço: campos obrigatórios, consentimento de imagem | Prévia real, botão "Ver como o homenageado" com revelação e (se agendada) prévia da tela trancada |

Regras gerais do editor:
- Uma decisão por tela, botão principal sempre visível (fixo no rodapé, área de toque mín. 48 px).
- Navegação livre para trás; para frente só se o passo atual for válido. Barra de progresso clicável nos passos já visitados.
- Validação ao sair do campo e ao tentar avançar; mensagem de erro ao lado do campo, ligada por `aria-describedby`.
- Rascunho:
  - Protótipo: autosave em `localStorage` com debounce de 800 ms a cada alteração e ao trocar de passo; mídia salva na hora do processamento. Indicador "Salvo agora há pouco". Ao abrir `/criar` com rascunho existente: "Continuar de onde parou?" / "Começar outra".
  - Produção: rascunho anônimo criado no servidor no primeiro salvamento (cookie de sessão); vinculado ao e-mail no checkout. Rascunhos sem pagamento apagados após 30 dias.
- Saída acidental: `beforeunload` só se houver alteração não salva (raro, por causa do autosave).
- Edição após pagamento: permitida até a liberação (texto, fotos, datas, tema). Depois de publicada, só correções de texto e exclusão (fase 2).

### 2.2 Fluxo de checkout e sucesso

```
Revisão -> Checkout (e-mail + aceite + forma de pagamento)
  Pix:    gera cobrança -> mostra QR/copia-e-cola -> aguarda webhook (polling a cada 3 s, expira em 30 min)
  Cartão: tokenização no gateway -> aprovação síncrona
-> pagamento aprovado -> Homenagem passa a "paga" e logo "agendada" ou "publicada"
-> Sucesso: link curto + QR + compartilhar + e-mail de recibo com o link
```

Protótipo: checkout com resumo e botão "Simular pagamento aprovado" (e "Simular recusa" para testar o estado de erro).

### 2.3 Experiência de quem recebe

```
Abre link/QR
 ├─ id inexistente ou removida -> T10 "Esta homenagem não está disponível"
 ├─ expirada                   -> T10 versão "expirou"
 ├─ agendada e agora < liberaEm -> T7 trancada
 │     contagem regressiva ao vivo (1 s), teaser, "Adicionar ao calendário"
 │     ao zerar: transição automática para a revelação, sem recarregar
 └─ liberada -> T8 revelação -> T9 conteúdo
```

Tela trancada (T7):
- Mostra apenas: nome do homenageado, frase-teaser da ocasião ("Algo especial está chegando para Ana"), tema (cores), contador.
- Produção: o servidor não envia título, mensagem nem fotos antes da hora (a verificação é feita no servidor com o relógio do servidor). O contador usa `liberaEm` e a diferença entre relógio do servidor e do aparelho, para não depender do relógio do celular.
- Protótipo: verificação só no cliente (contornável). Deixar isso explícito em comentário no código e nos Termos do protótipo.

Revelação (T8):
- Tela "Toque para abrir" (envelope/caixa/cápsula conforme tema). O toque é o gesto que libera a reprodução de áudio.
- Animação de 2 a 3 s (CSS transforms/opacity, sem vídeo pesado), botão "Pular" visível desde o início.
- `prefers-reduced-motion: reduce`: troca por fade simples de 300 ms.
- Lembrar no `sessionStorage` que já foi aberta, para não repetir a animação a cada recarga (com botão "Rever abertura").

Conteúdo (T9), ordem padrão: capa (foto de capa + título) -> contador principal ao vivo -> mensagem -> galeria (toque abre em tela cheia com gesto de deslizar) -> linha do tempo das datas -> player fixo discreto (play/pausa, mudo) -> assinatura "De: ..." -> rodapé "Feito com Procê. Crie uma homenagem" (aquisição viral).

---

## 3. Modelo de dados

Convenções: datas em ISO 8601 UTC (`liberaEm` guarda também `fuso` para exibição); ids públicos não sequenciais; nomes de campos em português sem acento.

### 3.1 Entidades

**Cliente** (quem compra)
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid | interno |
| email | string | único, login por código/magic link |
| nome | string? | opcional |
| telefone | string? | E.164, opcional (WhatsApp, fase 2) |
| aceiteTermosVersao | string | versão aceita |
| aceiteTermosEm | datetime | |
| marketingOptIn | bool | padrão false |
| criadoEm, atualizadoEm | datetime | |
| excluidoEm | datetime? | exclusão a pedido (LGPD) |

**Ocasiao** (catálogo, estático no protótipo)
| Campo | Tipo | Notas |
|---|---|---|
| slug | string | `aniversario`, `namoro`, `dia-das-maes`, `amizade`, `formatura`, `memoria` |
| nome | string | |
| icone | string | caminho do SVG |
| temasPermitidos | string[] | slugs de tema |
| temaPadrao | string | |
| sugestoesTitulo | string[] | com `{nome}` |
| sugestoesMensagem | string[] | |
| teaserTrancada | string | "Algo especial está chegando para {nome}" |
| tipoContadorPadrao | enum | `desde` / `ate` / `marco` |
| animacaoRevelacao | string | ex.: `envelope`, `confete`, `velas`, `estrelas` |
| ordem, ativa | int, bool | |

**Tema** (catálogo): `slug`, `nome`, `ocasioes[]`, `tokens` (cores, fonte de título, fundo), `animacao`.

**Homenagem**
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid | interno |
| idPublico | string | 12 caract. base62 (~71 bits), gerado com CSPRNG. Usado em `/h/<idPublico>` |
| clienteId | uuid? | nulo enquanto rascunho anônimo |
| ocasiao | slug | |
| tema | slug | |
| nomeHomenageado | string(40) | |
| titulo | string(60) | |
| mensagem | text(2000) | texto puro |
| assinatura | string(60)? | "De: ..." |
| datas | DataMarcante[] | até 5, ver abaixo |
| musica | {tipo: `biblioteca` \| `youtube` \| `spotify`, ref: string}? | |
| fotosCapaId | uuid? | Midia |
| liberacao | {modo: `imediata` \| `agendada`, liberaEm: datetime?, fuso: string} | |
| expiraEm | datetime? | conforme plano (ex.: 1 ano); nulo = vitalícia |
| status | enum | ver 3.2 |
| consentimentoImagem | {aceito: bool, em: datetime, textoVersao: string} | obrigatório se houver fotos |
| senha | hash? | fase 2: PIN opcional para abrir |
| visualizacoes | int | contador simples, sem rastrear o visitante |
| primeiraAberturaEm | datetime? | para avisar o comprador "foi aberta" (fase 2) |
| versaoSchema | int | migrações |
| criadoEm, atualizadoEm, publicadoEm, removidoEm | datetime | |

**DataMarcante** (embutida em Homenagem): `rotulo` (string 40), `data` (date ou datetime), `tipo` (`desde` \| `ate` \| `marco`), `principal` (bool).

**Midia**
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid | |
| homenagemId | uuid | |
| tipo | enum | `foto` (fase 2: `video`, `audio`) |
| chaveArmazenamento | string | caminho no bucket, nome aleatório (não o nome original do arquivo) |
| largura, altura, bytes | int | |
| mime | string | `image/jpeg` ou `image/webp` |
| variantes | {miniatura, media, grande} | 320/720/1280 px |
| legenda | string(120)? | |
| textoAlternativo | string(200)? | padrão: legenda ou "Foto {n} da homenagem" |
| ordem | int | |
| criadoEm, removidoEm | datetime | |

No protótipo: `{id, dataUrl, largura, altura, legenda, ordem}` dentro do registro local.

**Pedido**
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid | |
| clienteId, homenagemId | uuid | |
| plano | slug | ex.: `essencial`, `premium` |
| valorCentavos | int | BRL |
| cupom | string? | |
| metodo | enum | `pix` \| `cartao` |
| status | enum | `pendente`, `aprovado`, `recusado`, `expirado`, `estornado` |
| gateway, gatewayId | string | id da cobrança no gateway |
| pixCopiaCola, pixExpiraEm | string?, datetime? | |
| pagoEm | datetime? | |
| idempotencyKey | string | para webhooks repetidos |
| criadoEm, atualizadoEm | datetime | |

**Plano** (catálogo): `slug`, `nome`, `precoCentavos`, `maxFotos`, `validadeDias` (nulo = vitalícia), `permiteMusica`, `permiteAgendamento`.

### 3.2 Estados da homenagem

```
rascunho --(checkout iniciado)--> aguardando_pagamento --(aprovado)--> paga
aguardando_pagamento --(recusado/expirado)--> rascunho
paga --(liberacao imediata)--> publicada
paga --(liberacao agendada)--> agendada --(agora >= liberaEm)--> publicada
publicada --(agora >= expiraEm)--> expirada
qualquer --(exclusão pelo cliente/moderação)--> removida
```

| Estado | Página pública mostra | Editável |
|---|---|---|
| rascunho | 404 | sim |
| aguardando_pagamento | 404 | sim (cancela a cobrança pendente se mudar o plano) |
| paga | transitório, resolve na hora para agendada/publicada | sim |
| agendada | tela trancada com contador | sim, até liberaEm |
| publicada | revelação e conteúdo | correções limitadas (fase 2) |
| expirada | tela "expirou" | não (renovação na fase 2) |
| removida | 404 neutro | não; mídia apagada em até 7 dias |

Implementação: `agendada -> publicada` e `publicada -> expirada` são calculados na leitura (`statusEfetivo = f(status, liberaEm, expiraEm, agora)`), sem depender de job agendado. Job só para notificar ("sua homenagem foi liberada") e para limpeza.

---

## 4. Stack

### 4.a Protótipo estático (implementar agora)

**Princípios**
1. Zero build, zero dependências de rede em tempo de execução: abrir `index.html` via servidor estático simples (`python3 -m http.server`) ou GitHub Pages. ES modules nativos (`<script type="module">`).
2. Um único renderizador (`js/ui/renderizador.js`) usado na prévia do editor E na página pública. Garante que "o que você vê é o que eles veem".
3. Camada de dados isolada (`js/core/armazenamento.js`) com a mesma interface que a API de produção terá, para trocar depois sem reescrever telas.
4. Sem frameworks. CSS com custom properties (tokens) para os temas.

**4.a.1 Estrutura de pastas**

```
OFICINA-DECOR3D/
├─ index.html                 # T1 Home
├─ ocasioes.html              # T2
├─ criar.html                 # T3 + T4 (passos renderizados por JS dentro da mesma página)
├─ checkout.html              # T5 (simulado)
├─ sucesso.html               # T6
├─ minhas.html                # T11
├─ termos.html                # T12
├─ privacidade.html           # T12
├─ 404.html
├─ h/
│  └─ index.html              # T7..T10 página pública: /h/#v1.<payload>  (noindex)
├─ robots.txt                 # Disallow: /h/  /criar  /checkout  /sucesso  /minhas
├─ assets/
│  ├─ css/
│  │  ├─ tokens.css           # cores, tipografia, espaçamentos, raios, sombras, durações
│  │  ├─ base.css             # reset, tipografia, foco visível, utilitários
│  │  ├─ componentes.css      # botões, campos, cards, barra de progresso, toast, modal
│  │  ├─ paginas.css          # home, ocasiões, checkout, sucesso, minhas
│  │  ├─ editor.css
│  │  ├─ homenagem.css        # página pública e prévia
│  │  └─ temas/
│  │     ├─ neon.css          # ex.: ousado/tecnológico (aniversário, amizade)
│  │     ├─ aurora.css        # namoro
│  │     ├─ floral.css        # dia das mães
│  │     ├─ diploma.css       # formatura
│  │     └─ sereno.css        # memória/luto (sóbrio, sem confete)
│  ├─ img/
│  │  ├─ ocasioes/*.svg
│  │  ├─ icones/*.svg         # sprite ou SVGs avulsos
│  │  ├─ og/                  # imagens de compartilhamento GENÉRICAS por ocasião (1200x630)
│  │  └─ exemplos/            # fotos de demonstração (licença livre)
│  ├─ audio/                  # 3 a 6 faixas royalty-free curtas (opcional, < 1 MB cada)
│  └─ fonts/                  # woff2 auto-hospedadas, subset latin, font-display: swap
├─ js/
│  ├─ paginas/                # um entrypoint por HTML
│  │  ├─ home.js
│  │  ├─ ocasioes.js
│  │  ├─ editor.js            # orquestra passos, autosave, navegação
│  │  ├─ checkout.js
│  │  ├─ sucesso.js
│  │  ├─ minhas.js
│  │  └─ homenagem.js         # decide 404/expirada/trancada/revelação/conteúdo
│  ├─ core/
│  │  ├─ modelo.js            # criarHomenagemVazia(), validarPasso(n, h), validarTudo(h), statusEfetivo(h, agora)
│  │  ├─ ocasioes.js          # catálogo de ocasiões (dados)
│  │  ├─ temas.js             # catálogo de temas (dados)
│  │  ├─ planos.js            # catálogo de planos/preços (dados)
│  │  ├─ armazenamento.js     # listar/obter/salvar/excluir homenagens; salvarMidia; cota
│  │  ├─ ids.js               # gerarId(12) com crypto.getRandomValues, base62
│  │  ├─ codec.js             # codificar(h) -> "v1.<b64url>", decodificar(str) -> h
│  │  ├─ imagem.js            # arquivo -> canvas -> JPEG/WebP redimensionado (dataURL)
│  │  ├─ datas.js             # diferença em dias, contagem regressiva, fuso, formatação pt-BR
│  │  ├─ ics.js               # gera arquivo .ics para "Adicionar ao calendário"
│  │  └─ eventos.js           # funil de analytics local (console/localStorage) para testes
│  ├─ ui/
│  │  ├─ renderizador.js      # renderHomenagem(h, {modo: 'previa'|'publico'}) -> DOM
│  │  ├─ revelacao.js         # animação de abertura (respeita prefers-reduced-motion)
│  │  ├─ contador.js          # contadores ao vivo (desde/até), um único setInterval
│  │  ├─ galeria.js           # grade + visualizador em tela cheia com swipe
│  │  ├─ player.js            # áudio da biblioteca e embeds de YouTube/Spotify
│  │  ├─ qr.js                # desenha QR em <canvas>, exporta PNG
│  │  ├─ passos/
│  │  │  ├─ p1-ocasiao.js
│  │  │  ├─ p2-para-quem.js
│  │  │  ├─ p3-mensagem.js
│  │  │  ├─ p4-fotos.js
│  │  │  ├─ p5-datas.js
│  │  │  ├─ p6-musica.js
│  │  │  ├─ p7-tema-entrega.js
│  │  │  └─ p8-revisao.js
│  │  ├─ componentes.js       # toast, modal, campo com erro, botão com carregamento
│  │  └─ dom.js               # helper h('tag', attrs, filhos) que só usa textContent (nunca innerHTML com dados do usuário)
│  └─ vendor/
│     └─ qrcodegen.js         # Nayuki QR Code generator (MIT), copiado no repo, sem CDN
├─ tests/
│  ├─ index.html              # roda testes no navegador (assert simples, sem framework)
│  ├─ codec.test.js
│  ├─ modelo.test.js
│  └─ datas.test.js
└─ docs/
   └─ produto/
      └─ arquitetura.md
```

Escolha multi-página (e não SPA com rotas em hash) porque: a home precisa ser indexável e rápida; cada página carrega só seu JS; funciona em GitHub Pages sem regra de reescrita. A página pública fica em `/h/` com os dados no fragmento (`#`), que nunca é enviado ao servidor.

**4.a.2 Armazenamento local**

- Chaves: `proce:v1:homenagens` (índice: lista de `{id, titulo, ocasiao, status, atualizadoEm}`), `proce:v1:h:<id>` (registro completo, com fotos em data URL), `proce:v1:rascunhoAtual` (id).
- Orçamento: `localStorage` tem cerca de 5 MB por origem e data URL aumenta 33%. Por isso, no protótipo: máximo 6 fotos por homenagem, lado maior 1080 px, JPEG qualidade 0,75 (cerca de 120 a 200 KB cada). Antes de salvar, estimar o tamanho; se `QuotaExceededError`, avisar: "Espaço do navegador cheio. Exclua homenagens antigas em Minhas homenagens".
- `armazenamento.js` expõe API assíncrona (`async`) mesmo usando `localStorage`, para permitir migrar fotos para IndexedDB (recomendado se os testes estourarem a cota) ou para a API de produção sem mudar quem chama.

**4.a.3 Fotos**

`imagem.js`: `File` -> `createImageBitmap(file, {imageOrientation: 'from-image'})` (respeita a rotação do EXIF) -> canvas com lado maior 1080 px -> `canvas.toDataURL('image/jpeg', 0.75)`. A re-codificação descarta EXIF, incluindo GPS (ponto de privacidade). Processar uma foto por vez para não estourar memória em celulares simples. Rejeitar arquivo acima de 20 MB antes de decodificar.

**4.a.4 Link compartilhável (codec)**

- Formato: `https://<host>/h/#v1.<base64url>` onde o conteúdo é JSON com chaves curtas, comprimido com `CompressionStream('deflate-raw')` (nativo; Chrome 80+, Safari 16.4+, Firefox 113+). Se indisponível: prefixo `v1u.` com JSON em base64url sem compressão.
- Chaves curtas, exemplo: `{o:"aniversario",t:"neon",n:"Ana",ti:"...",m:"...",a:"De: Léo",d:[["Juntos",  "2021-03-04","s",1]],mu:["b","faixa-2"],l:"2026-12-25T03:00:00Z",z:"America/Sao_Paulo",x:null,i:"Ab3k9..."}`.
- O que vai no link: tudo, exceto fotos. Fotos não cabem (uma única foto pequena já passa de 10 KB e inviabiliza o QR).
- Consequência, deixar explícito na UI do protótipo: no aparelho do criador a página mostra as fotos (lidas do `localStorage` pelo `i`); em outro aparelho a homenagem abre sem fotos, com a nota "No protótipo, as fotos aparecem só no aparelho de quem criou". Em produção isso desaparece.
- `decodificar` valida o schema (tipos, tamanhos máximos) e descarta campos desconhecidos; trata payload corrompido mostrando T10.

**4.a.5 QR code**

- Biblioteca: Nayuki "QR Code generator" em JavaScript (MIT, cerca de 1 arquivo, sem dependências), copiada para `js/vendor/`. Implementação própria não compensa (Reed-Solomon, máscaras e versões dão trabalho e risco).
- Limite prático: QR com nível de correção L até a versão 20 comporta cerca de 850 bytes e ainda é lido com facilidade por celular. Regra: se o link tiver até 850 caracteres, gerar QR; acima disso, mostrar "Link longo demais para QR no protótipo. Use o botão Copiar link" (em produção o link curto resolve). Para caber, o editor do protótipo avisa quando a mensagem passar de 600 caracteres.
- Exportar PNG com margem branca (4 módulos), tamanho 1024 px, e opção "cartão para imprimir" (página com `@media print`).

**4.a.6 Agendamento simulado**

- `liberaEm` vai no link. `homenagem.js` compara com `Date.now()`: antes, T7 com contador; ao zerar, chama a revelação.
- Parâmetro de teste `?agora=2026-12-25T03:00:01Z` (só no protótipo) para simular o futuro sem mexer no relógio.
- Limitação documentada: quem decodificar o fragmento vê o conteúdo antes da hora. Aceitável para validar UX; a produção resolve no servidor.

**4.a.7 Pagamento simulado e "Minhas homenagens"**

- `checkout.js` muda o status para `paga` e então `agendada`/`publicada` (via `modelo.js`), registra um `Pedido` fictício local e redireciona para `sucesso.html?id=`.
- `minhas.html` lista o índice local, agrupado por status, com ações: continuar, ver link/QR, duplicar, excluir (com confirmação; exclui fotos junto).

**4.a.8 Hospedagem do protótipo**

GitHub Pages (grátis) ou Cloudflare Pages (grátis, permite cabeçalhos via arquivo `_headers`, útil para `X-Robots-Tag` e CSP). Recomendo Cloudflare Pages se for mostrar a usuários reais; GitHub Pages basta para validação interna.

### 4.b Produção

**Requisitos que mudam em relação ao protótipo**: conteúdo e mídia no servidor; link curto; liberação garantida pelo servidor; pagamento real com webhook; conta do comprador; exclusão e retenção (LGPD); e-mail transacional.

**Opção B1 (recomendada para começar): Next.js + Supabase + Mercado Pago**

| Camada | Escolha | Por quê |
|---|---|---|
| App | Next.js (App Router, TypeScript) na Vercel | SSR da página pública (conteúdo só sai do servidor após `liberaEm`), rotas de API, imagens OG, ecossistema grande |
| Banco | Postgres no Supabase (região São Paulo) | Relacional, RLS, backups, Auth embutido |
| Auth | Supabase Auth com código/magic link por e-mail | Sem senha, baixa fricção |
| Mídia | Supabase Storage (bucket privado) com URLs assinadas de curta duração, ou Cloudflare R2 | R2 não cobra saída de dados, bom quando as fotos forem muito vistas |
| Imagens | Variantes geradas no upload (sharp em rota de servidor) ou redimensionamento no cliente mantido + validação no servidor | Manter o redimensionamento no cliente reduz custo e tempo de upload em 4G |
| Pagamento | Mercado Pago (Pix + cartão via Checkout Bricks/API) ou Asaas ou Pagar.me | Gateways brasileiros com Pix nativo; Mercado Pago tem a maior familiaridade do público |
| E-mail | Resend ou Amazon SES | Recibo com link, aviso de liberação, código de login |
| WhatsApp | Fase 1: botão `wa.me` com texto pronto (custo zero, enviado pelo próprio cliente). Fase 2: WhatsApp Cloud API com templates aprovados | A API oficial exige aprovação de template e cobra por conversa |
| Agendamento | Liberação calculada na leitura; Vercel Cron ou `pg_cron` a cada 5 min só para notificações e limpeza | Sem fila complexa |
| Link curto | Mesmo domínio: `proce.com.br/h/<idPublico>` (12 caract.). Domínio curto próprio opcional (ex.: um `.me` de 4 a 6 letras) | Evita encurtador de terceiros e mantém controle |
| Observabilidade | Sentry (erros) + analytics sem cookies (Plausible ou Umami) | Funil sem banner de cookies de terceiros |

**Opção B2 (mais barata em escala, mais trabalho): Cloudflare Pages/Workers + D1 + R2**
Hospedagem e banco quase gratuitos até volume alto, sem custo de saída para mídia. Trade-off: D1 é SQLite (menos recursos que Postgres), sem Auth pronto, menos exemplos com Next.js (usar Astro ou Hono + páginas estáticas). Boa escolha se o time for pequeno e o custo mensal for prioridade.

**Custos estimados (ordem de grandeza; confirmar preços na contratação)**

| Item | Início (até ~1 mil homenagens/mês) | Observação |
|---|---|---|
| Vercel | US$ 0 (Hobby não permite uso comercial) a US$ 20/mês (Pro) | Pro é o correto para negócio |
| Supabase | US$ 25/mês (Pro, backups diários) | Free serve só para desenvolvimento |
| Armazenamento | 1 mil homenagens x 6 fotos x 250 KB ≈ 1,5 GB/mês acumulado: centavos de dólar no R2 | Saída de dados é o custo que cresce no Supabase/S3; no R2 é zero |
| E-mail | Resend: gratuito até ~3 mil/mês, depois cerca de US$ 20/mês | |
| Domínio | R$ 40/ano (.com.br) | |
| Pagamento | Pix: em torno de 1% por transação (varia por gateway; alguns cobram valor fixo por cobrança); cartão à vista: em torno de 4% a 5% | Principal custo variável; para ticket baixo (R$ 15 a 40), incentivar Pix |
| WhatsApp Cloud API (fase 2) | Cobrança por conversa iniciada pela empresa, centavos de real cada | Só quando houver volume |
| **Total fixo** | **cerca de US$ 45 a 70/mês + taxas de pagamento** | B2 pode ficar perto de US$ 5/mês fixo |

**Trade-offs principais**
- Vercel + Supabase: mais rápido de construir e contratar desenvolvedor; custo fixo maior e dependência de dois fornecedores.
- Cloudflare: mais barato e rápido na borda; mais código próprio (auth, migrações).
- Gateway: Mercado Pago (confiança do público, taxas razoáveis, repasse configurável) x Asaas (bom para Pix com taxa fixa, boa API) x Stripe (excelente DX, Pix disponível no Brasil, taxas de cartão mais altas). Abstrair atrás de uma interface `GatewayPagamento` com `criarCobranca`, `consultar`, `validarWebhook`.
- Guardar fotos para sempre custa pouco, mas aumenta o risco LGPD: preferir validade definida por plano.

**Fluxo de pagamento em produção (essencial)**
1. `POST /api/pedidos` cria Pedido `pendente` com `idempotencyKey` e cobrança no gateway.
2. Webhook `POST /api/webhooks/<gateway>`: valida assinatura, consulta o status no gateway (nunca confiar só no corpo), atualiza Pedido e Homenagem em transação, idempotente.
3. Cliente faz polling de `GET /api/pedidos/<id>` até `aprovado`, depois vai para Sucesso.

---

## 5. Requisitos não funcionais

### 5.1 Desempenho (celular 4G médio, aparelho Android intermediário)
- Metas: LCP abaixo de 2,5 s, INP abaixo de 200 ms, CLS abaixo de 0,1 na home e na página pública.
- Orçamento de peso na primeira carga: HTML+CSS+JS da página pública abaixo de 100 KB comprimido (sem contar fotos e áudio). Home abaixo de 150 KB + imagens.
- Fontes: no máximo 2 famílias, woff2 com subset, `font-display: swap`, pré-carregar só a do título.
- Imagens: `loading="lazy"` exceto a capa; `width`/`height` sempre definidos; em produção, `srcset` com as 3 variantes e WebP/AVIF.
- Animações só com `transform` e `opacity`; um único `requestAnimationFrame`/`setInterval` para todos os contadores; pausar quando a aba estiver oculta (`visibilitychange`).
- Áudio e embeds de YouTube/Spotify carregados apenas após o toque em "Abrir" (fachada leve antes disso).

### 5.2 Acessibilidade (WCAG 2.2 nível AA)
- Contraste mínimo 4,5:1 para texto, inclusive nos temas ousados (validar cada tema; neon sobre preto costuma passar, neon sobre branco não).
- Tudo operável por teclado; foco visível com estilo da marca; ordem de foco lógica nos passos do editor.
- Rótulos visíveis em todos os campos; erros anunciados (`aria-live="polite"`) e ligados ao campo.
- Áreas de toque mínimas de 44 x 44 px (meta 48).
- `prefers-reduced-motion` respeitado em revelação, confete e transições; botão "Pular" sempre presente.
- Áudio nunca toca sozinho; controle de pausa sempre visível.
- Texto alternativo para fotos (campo opcional no editor; padrão descritivo).
- Contador ao vivo com `aria-live="off"` (não anunciar a cada segundo) e versão textual estável ("Faltam 3 dias").
- `lang="pt-BR"`, zoom até 200% sem quebrar layout, sem bloquear `user-scalable`.

### 5.3 Privacidade e LGPD
- Papéis: Procê é controladora dos dados do comprador e operadora/controladora conjunta do conteúdo enviado. O comprador declara ter autorização para usar fotos e dados de terceiros (homenageado e pessoas nas fotos).
- Consentimento e declarações no editor/checkout: checkbox obrigatório "Tenho autorização das pessoas que aparecem nas fotos e textos"; aviso específico para fotos de crianças e adolescentes (LGPD art. 14: exigir declaração de consentimento do responsável). Guardar versão do texto e data do aceite.
- Minimização: não pedir CPF salvo se o gateway exigir; não coletar dados do homenageado além do primeiro nome; não guardar nome original de arquivo; remover EXIF/GPS (re-codificação no cliente e no servidor).
- Ocasião memória/luto: tratar com cuidado de UX (tom, temas sóbrios, sem confete, sem CTA comercial agressivo no rodapé) e de dados (pode envolver informações sensíveis implícitas).
- Exclusão: o comprador exclui a homenagem a qualquer momento em "Minhas homenagens"; a mídia é apagada do armazenamento em até 7 dias e dos backups no ciclo de retenção (documentar prazo). Canal para o homenageado ou terceiro pedir remoção (formulário "Denunciar/remover" no rodapé da página pública e e-mail do encarregado).
- Retenção: rascunhos não pagos apagados em 30 dias; homenagens expiradas apagadas em 90 dias após expirar (com aviso por e-mail antes); logs com IP no máximo 6 meses (Marco Civil exige guarda de registros de acesso a aplicações por 6 meses).
- Não indexação da página pública: `<meta name="robots" content="noindex, nofollow, noarchive">` e cabeçalho `X-Robots-Tag: noindex, nofollow`; `robots.txt` bloqueando `/h/`; não incluir em sitemap; `Referrer-Policy: no-referrer` para o link não vazar para sites externos (YouTube/Spotify).
- Prévia de link (WhatsApp/Instagram): a imagem Open Graph da página pública é GENÉRICA por ocasião (nunca a foto pessoal) e o título é neutro ("Você recebeu uma homenagem"). Protege a privacidade e preserva a surpresa.
- Analytics sem cookies e sem identificar o visitante da página pública; sem pixels de anúncio na página pública.
- Moderação: termos proibindo conteúdo ofensivo, ilegal ou de terceiros sem autorização; fluxo de denúncia com remoção cautelar.

### 5.4 Segurança
- Identificador público: 12 caracteres base62 gerados com CSPRNG (`crypto.getRandomValues` / `crypto.randomBytes`), cerca de 71 bits. Nunca id sequencial. Rejeitar e regenerar em colisão.
- Rate limit nas rotas `/h/<id>` e nas APIs (ex.: por IP), para inviabilizar varredura; resposta idêntica para "não existe" e "removida".
- PIN opcional por homenagem (fase 2), com hash e limite de tentativas.
- Conteúdo da homenagem agendada nunca enviado ao cliente antes de `liberaEm` (checagem no servidor). URLs de mídia assinadas com validade curta, geradas só quando liberada.
- XSS: todo texto do usuário renderizado como texto (`textContent`); nada de `innerHTML` com dados do usuário, nem no protótipo. Quebras de linha via CSS `white-space: pre-line`.
- Música por link: lista de domínios permitidos (youtube.com, youtu.be, open.spotify.com); embed montado a partir do id extraído, nunca da URL bruta.
- Cabeçalhos: CSP restritiva (`default-src 'self'`; `frame-src` só YouTube/Spotify; `img-src 'self' data: blob:` + domínio de mídia), `X-Content-Type-Options: nosniff`, `Permissions-Policy` desligando câmera/microfone/geolocalização, HSTS.
- Uploads: validar tipo real (assinatura do arquivo), tamanho máximo, re-codificar no servidor.
- Webhooks: validar assinatura, idempotência, consulta de confirmação ao gateway.
- Admin/moderação com autenticação forte (2FA) e log de auditoria.

---

## 6. Escopo e priorização

### MVP 0: protótipo estático (agora, neste repositório)
Ordem de implementação sugerida:
1. Base: `tokens.css`, `base.css`, `componentes.css`, `dom.js`, catálogos (`ocasioes.js`, `temas.js`, `planos.js`) com 6 ocasiões e 5 temas.
2. `modelo.js` + `armazenamento.js` + `ids.js` + testes de `modelo` e `datas`.
3. `renderizador.js` + `contador.js` + `galeria.js` (testar com uma homenagem de exemplo fixa).
4. Editor P1 a P8 com autosave e validações; `imagem.js`.
5. `codec.js` (com testes) + página `/h/` com estados: 404, trancada, revelação, conteúdo, expirada; `revelacao.js`; `ics.js`.
6. Checkout simulado + Sucesso com link, QR (`qrcodegen.js`), compartilhar (`navigator.share` com fallback para copiar) e botão WhatsApp `wa.me`.
7. Minhas homenagens.
8. Home e Ocasiões com demo; Termos e Privacidade (rascunho, marcado como provisório para revisão jurídica).
9. Passe de acessibilidade e desempenho (Lighthouse no celular, meta 90+ em todas as categorias).

Critério de pronto do MVP 0: uma pessoa cria uma homenagem de aniversário no celular em menos de 5 minutos, gera o QR, e outra pessoa abre em outro celular vendo a tela trancada e, após a hora, a revelação.

### Fase 1: produção beta (venda real)
- Backend (B1), contas por e-mail, upload de fotos, página pública SSR com liberação no servidor, link curto.
- Pagamento Pix (cartão logo em seguida), e-mail de recibo com link.
- Exclusão, retenção automática, noindex/OG genérica, denúncia, termos revisados por advogado.
- Analytics de funil: visita -> início do editor -> prévia -> checkout -> pago -> aberta pelo homenageado.

### Fase 2: crescimento
- Cartão de crédito, cupons, planos (essencial x premium com mais fotos, vídeo curto, validade vitalícia).
- Aviso ao comprador "sua homenagem foi aberta"; envio agendado por e-mail/WhatsApp para o homenageado na hora da liberação.
- Biblioteca de músicas licenciadas maior; vídeo curto; mais animações de revelação.
- PIN opcional; edição limitada pós-publicação; renovação de validade.
- Homenagem coletiva (vários amigos assinam mensagens no mesmo link).

### Fase 3: expansão
- Produtos físicos com QR: cartão impresso, chaveiro ou peça decorativa impressa em 3D com o QR da homenagem.
- Templates sazonais (Natal, Dia dos Namorados, Dia dos Pais), programa de indicação, painel admin de moderação completo.

### Fora de escopo por enquanto
App nativo, editor livre estilo "arrastar e soltar", domínio personalizado por cliente, multi-idioma.

---

## 7. Decisões em aberto (para o dono)
1. Preço e planos (ticket único ou dois planos) e validade padrão da homenagem (1 ano? vitalícia no premium?).
2. Música: só biblioteca própria livre de direitos (seguro) ou também links do YouTube/Spotify (mais desejado, depende de o homenageado ter acesso e conexão).
3. Domínio e link curto (ex.: `proce.com.br/h/...` ou um domínio curto adicional).
4. Gateway de pagamento (sugestão: Mercado Pago para começar).
5. Nome dos temas e direção visual "tecnológica e ousada" a ser definida pelo time de branding (os tokens em `tokens.css` recebem o resultado).

---

### Arquivos críticos para a implementação (protótipo)
- js/core/modelo.js
- js/core/codec.js
- js/ui/renderizador.js
- js/paginas/editor.js
- js/paginas/homenagem.js

Observação: todos os preços citados são ordem de grandeza e devem ser conferidos nos sites dos fornecedores antes de decidir.
