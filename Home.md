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

Após atualizar o R no servidor edustats, é preciso instalar novamente algumas bibliotecas do R não-globais, localmente no ambiente do seu  usuário. Neste caso, deve rodar:

```
import rpy2
import rpy2.robjects as robjects
from rpy2.robjects import pandas2ri
from rpy2.robjects.packages import importr
import os

utils = importr('utils')
base = importr('base')

# descomentar após uma atualização do R
utils.install_packages('mirt')
utils.install_packages('mirtCAT')

mirt = importr('mirt')
mirtcat = importr("mirtCAT")
```





