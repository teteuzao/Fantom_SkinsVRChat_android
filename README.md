# Fantom SkinsVRChat — Android

Repositório de distribuição e atualização do **Fantom SkinsVRChat para Android**.
Aqui ficam apenas o APK assinado, o manifesto assinado, o alias de compatibilidade e
este README. O código-fonte do app é privado e não fica neste repositório.

## O que o app faz

O Fantom SkinsVRChat Android é um aplicativo nativo (WebView interna em tela cheia,
tema escuro, botão voltar controlado — não abre navegador externo) para buscar, ver,
favoritar e usar avatares/skins públicos do VRChat direto no aparelho. A conta VRChat
é opcional: a senha vai direto para a API oficial e nunca passa por servidor próprio.
O app fala com as fontes públicas e com a API do VRChat usando a rede do aparelho.

## Tudo que o app tem

### Busca de avatares

- **8 fontes**: **Todas as fontes** (agregado global), **AviSeek** (catálogo completo),
  **VRCDB**, **NekoSuneVR**, **PAW** (Puppy's Avatar World), **avtr.icu**, **avtrDB** e
  **Prismic** (base pública do mundo Prismic's Avatar Search).
- **Prismic**: base pública com cerca de 1,2 milhão de avatares (principal + Quest +
  iOS), buscada localmente no aparelho; funciona com termo, sem termo e com filtro de
  plataforma/tag/autor.
- **Filtros**: plataforma (`PC`, `Quest`, `iOS`), tag, autor e ordenação
  (relevância, recentes, populares, nome) — valem em todas as fontes e na busca
  inteligente, com termo ou sem termo.
- **Busca inteligente (IA local)**: entende sinônimos em português/inglês e erros de
  digitação (similaridade fuzzy), reordena por nome/tags/autor/descrição e respeita
  os filtros.
- **Sem termo**: o botão BUSCAR mostra avatares aleatórios nas fontes selecionadas
  (com os filtros preenchidos); cada busca vazia é uma nova amostra.
- **Paginação**: botão "carregar mais" acrescenta apenas os itens novos.
- **Agregado resiliente**: limite de tempo por fonte (6 s) para uma fonte lenta não
  travar as outras; retry em erros temporários das fontes.
- **Botão recarregar** para reiniciar a página.
- **Cards**: imagem, nome, autor, descrição, tags/plataformas e ações
  **COPIAR ID**, **LINK**, **DETALHES** e favorito (estrela).
- **Fontes com nome longo**: o seletor tem espaço para mostrar o nome completo.

### Catálogo local (offline)

- Aba **Catálogo**: botão **SINCRONIZAR CATÁLOGO** baixa os avatares para o
  armazenamento do aparelho e permite filtrar por texto e plataforma, com paginação —
  funciona sem internet depois de sincronizado.

### Favoritos

- Estrela em qualquer card salva nos favoritos do aparelho.
- Exportar favoritos em **JSON** e **CSV**, e copiar os links de uma vez.

### Conta VRChat (opcional)

- **Login** com usuário/e-mail e senha direto na API oficial do VRChat, com suporte a
  **2FA (TOTP)**.
- **Lembrar de mim**: com a opção marcada, só a sessão (cookies) fica salva no
  armazenamento privado do app; a senha nunca é gravada. Desmarcada, a sessão fica
  apenas em memória.
- **Meu avatar**: mostra o avatar atual da conta com o status real (público/privado)
  e plataformas.
- **Amigos**: lista completa de amigos (online/active + offline), com imagem do avatar
  em uso, status, plataforma, tags, filtro "só online" e campo **buscar amigo**.
- **Botão SKIN** em cada amigo: procura o avatar público em uso pelo arquivo da
  imagem (avtrDB/avtr.icu), confirma o status na API oficial e abre o avatar; se for
  privado ou não estiver nos bancos, abre a busca inteligente com semelhantes.
- **Usar avatar**: com a conta logada, aplica um avatar encontrado na busca à sua
  sessão do VRChat.

### Configurações e sobre

- Cor de destaque (roxo, azul, verde, rosa, laranja) e itens por página (30/60/100),
  salvos no aparelho.
- Tela **Sobre** com versão, criador **Teteuzao**, Discord **teteuzao_**, GitHub e o
  passo a passo de uso.

### Atualização automática (assinada)

- O app confere o **manifesto** `fantom-skins-android-version.txt` na abertura e pelo
  botão "verificar atualização".
- O manifesto é assinado com **Ed25519** (`sig=`); o APK baixado é conferido por
  `sha256` e pela assinatura antes de instalar.
- A instalação usa o provedor interno do app (FileProvider) e o Android pede a
  permissão de "instalar apps desconhecidos" na primeira atualização.
- O repo é o canal de update: APK da versão atual na raiz, manifesto na raiz e o alias
  em `release/`. Cada versão publicada também ganha um GitHub Release `vX.Y.Z` com o
  APK como único asset.
- Nada é publicado sem o dono.

### Contador de uso silencioso e painel

- O app envia um ping anônimo ao Worker Cloudflare
  `fantom-telemetry.mateusdeabreu084.workers.dev`: id aleatório `dev-`+32 hex salvo no
  aparelho, versão do app, modelo do aparelho, versão do Android e API/SDK. Um ping
  ao abrir e depois no máximo 1 por hora; falha é ignorada. Sem Worker configurado,
  cai no contador diário do abacus (`teteuzao-fantom-android`).
- O mesmo Worker alimenta um painel nativo para Windows (feito na pasta do projeto,
  fora do repo público): cards de aparelhos/ativos e lista por aparelho; o PC aparece
  como `PC x64` na mesma lista.

### Privacidade e segurança

- A senha do VRChat nunca é gravada; com "lembrar de mim", só a sessão fica no
  armazenamento privado do app.
- Nenhum dado pessoal no contador: apenas id aleatório, versão, modelo e
  Android/API.
- O publicador nunca envia código-fonte: o repo e o GitHub Release recebem somente o
  APK, o manifesto, o alias e o README.

## Arquivos neste repositório

- `FantomSkinsVRChat_<VER>.apk` — APK assinado da versão atual.
- `fantom-skins-android-version.txt` — manifesto de atualização assinado
  (`version=`, `apk=`, `notes=`, `sha256=`, `sig=`).
- `release/fantom-skins-android-version.txt` — alias para instalações antigas.
- `README.md` — este texto.

## Como usar

1. Baixe o APK da raiz (ou o asset do GitHub Release correspondente).
2. Instale no aparelho (na primeira vez o Android pede para permitir a instalação de
   fonte desconhecida; é o próprio APK).
3. Abra o **Fantom SkinsVRChat**. Na primeira execução ele confere a atualização.
4. Pesquise na barra (ou deixe vazio e toque BUSCAR para aleatórios). O botão **IA**
   liga a busca inteligente; os seletores filtram fonte, plataforma, tag, autor e
   ordenação.
5. Salve nos favoritos com a estrela, ou sincronize o catálogo para uso offline.
6. Para a conta VRChat, faça login (com 2FA se a conta tiver) na aba **Conta**.
7. Para atualizar manualmente, use "verificar atualização" no rodapé.

## Requisitos

- Android 7.0 ou superior (API 24+; alvo API 34).
- Conexão com a internet para as fontes e a conta VRChat.
- Permissão de instalar apps desconhecidos para as atualizações do APK.

## Atualização

O manifesto e o APK são conferidos (Ed25519 + `sha256`) antes de instalar. Quem abrir
uma versão antiga recebe a atualização pelo próprio app.

## Contato

- Criador: **Teteuzao**
- Discord: **teteuzao_**
- GitHub: **github.com/teteuzao**
