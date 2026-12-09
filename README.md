# Linktree — Bryan Moreira

Página única com todos os meus links (X, LinkedIn, YouTube, Instagram, GitHub e e-mail), para colocar na bio das redes sociais.

É um site **estático**: só HTML e CSS, sem servidor, banco de dados ou dependências.

## Estrutura

| Arquivo | Função |
|---|---|
| `index.html` | Conteúdo da página: foto, nome e botões de link |
| `style.css` | Visual: cores, tamanhos e animações |

## Como ver localmente

Abra o `index.html` no navegador (duplo clique) ou rode um servidor simples:

```powershell
python -m http.server 8080
```

Depois acesse `http://localhost:8080`.

## Como editar

- **Adicionar ou trocar um link:** copie um bloco `<a ...>...</a>` dentro de `<nav class="links">` no `index.html` e mude o `href` e o texto.
- **Mudar as cores:** altere as variáveis no topo do `style.css` (`--fundo`, `--destaque` etc.).
- **Foto:** hoje vem de `https://github.com/BryancMoreira.png`. Para usar outra, salve a imagem na pasta (ex.: `foto.jpg`) e troque o `src` da tag `<img>`.

## Como publicar (GitHub Pages, grátis)

1. Criar um repositório no GitHub (ex.: `links`) e enviar estes arquivos.
2. No repositório: **Settings → Pages → Branch: `main` / pasta `/ (root)` → Save**.
3. Em cerca de 1 minuto o site fica em `https://bryancmoreira.github.io/links/`.
4. Colocar esse endereço na bio das redes.

Domínio próprio (opcional): em **Settings → Pages → Custom domain**, depois de registrar o domínio.
