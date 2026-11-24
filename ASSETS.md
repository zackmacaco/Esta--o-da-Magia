# Assets — Estação da Magia

## Logo fornecida
- Original preservado em: `logo.png` (raiz desta pasta).
- Cópia com extensão compatível com o conteúdo real: `assets/logo-original.jpg`.
- Verificação técnica: o arquivo chamado `logo.png` contém JPEG, resolução 1080 × 1080. Não sobrescrever nem renomear o original. Usar a cópia JPG ou gerar uma versão WebP otimizada para o site.
- Texto e elementos visuais da marca: “Estação da Magia”, arco-íris, estrelas, nuvens, coelhinho e locomotiva.
- Não redesenhar a logo nem usar uma versão gerada por IA como se fosse o original.

## Referências de fotos publicadas pelo próprio buffet
Página que replica publicações do estabelecimento:
https://www.findglocal.com/BR/Sorocaba/102658971122124/Esta%C3%A7%C3%A3o-da-Magia-Buffet

1. Publicação de 16/06/2026 — montagem de decoração de aniversário, com a identificação “Festa de um ano da Gabriela” e @estacaodamagiabuffet:
   https://img4.findglocal.com/859/191/1702040798591911.jpg
2. Publicação de 22/03/2026 — painel de decoração em tons pastel com balões:
   https://img5.findglocal.com/346/406/1619985923464066.jpg

**Limitação verificada:** tentativa de obter esses dois arquivos diretamente para `assets/photos/` recebeu HTTP 403. Não contornar bloqueio, autenticação ou proteção do site. Não usar fotografias de concorrentes nem imagens de busca que apenas pareçam semelhantes.

Se as imagens estiverem acessíveis por navegação pública normal no perfil oficial do Instagram ou na página pública do buffet, o Copilot pode selecionar poucas imagens do próprio estabelecimento e incluí-las apenas na prévia local, registrando a URL de origem. Se não estiverem acessíveis, não inventar fotos: criar uma composição de marca/ilustração vetorial decorativa e deixar a galeria real claramente pendente. Não enviar mídia a serviços externos.

## Direitos e publicação
- A prévia é local e demonstrativa. As imagens públicas ainda precisam de aprovação explícita do estabelecimento antes de qualquer publicação/uso comercial.
- Não publicar fotos de convidados ou crianças sem autorização apropriada.
- Não usar a arte promocional de 07/08/2026: contém preço e condições antigas.
- Registrar em `ASSETS.md` qualquer imagem adicional, origem, URL e condição de uso.

## Recursos criados para a prévia local
- `index.html` usa `assets/logo-circulo.webp`, derivada da logo fornecida, em tamanho reduzido no cabeçalho; o hero é conduzido pela fotografia da decoração.
- `assets/photos/decoracao-publicacao-oficial.jpg` é uma cópia local otimizada de uma foto publicada pelo perfil oficial do buffet: https://www.instagram.com/p/DgFL8A6hbZf/. A imagem mostra uma decoração, sem pessoas identificáveis. Uso apenas na prévia local; confirmar autorização antes de qualquer publicação.
- `assets/locomotiva-brincadeiras.svg`, `assets/brincadeiras-movimento.svg`, `assets/brincadeiras-jogos.svg` e `assets/area-baby.svg` são ilustrações vetoriais originais. Representam o conceito da marca e as atrações confirmadas; não são fotografias nem reproduções fiéis do salão ou dos brinquedos. A página usa essas artes para dar cenas visuais às atrações, sempre identificadas como ilustrações.
- assets/og-image.jpg é o banner Open Graph final (1200 × 630), com a logo, cores da marca e a fotografia de decoração já presente na prévia. O HTML usa a URL HTTPS absoluta para os rastreadores de WhatsApp e redes sociais. A arte SVG/PNG anterior não é mais referenciada nos metadados.
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `assets/icon-192.png` e `assets/icon-512.png` são ícones vetoriais/bitmap feitos para esta prévia e inspirados na marca.
- As duas URLs da FindGlocal seguem inacessíveis por bloqueio 403 e não foram contornadas. Não foram usadas fotos de concorrentes nem imagens com convidados identificáveis. Confirmar autorização da foto oficial antes de qualquer publicação.
