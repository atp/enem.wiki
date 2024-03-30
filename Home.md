Bem vindo ao Wiki do projeto ENEM do grupo ATP

## Receitas

Para gerar um PDF a partir de um arquivo markdown, usamos o pandoc:

`pandoc "Relatório 1 Grabiel .md" --to=pdf > "Relatório 1 Grabiel.pdf"`

Para re-gerar o livro:

`jb build enembook/ `


Para empurar o livro gerado para as páginas públicas no github pages (em https://atp.github.io/enem/)

`ghp-import -p -n -r atp enembook/_build/html/`

Para rodar o servidor Voila no diretório `~/voila` no home do Ewout:

`(base) ewout@edustats:~/voila$ voila  --Voila.ip='0.0.0.0' .`

Este diretório contem outros arquivos e diretórios linkados para repos:

```
(base) ewout@edustats:~$ ls -lah voila
total 12K
drwxr-xr-x  3 ewout ewout 4,0K Fev 22 16:54 .
drwxr-x--x 93 ewout ewout 4,0K Fev 21 01:05 ..
lrwxrwxrwx  1 ewout ewout   19 Fev 22 16:54 enem -> ../enem_atp/public/
lrwxrwxrwx  1 ewout ewout   34 Jan 18 22:05 histescolar.ipynb -> ../uspdisc/histescolar-voila.ipynb
```

de modo que podemos configurar certos diretórios como sendo "públicos" e os notebooks neste diretórios estarão disponíveis para o público em https://voila.atp.usp.br/ 




