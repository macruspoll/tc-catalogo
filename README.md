# tc-catalogo

Dados do catálogo digital da TC Atacadista (https://tcatacadista.netlify.app).

- `products.json`: tabela de preços + estoque já processados (categorias, ofertas, fracionado, "Sob encomenda").
  O site lê este arquivo ao abrir. Trocar este arquivo atualiza o catálogo sem novo deploy no Netlify.
- Gerado pelo script `build_catalog.py` (Inspira) a partir do PDF da tabela e da Posição Geral de Estoque.

Não coloque aqui dados de clientes ou pedidos: o repositório é público.
