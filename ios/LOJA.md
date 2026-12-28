# Ficha da App Store e roteiro de envio

Tudo o que o App Store Connect pede, pronto para copiar. Os limites de caracteres já foram conferidos.

## Antes de enviar

- [ ] Publicar o site com a página `#/sobre` (o PR que trouxe este arquivo). A URL de privacidade e a de suporte apontam para ela.
- [x] E-mail público de contato em `CONFIG.contato` (`index.html`): aparece na página `#/sobre` e nos links "Apontar um erro".
- [ ] Rodar `xcodegen` em `ios/` (o projeto ganhou um arquivo novo, `Shared/PrivacyInfo.xcprivacy`, e a condição `DONO` no build Debug).
- [ ] Conferir no iPhone, com o build **Release**, que a aba Buscas não mostra "Pedir pesquisa" e que Mais não mostra "Pedir buscas".

## Informações do app

| Campo | Valor |
|---|---|
| Nome (30) | `Notícias Reais` |
| Nome, se o primeiro estiver tomado (30) | `Notícias Reais: Todos os Lados` |
| Subtítulo (30) | `Todos os lados de cada notícia` |
| Categoria principal | Notícias |
| Categoria secundária | Referência |
| Preço | Grátis |
| Disponibilidade | Brasil e demais países |
| URL de privacidade | `https://hfneto.github.io/noticiasreais/#/sobre` |
| URL de suporte | `https://hfneto.github.io/noticiasreais/#/sobre` |
| URL de marketing | `https://hfneto.github.io/noticiasreais/` |
| Copyright | `2026 <seu nome ou razão social>` |

**Palavras-chave (100, sem espaço depois da vírgula; não repita palavras do nome):**

```
jornal,política,brasil,viés,checagem,fatos,imprensa,esquerda,direita,mídia,manchetes,mundo,economia
```

**Texto promocional (170):**

```
Uma edição por dia com as notícias que importam. Veja quem cobriu cada história, como governo e oposição enquadram e o que é fato, opinião ou alegação em disputa.
```

**Descrição:**

```
Notícias Reais mostra todos os lados de cada notícia.

Toda manhã sai uma edição com 8 a 12 histórias do Brasil e do mundo. Para cada uma, você vê:

• QUEM COBRIU: matérias de veículos de esquerda, centro e direita, lado a lado, com link para ler cada uma no site original.
• PONTOS CEGOS: histórias que só um lado do espectro está cobrindo.
• GOVERNO × OPOSIÇÃO: como cada campo enquadra o mesmo fato.
• FATO, OPINIÃO OU DISPUTA: o que foi confirmado por duas ou mais fontes independentes, o que é interpretação de alguém e o que circula sem se sustentar, com link para as agências de checagem.
• A VISÃO DE FORA: como a imprensa estrangeira trata o assunto.

Também tem:

• Widget com a manchete do dia e a cobertura por lado.
• Aviso diário no horário que você escolher.
• Histórias salvas para ler sem internet.
• Busca nas edições anteriores.
• Lista aberta dos veículos, com o viés e o dono de cada um.

COMO É FEITO
Os resumos e as classificações são escritos por inteligência artificial a partir de matérias publicadas por mais de 80 veículos, seguindo um método editorial fixo e público. Podem conter erros: as matérias originais estão sempre linkadas, e toda história tem um link para apontar correções.

SEM CADASTRO, SEM ANÚNCIO
O app não pede conta, não tem anúncios e não coleta dados.
```

**Novidades desta versão (1.0):** `Primeira versão.`

## Privacidade do app (questionário "App Privacy")

Responda **"Não, não coletamos dados deste app"**. É verdade enquanto o app não tiver login, anúncios nem medição própria: ele só baixa os JSONs do site. Os números de downloads e uso vêm do próprio App Store Connect (aba Análise), sem código no app.

Se um dia entrar assinatura, login ou medição, este questionário e a página `#/sobre` precisam mudar antes do envio.

## Classificação etária

Responda o questionário com o que um noticiário traz: referências a violência realista, temas adultos, álcool e drogas, todas como **"pouco frequente ou moderado"**; armas (o questionário conta simples referências, e a maioria das edições cita armas, mísseis ou drones) como **"frequente"**; o resto como "nenhum". Acesso irrestrito à web: **não** (o app só abre links de matérias). O resultado fica em 13+ na maioria dos países (14 no Brasil), a mesma faixa de outros apps de notícias.

## Capturas de tela

A Apple exige pelo menos uma captura do iPhone de tela média com Dynamic Island, de 6,1" ou 6,3" (1179 × 2556 ou 1206 × 2622). A tela grande, de 6,9" (1320 × 2868), é opcional. Confira sempre a [tabela da Apple](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications), que muda a cada geração.

O **iPhone Duo** tem dois conjuntos próprios: tela externa (1398 × 2034) e tela interna (2007 × 2853), em pé ou deitadas. Eles passam a ser obrigatórios em abril de 2027 para apps compilados com o SDK do iOS 27.1 ou mais novo.

1. No Xcode, rode o app num simulador de iPhone Pro de 6,3" e, para o Duo, no simulador **iPhone Duo** fechado e aberto.
2. Abra cada tela abaixo e tire a captura com `⌘S` no simulador, ou `xcrun simctl io booted screenshot ~/Desktop/01-hoje.png`.

| # | Tela | O que mostrar |
|---|---|---|
| 1 | Hoje | O feed com as barras de espectro |
| 2 | História, topo | Título, lide e bloco de Fatos |
| 3 | História, cobertura | Barra, ponto cego e lista de matérias por lado |
| 4 | História, "Em disputa" | Uma alegação com rótulo e checagem |
| 5 | Pontos cegos | A seção filtrada |
| 6 | Widget | Tela de Início com o widget médio |

Use uma edição sem manchete sensível na primeira captura. Não ponha moldura nem texto que cite outras marcas.

## Notas para a revisão (App Review Information)

Cole em "Notes" (em inglês, que é como a equipe de revisão lê):

```
Notícias Reais is a Brazilian news-comparison app. No account or login is required; all features are available on first launch.

Content: each day the app downloads a JSON edition from our own site (hfneto.github.io/noticiasreais). For each story it shows our own short summary plus the original headlines and links from many news outlets, grouped by editorial leaning. Tapping an article opens the publisher's own website in Safari; we do not reproduce article bodies.

AI disclosure: summaries and classifications are generated by AI following a fixed, public editorial method. This is disclosed in the feed, on every story, under More > "Como funciona", and on the privacy page. Every story has a "report an error" link.

There is no user-generated content, no ads, no in-app purchases and no data collection. Notifications are local (scheduled on device).
```

Preencha também nome, telefone e e-mail de contato da revisão. Conta de demonstração: não se aplica.

## Roteiro de envio

1. `cd ios && xcodegen`
2. Em `project.yml`, `CURRENT_PROJECT_VERSION` precisa ser maior que o da última compilação enviada (a Apple recusa número repetido na mesma versão).
3. Archive e upload (seção 4 do `README.md`, pelo Xcode ou pelo Terminal).
4. App Store Connect → o app → **Distribuição** → versão 1.0: preencha os campos acima, envie as capturas e escolha o build.
5. Responda Privacidade do app e Classificação etária.
6. **Adicionar para revisão** → **Enviar**. A primeira revisão costuma levar de 1 a 3 dias.

## O que pode dar rejeição

- **Contato fraco (diretriz 1.5):** a página `#/sobre` precisa mostrar o e-mail de contato; confira antes de enviar.
- **Conteúdo de terceiros (5.2):** o app só mostra manchete e link, e abre a matéria no site do veículo. Está nas notas acima.
- **Nome parecido com outro app:** use o nome alternativo.
- **Marcas de terceiros:** não cite "Ground News", "AllSides" nem nomes de jornais na ficha ou nas capturas de marketing.
