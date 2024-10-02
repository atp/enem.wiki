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

Novos arquivos com microdados liberados pelo INEP:
```
wget --no-check-certificate https://download.inep.gov.br/microdados/microdados_enem_2023.zip
unzip microdados_enem_2023.zip 
cd DADOS
iconv -f iso-8859-1 -t utf-8 ITENS_PROVA_2023.csv > ITENS_PROVA_2023-utf8.csv
```

Atualização de somente um arquivo (de vez em quando o INEP atualize alguns arquivos dos [microdados](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem)). 

Veja a 2a resposta em https://unix.stackexchange.com/questions/14120/extract-only-a-specific-file-from-a-zipped-archive-to-a-given-directory para como extrair um único arquivo de um zip.
```
wget https://download.inep.gov.br/microdados/microdados_enem_2009.zip
unzip -l microdados_enem_2009.zip (listar conteúdo)
unzip -j microdados_enem_2009.zip "DADOS/ITENS_PROVA_2009.csv" (só extrair 1 arquivo)
```


Após atualizar o R no servidor edustats, é preciso instalar novamente as bibliotecas do R não-globais, aqueles que instalou localmente no ambiente do seu  usuário. Veja [aqui](wiki/Servidor-edustats#r).





