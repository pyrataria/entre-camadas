# Entre Camadas — estrutura do acervo

## Arquivos principais

- `index.html`: interface do site.
- `catalogo.json`: lista das histórias disponíveis.
- `livros/`: pasta com os textos de cada história.

## Como adicionar uma história

1. Crie uma pasta dentro de `livros/`, usando um identificador simples, sem espaços ou acentos. Exemplo: `livros/servos-das-cidades/`.
2. Coloque nela dois arquivos: `nivel-1.md` (a história) e `nivel-2.md` (a explicação da história).
3. Acrescente um objeto ao array de `catalogo.json`, por exemplo:

```json
[
  {
    "titulo": "Servos das Cidades",
    "apresentacao": "Duas cidades, dois serviços",
    "descricao": "Na vida do homem, escolhas são tomadas.",
    "id": "servos-das-cidades"
  }
]
```

O único metadado editorial obrigatório é `titulo`. `apresentacao` e `descricao` são opcionais. `id` também é opcional: quando omitido, é gerado a partir do título. Se usar `id`, ele define o nome da pasta padrão dos textos.

Por padrão, o site procura os arquivos em `livros/ID/nivel-1.md` e `livros/ID/nivel-2.md`. Se desejar usar outros caminhos, informe os campos `nivel1` e `nivel2` no mesmo objeto do catálogo. Exemplo:

```json
{
  "titulo": "Outra história",
  "nivel1": "textos/outra-historia/superficie.md",
  "nivel2": "textos/outra-historia/profundezas.md"
}
```

Se dois livros tiverem o mesmo título, informe um `id` diferente para cada um.

## Markdown aceito

O leitor reconhece títulos (`#`, `##`, `###`), parágrafos, negrito, itálico, links, imagens, citações (`>`), listas, linhas divisórias e blocos de código. Não é necessário criar capítulos.

## Publicação e teste

Envie a pasta do projeto ao repositório do GitHub Pages mantendo a estrutura. O site carrega `catalogo.json` e os arquivos `.md` por `fetch`, portanto precisa ser aberto por um servidor web (GitHub Pages, por exemplo). Abrir o `index.html` diretamente como arquivo local no Android/Chrome (`content://` ou `file://`) normalmente bloqueia essas requisições. Para testar no computador, use um servidor local, por exemplo `python -m http.server 8000`, e abra `http://localhost:8000`.

O progresso dos níveis continua sendo salvo localmente no navegador e não é sincronizado entre dispositivos.
