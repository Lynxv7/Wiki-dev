# WikiDev

Enciclopédia educacional sobre HTML, CSS e JavaScript, criada para o desafio Recriando Wikipedia da Formação HTML da DIO.

## Objetivo
Praticar estrutura de páginas, HTML semântico, acessibilidade e navegação por links. O layout de três regiões foi inspirado no [repositório da DIO](https://github.com/digitalinnovationone/trilha-html-modulo-3), mas o código e as ilustrações deste projeto foram escritos para esta versão.

## Executar
Abra a pasta que contém `index.html` no VS Code e execute `py -m http.server 8000` (Windows) ou `python3 -m http.server 8000` (Linux/macOS). Acesse http://localhost:8000. Também é possível abrir `index.html` diretamente: não há módulos, dependências ou requisições de dados.

## Estrutura
- `index.html`: artigo HTML
- `css.html`: artigo CSS
- `javascript.html`: artigo JavaScript
- `assets/css/style.css`: estilos compartilhados e responsividade
- `assets/img/`: diagramas SVG próprios

## Acessibilidade
O projeto usa regiões semânticas, hierarquia de títulos, textos alternativos, tabelas com legendas e cabeçalhos, link para pular ao conteúdo, navegação nativa por teclado, foco visível, indicação de página atual e idioma declarado. Não substitui uma auditoria completa com leitores de tela.

## Publicação
Crie um repositório vazio chamado `wikidev`. Na pasta que contém `index.html`:

```sh
git init
git add .
git commit -m "feat: create accessible web encyclopedia"
git branch -M main
git remote add origin https://github.com/Lynxv7/wikidev.git
git push -u origin main
```

No GitHub, configure Settings → Pages → Deploy from a branch → main → / (root).

## Referências
- [Repositório-base DIO](https://github.com/digitalinnovationone/trilha-html-modulo-3)
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
- [W3C WAI](https://www.w3.org/WAI/)
