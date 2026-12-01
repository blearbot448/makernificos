# Site Makernificos

Arquivos: `index.html` (site) e `assets/Robo_Naciona.glb` (modelo 3D original, sem alterações).

## Publicar no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie todo o conteúdo desta pasta (inclusive `assets` e `.nojekyll`) para a raiz do repositório.
3. Em Settings > Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
4. Abra o endereço que o GitHub mostrar.

## Testar no computador
O modelo 3D não carrega abrindo o `index.html` direto. Na pasta, rode `python3 -m http.server` e abra http://localhost:8000.

## Editar
Dados (equipe, conquistas, galeria) ficam no início do script em `index.html`.
