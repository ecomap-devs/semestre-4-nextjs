<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# AGENTS.md — regras do EcoMapBrasil (site)

Regras para quem mexe neste repositório: os cinco do grupo e qualquer assistente de IA.
O bloco acima é do Next e é regravado pelo `next dev`; as regras do projeto começam aqui.

---

## O projeto em três linhas

O site do EcoMapBrasil, em **Next.js com TypeScript**, exportado como site estático e
publicado no **Firebase Hosting**. É o porte da versão React do 3º semestre
([semestre-3-react](https://github.com/ecomap-devs/semestre-3-react)). O app Android
mora em [semestre-4-flutter](https://github.com/ecomap-devs/semestre-4-flutter), e os
dois usam o mesmo backend: Firebase (Auth, Firestore) e Supabase (Storage).

---

## 🔴 Credenciais

**Nenhuma chave entra no código.** As credenciais vivem em `.env.local` (fora do git),
com os nomes em `.env.example`, e são lidas só em `src/lib/env.ts`.

- Tudo é `NEXT_PUBLIC_*`, então **vai para o navegador**: são chaves públicas de cliente
  por design. Quem protege o dado são as **Firestore Rules** e o **RLS do Supabase**.
- Use a chave **web** do Firebase (restrita por referenciador), nunca a do Android.
- Do Supabase, a `sb_publishable_...`. As `anon` keys legadas estão **desativadas**.
- Variável ausente não pode virar `undefined` calado: `env.ts` lança um erro dizendo o
  que falta. Não contorne com valor padrão.

## 📜 As regras do Firestore não moram aqui

O banco é um só para o site e o app, então as regras são uma só, em
[`firestore.rules` do semestre-4-flutter](https://github.com/ecomap-devs/semestre-4-flutter/blob/main/firestore.rules).
Mudou como o site lê ou grava um dado? A regra muda **lá**, num PR daquele repositório,
com caso novo nos testes de `firestore-testes/`.

O que as regras exigem hoje (01/10/2026), e o site precisa respeitar:
- **avaliação nova** tem id = uid de quem avalia, `criadoEm: serverTimestamp()` e só os
  campos `uid`, `nome`, `photoURL`, `nota`, `comentario`, `criadoEm`;
- **edição** muda só `nome`, `photoURL`, `nota`, `comentario`, com `atualizadoEm:
  serverTimestamp()`;
- **`photoURL`** vazio ou do bucket `avatars` do projeto (`fotoConfiavel()` em
  `src/lib/avatar.ts`).

---

## Antes de abrir PR

O mesmo que a CI roda:

```bash
npm run lint
npm run typecheck
npm run build      # gera out/, sem precisar de credencial
```

---

## Como escrever código aqui

### Idioma
- **Código em português**: componentes, funções, variáveis, tipos (`Avaliacao`,
  `paraAvaliacao`, `percentualDesmatado`), como no app Flutter.
- **Exceção**: o que vem de fora mantém o nome de lá (`uid`, `photoURL`, `Timestamp`,
  as chaves do GeoJSON como `view_date`).
- Comentários e documentação em português.

### Estrutura
```
src/
├── app/          rotas: uma pasta por página (page.tsx), layout.tsx e template.tsx na raiz
├── componentes/  uma pasta por tela (inicio, mapa, animais, fotos, quiz, legal) + autenticacao, avaliacoes, comum
├── dados/        dados do site: PRODES e status das espécies gerados por scripts/, o resto à mão
├── lib/          env, firebase, supabase: a ponte com o mundo de fora
└── tipos/        tipos de domínio + a função que valida o dado que chega

public/alertas-desmatamento.json   alertas do DETER dos últimos 12 meses, um por feature (download e app)
public/alertas/                    1-mes, 3-meses e 12-meses.json: o que o mapa desenha, dissolvido, com o resumo pronto
scripts/deter/gerar.py             gera os dois acima, em Python com GeoPandas (requirements.txt ao lado)
```

As páginas em `app/` são finas: só metadados e o componente da tela. A tela mora em
`componentes/` e é `'use client'`.

### Cores, tema e fontes
As cores são variáveis CSS no `src/app/globals.css` (`--papel`, `--mata`, `--terra`,
`--ocre`…). **Use sempre a variável, nunca o hexadecimal solto**, para que um ajuste ali
valha no site todo.

Desde 12/11/2026 o site tem **tema claro e escuro**, com as cores do app (`Cores.claro` e
`Cores.escuro` em `lib/theme/app_theme.dart` do semestre-4-flutter: mudou uma aqui, mude lá
no PR gêmeo, e o contrário também).
- Cada cor do tema é `light-dark(claro, escuro)`, e quem escolhe é o `color-scheme`: o do
  sistema ou o do botão de tema (`BotaoDeTema`, `src/lib/tema.ts`), que grava `data-tema` no
  `<html>`. Não use `@media (prefers-color-scheme)` solto para pintar: a escolha do botão não
  passa por ele. O que o CSS não alcança (o fundo do mapa) pergunta `useTemaEscuro()`.
- Sobre o papel, use as cores do tema: `--cartao` para cartão, modal, menu e campo;
  `--sobre-destaque` para texto sobre fundo cheio de `--mata` ou `--terra`; `--mata-forte`
  para o hover do botão cheio e o texto de sucesso.
- `--branco`, `--mata-escura`, `--mata-noite` e `--sol` são **fixas**, iguais nos dois
  temas: só para o que fica sobre foto ou faixa escura. `--branco` como fundo de cartão
  vira um cartão branco com texto claro no escuro.
- Texto com 4,5:1 ou mais sobre o fundo, nos dois temas. O ocre tem duas versões: `--ocre`
  para as estrelas e outros desenhos, e `--ocre-texto` para texto, como o status "Em perigo".
- Nos cabeçalhos e no rodapé, a marca é o pino (`public/pino.png`), sem o nome, que fica em
  texto ao lado. Sai do `scripts/identidade/gerar.py`.

As fontes (Fraunces nos títulos, Source Sans 3 no texto) entram pelo
`next/font` no `layout.tsx` e saem do próprio site: não as carregue de CDN, que a CSP
bloqueia.

### O que a exportação estática proíbe
Não há servidor. Não use route handlers, `proxy.ts`, server actions, `cookies()`, ISR,
nem rota dinâmica sem `generateStaticParams`. Redirects e headers vão no
`firebase.json`, não no `next.config.ts`.

### Firebase e Supabase só no navegador
`src/lib/firebase.ts` e `src/lib/supabase.ts` são preguiçosos de propósito: Server
Components rodam no **build**, e inicializar ali exigiria credencial para compilar.
Importe-os só em componentes `'use client'`.

### Tipo não valida dado do banco
O TypeScript confere o código, não o que chega do Firestore. Até 01/10/2026 as rules não
validavam o `update`, e documentos antigos podem ter `nota: "5"`. Todo documento
passa por uma função como `paraAvaliacao()` (`src/tipos/avaliacao.ts`), que devolve
`null` para o que não tem o formato certo. **Um documento ruim é pulado, não derruba a
lista.** Nada de `as Avaliacao` direto no `doc.data()`.

### Leaflet
O Leaflet toca `window` no import. O mapa entra como Client Component carregado com
`dynamic(() => import(...), { ssr: false })` a partir de um componente `'use client'`,
senão o build quebra com `window is not defined`.

---

## Checklist do porte

O porte foi feito em 01/10/2026, e cada item abaixo está cumprido. Ficam aqui como regra
para o código que vier depois. O README tem a lista completa do que mudou.

O React do 3º semestre tem defeitos que o Flutter já corrigiu. **Não porte o defeito:**

- **E-mail fora do Firestore.** O `AuthModal.jsx` gravava `email` em `usuarios/{uid}`.
  Desde 09/09/2026 o e-mail vive só no Firebase Auth, e `usuarios/{uid}` só o dono lê.
- **`MultiPolygon` no GeoJSON.** O parser do Flutter descartava 25% da área desmatada
  por ler só `Polygon`. O `L.geoJSON` do Leaflet lê os dois, mas qualquer código que
  percorra as features à mão precisa tratar `MultiPolygon`.
- **Bioma desenhado com fronteira inventada.** Os contornos do React eram retângulos (um
  avançava pelo oceano). Desde 02/10/2026 vêm do **IBGE** (`src/dados/biomasContornos.ts`,
  gerado por `scripts/biomas/gerar.mjs`, que diz como refazer) — a mesma receita do app.
  Não edite os contornos à mão. Ao tocar no mapa, `biomaMaisEspecifico()` ainda escolhe o
  menor anel que contém o ponto (a simplificação deixa encostos na fronteira) e ignora os
  buracos, que são massas d'água que o IBGE tira do bioma.
- **Número de desmatamento vem do PRODES.** Desde 28/10/2026 a área e o percentual
  desmatado dos biomas e os números de desmatamento da Home saem de `src/dados/prodes.ts`,
  gerado por `scripts/prodes/gerar.mjs` (o workflow `dados-prodes.yml` abre uma issue com o
  link do PR todo mês quando o INPE publica dado novo). Não edite o arquivo à mão nem volte
  a escrever esses números soltos no código. Período preliminar do INPE não entra no
  acumulado de cada bioma nem nos totais da Home.
  A linha do tempo (`src/dados/linhaDoTempo.ts`) também calcula seus números do PRODES;
  marco escrito à mão ali só com data verificável (lei, acordo) e sem número.
- **Status de espécie vem da lista nacional e da IUCN.** Desde 28/10/2026 o status e o
  total de espécies ameaçadas saem de `src/dados/especies.ts`, gerado por
  `scripts/especies/gerar.mjs` (MMA pelo CKAN, IUCN pelo GBIF; workflow
  `dados-especies.yml`). Não edite o arquivo à mão. Espécie ameaçada no Brasil sem categoria
  da IUCN para o gerador: quase sempre é nome que não casa no GBIF (a jacutinga e a
  ariranha saíam "não avaliada" até 02/11/2026); só depois de conferir no site da IUCN
  ela entra em `SEM_AVALIACAO_IUCN`. População só com estimativa publicada e a fonte
  (`populacao` em `animais.ts`); nada de série ou percentual sem origem.
- **Alertas do mapa vêm do DETER.** Desde 29/10/2026 `public/alertas-desmatamento.json` sai
  do WFS do TerraBrasilis (workflow `dados-deter.yml`): 12 meses de desmatamento e mineração,
  só Amazônia Legal e Cerrado. O arquivo antigo era fixo (2019 a 2023) e parecia ser do
  MapBiomas Alerta. Desde 03/11/2026 o gerador é `scripts/deter/gerar.py`, com GeoPandas, e
  grava também `public/alertas/`, um arquivo por período do mapa. Não edite nenhum dos dois
  à mão. Regras do gerador:
  - o formato de `public/alertas-desmatamento.json` não muda (chaves de topo, propriedades,
    `MultiPolygon`, inteiro sem `.0`): o botão de download da Home e o app usam o arquivo.
    Antes de mudar, rode os leitores dele no app com o arquivo novo: o mapa, os testes e o
    `.github/arte/gerar.mjs`;
  - geometria do INPE passa por `make_valid(method="structure")`; alerta que não vira
    polígono sai com `"geometry": null` no download, com as propriedades do INPE, fica fora
    do desenho e continua contado no resumo (o total do mapa é o de alertas do INPE). Mais
    de 1% assim para o gerador;
  - coordenada na grade de 0,0001° (`PRECISAO`); só o alerta que essa grade anularia sai
    com 0,000001° (`PRECISAO_FINA`), e só no download: no desenho do mapa, a simplificação
    pode apagar uma lasca fina;
  - ordem pelo conteúdo, nunca pelo `gid`: ele se repete quando o INPE divide um alerta entre
    municípios, e cada download traz os empatados numa ordem. Teste de "mesma saída" não
    vale lendo o cache, que congela essa ordem;
  - sem alerta novo, nada é gravado: o gerador compara os alertas, não os bytes, porque a
    união de `public/alertas/` varia entre sistemas. Mudou o script? Rode com `--forcar`;
  - área se mede na Albers de área igual sobre SIRGAS 2000 (`ALBERS_SIRGAS_2000`), nunca em
    graus nem em projeção conforme; o número exibido continua sendo o `areaha` do INPE;
  - o resumo de cada período sai antes da dissolução, e a simplificação vem depois dela.
  Para rodar: `python -m venv .venv` (no Windows, `py -3.14 -m venv .venv`), ative o
  ambiente, `pip install -r scripts/deter/requirements.txt` e `python scripts/deter/gerar.py`.
  Sem `--baixar`, o script lê as respostas do WFS de `.cache/deter/` e só baixa o que
  faltar: não encha o GeoServer do INPE de consultas enquanto mexe no script. Na CI
  (`CI=true`) ele baixa sempre. Versão de dependência muda no `requirements.in`, e o
  `requirements.txt`, com os hashes, sai do `pip-compile` (comando no README).
- **Privacidade e termos andam com o código.** `/privacidade` e `/termos` saem de
  `src/dados/legal.ts`. Coleta nova, serviço novo que recebe dado (domínio novo na CSP é o
  sinal), campo novo no Firestore ou mudança no que é público: o texto muda no mesmo PR,
  com a data nova em `ATUALIZADO_EM`. Afirmação ali só depois de conferir no código ou nas
  regras, nunca de memória.
- **Quiz e denúncia sem número solto.** As perguntas de `src/dados/quiz.ts` saem dos dados
  do site; as respostas não são escritas à mão. Telefone e site de denúncia só em
  `src/dados/denuncia.ts`, com a página oficial e a data em que foram conferidos.
- **Trocar o fundo é trocar a camada.** Fundo claro ↔ satélite remove as camadas antigas e
  adiciona as novas (`MapaLeaflet.tsx`). No app, trocar só o endereço dentro da mesma
  camada deixava a imagem velha na tela.
- **Avaliações sem limite.** O React (e o Flutter, até 01/10/2026) baixava a coleção
  inteira para mostrar 6. Use
  `limit()` e `orderBy()`; média e total vêm de `getAggregateFromServer`.
- **Alertas em SVG, não canvas.** Com `preferCanvas` o Leaflet desenhava os alertas
  pequenos bem mais finos, e o mapa parecia ter muito menos desmatamento.
- **Cache.** Já resolvido no `firebase.json`: HTML com `no-cache`, `_next/static/` com
  `immutable` (lá o nome do arquivo tem hash). Não marque outra coisa como `immutable`.

### Modal é `Dialogo`
Todo modal usa `src/componentes/comum/Dialogo.tsx`: foco preso, fundo inerte, Esc e
foco devolvido. Nada de `div` com `position: fixed` fazendo papel de diálogo.

### CSP
Os cabeçalhos estão no `firebase.json`. Domínio externo novo (imagem, API) **entra na
CSP no mesmo PR**, senão o navegador bloqueia em produção. O preview usa o
`firebase.json` da `main`, então só a produção mostra o efeito da mudança.

### Login em preview e em `npm run dev`
A **Web key** do Firebase é restrita por referenciador (Google Cloud → Credenciais).
Endereço fora da lista dá "Algo deu errado" no login, com
`auth/requests-from-referer-...-are-blocked` no console. `http://localhost:3000/*` está
liberado (use a porta 3000). Cada **preview de PR** tem um endereço próprio, e o Google
não aceita curinga no meio do nome (`ecomapbrasil--*.web.app` é recusado): para
testar login num preview, adicione o endereço exato dele à chave. Não mexa na Android key.

---

## Git

- Branch a partir da `main`: `feat/…`, `fix/…`, `docs/…`.
- Commit em português, no imperativo, com o porquê quando não for óbvio.
- PR com CI verde e a revisão de alguém do grupo.
- PR de dado (PRODES, DETER, espécies) é aberto por uma pessoa, pelo link da issue que o
  workflow abre: PR do `GITHUB_TOKEN` não dispara a CI, e a `main` exige o check dela.
- **O app tem cópia de parte dos dados** (`prodes_data.dart`, `especies_data.dart`,
  `denuncia_data.dart`, `legal_data.dart` e o arquivo dos alertas). Mudou um deles aqui? Abra o PR gêmeo no
  semestre-4-flutter, ou diga no PR por que não precisa.
- Actions dos workflows fixadas por SHA, com a versão no comentário. Para atualizar,
  troque o SHA pelo da tag nova (`gh api repos/<dono>/<action>/commits/<tag> --jq .sha`).
- Workflow que roda código de dependências não tem token de escrita. Nos de dados, quem
  escreve é o job `publicar`, com checkout limpo, sem instalar nada.

## Deploy

**Não rode `firebase deploy` da sua máquina.** O deploy sai da `main`, pela CI, a cada
merge: é o que garante que o site no ar é código revisado. Deploy de árvore local não é
reproduzível.

O site mora em **`ecomapbrasil.web.app`** (o site `ecomapbrasil` do Hosting) desde 11/11/2026. O
site padrão do projeto, `ecomapbrasil-17756.web.app`, só redireciona para ele: os dois estão no
`firebase.json`, e o deploy publica os dois. Endereço do site em código, metadados,
`robots.txt`, `sitemap.xml` ou texto é sempre o novo.

## Versões

**Para lançar uma versão, siga o [RELEASES.md](RELEASES.md).** Em resumo: num PR,
`npm version 1.1.0 --no-git-tag-version`; depois do merge, crie a tag `v1.1.0` na `main` pelo
`git`, não pelo botão do GitHub. A release só registra a versão: o site já foi publicado no merge.
Tag com hífen (`v1.1.0-rc.1`) é ensaio e vira rascunho. Assistente de IA não cria tag sem pedido
explícito: uma tag `v*.*.*` na `main` publica uma versão.
