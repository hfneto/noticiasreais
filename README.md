# Notícias Reais

Notícias do dia com todos os lados, no estilo Ground News: quem cobriu (esquerda, centro, direita, imprensa estrangeira), como governo e oposição enquadram, pontos cegos e um resumo que separa fato, inferência e alegação em disputa.

- **App:** https://hfneto.github.io/noticiasreais/ (PWA: no iPhone, abra no Safari → Compartilhar → Adicionar à Tela de Início)
- **Conteúdo:** gerado por Routines do Claude Code seguindo o [CLAUDE.md](CLAUDE.md)
- **Vieses dos veículos:** [data/fontes.json](data/fontes.json), editável
- **Pedir uma busca (só o dono):** abra uma issue com título `busca: <assunto>`. A rotina só atende issues abertas pela conta `hfneto`. No site, o formulário de pedido aparece depois de abrir `#/dono` uma vez naquele navegador (abrir de novo desliga); para os demais leitores a aba Buscas procura nas edições já publicadas
- **RSS:** https://hfneto.github.io/noticiasreais/data/feed.xml (gerado junto com o índice; serve para newsletter do tipo RSS-para-e-mail)
- **Ajustes de publicação:** bloco `CONFIG` no começo do script de `index.html`: e-mail de contato, endereço de inscrição da newsletter e código do GoatCounter (contagem de visitas sem cookies). Campo vazio deixa o recurso desligado, e a página `#/sobre` só descreve o que estiver ligado
- **App Store:** ficha e roteiro em [ios/LOJA.md](ios/LOJA.md)
