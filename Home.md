Bem vindo ao Wiki do projeto ENEM do grupo ATP

## Receitas

Para gerar um PDF a partir de um arquivo markdown, usamos o pandoc:

`pandoc "Relatório 1 Grabiel .md" --to=pdf > "Relatório 1 Grabiel.pdf"`

Para re-gerar o livro:

`jb build enembook/ `


Para empurar o livro gerado para as páginas públicas no github pages (em https://atp.github.io/enem/)

`ghp-import -p -n -r atp enembook/_build/html/`


