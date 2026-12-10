# Deploy Viralizei — arquivos fora do artefato

Estes arquivos NÃO vêm do artefato `viralizei-agora`; foram gerados por script a
partir das capas embutidas no index.html (2026-12-09) e precisam ser enviados
junto em todo deploy, senão os links compartilhados perdem a miniatura.

- `og-image.jpg` — imagem de compartilhamento da home (logo oficial, 1200x630).
  Referenciada pela og:image / twitter:image do index.html.
- `og/<id>.jpg` — capa de cada matéria em 1200x630 (fundo desfocado quando a
  capa original é vertical). Referenciada pelas páginas de compartilhamento.
- `materia/<id>.html` — página estática de compartilhamento de cada matéria,
  com as tags Open Graph/Twitter da notícia e redirecionamento para
  `/#/materia/<id>`. O GitHub Pages serve `materia/<id>.html` na URL limpa
  `/materia/<id>`, que é a URL que os botões de compartilhar do site usam.
  Robôs de WhatsApp/Facebook/Telegram não enxergam o `#` da SPA, por isso
  essas páginas existem.

Regenerar (se uma matéria nova entrar ou uma capa mudar):
  python3 — extrair `foto` (data URI) de cada artigo em index.html, gerar a
  versão 1200x630 em `og/` e a página em `materia/`. Ver `~/memory/2026-12-09.md`
  (bloco "Miniaturas de compartilhamento") para o procedimento.

Upload via navegador do celular (sessão do GitHub ativa): raiz (index.html,
sitemap.xml, og-image.jpg), pasta `og/` (26 arquivos), pasta `materia/`
(26 arquivos). Não apagar `og/` nem `materia/` do repositório.
