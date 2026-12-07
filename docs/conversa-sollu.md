# Sollu Calçados — catálogo 2026 e prompts de pose

Resumo do trabalho feito em conversa com o Claude Code, para registro da Geex.

## 1. Catálogo único (HTML)

Arquivo: `catalogo-sollu-cliente-unico.html` (~12 MB), gerado a partir de `catalogo-sollu-pacote/index.html` pelo script `build_single2.py`.

Estrutura de navegação:
- Idioma (PT / EN / ES), depois **Índice** com três caminhos: **História**, **Catálogo** e **Contato**.
- **Catálogo**: barra de filtro multi-seleção por linha (42 linhas, com contagem por linha) e botão "Limpar".
- Clique no produto abre a **janela de zoom** (ficha do modelo): foto, ref, couro, cor, sola, tecnologia, "Copiar ref", WhatsApp e Anterior/Próximo. Teclas ← → e Esc funcionam.
- As páginas individuais de modelo foram removidas.
- **Contato**: WhatsApp, site, Instagram e sede.

Produtos: 559 extraídos do PDF "Catálogo Masculino – Maio 2026" (linha, ref, couro, cor, sola, tecnologia), mais os 4 modelos com fotos próprias (5 posições + humanizados). Total de 563 cards.

Fotos do PDF: recortadas, centralizadas em quadrado 540 px, fundo branco, WebP q72. Todas as 560 fotos extraídas já apontam o sapato para a direita. Uma foto foi descartada (ref 36803, linha ONE), porque era uma página-resumo e não a foto do produto.

Ferramentas usadas: PyMuPDF (`fitz`) para extrair texto e imagens do PDF, Pillow para o tratamento, Node para testar a lógica do app (render, filtro, zoom, idioma: 20 checagens, todas passaram).

Não foi feita verificação visual em navegador: o servidor local foi bloqueado no ambiente e o `file://` não carrega no navegador embutido.

## 2. Prompts de pose para geração de imagem

Padrão do catálogo: fundo branco liso, um único calçado, ponta para a direita (exceção indicada abaixo), luz suave de estúdio, mesma escala entre as poses, foto de referência anexada para manter o modelo.

Cinco poses por ref:

1. **Ponta** (macro, ponta para a direita).
2. **Par**: um sapato em 3/4 diagonal, ponta para a direita, e o outro deitado mostrando a sola inteira.
3. **Lateral**: perfil, câmera levemente abaixo do topo da sola, sapato inclinado ~10° em direção à câmera, sola inteira visível.
4. **Traseira** (zoom): só a parte externa do calcanhar e do contrafório; o interior não aparece; **ponta para a esquerda**, única pose fora do padrão de direção.
5. **Parte superior diagonal em zoom**: 35°, cabedal, gáspea e cadarço, nítidos.

Regra para as poses de produto (exceto a traseira): instrução de remover papéis, etiquetas e embalagens de dentro do calçado, e texto impresso no forro.

Arquivo gerado: `prompts_por_ref.csv` (separador `;`, colunas id, ref, linha, pose, prompt), com 2.815 linhas para 563 refs. Gerado por `gen_prompts_ref.py`.

Prompts de humanizado (H1 a H4, com modelo em uso) ficaram em arquivo separado, `prompts_poses_sollu.md`, e não entram no CSV.

## 3. Pendências em aberto

- Xtra Lite: o texto "[X]% mais leve" ainda não tem o valor real.
- Xtra Air: aparece no catálogo, mas precisa de confirmação de que existe no portfólio atual.
- Instagram: página de contato usa `@sollucalcados`, a confirmar.
- Ref 36803 (linha ONE): falta a foto correta.
- Logo de capa do PDF: foi usada a versão colorida com "AGRO" (Sollu AGRO). Confirmar se é a logo certa.
- Tecnologias: 5 fotos de tecnologia e 8 humanizados (slots h3 e h4) ainda não recebidos.
