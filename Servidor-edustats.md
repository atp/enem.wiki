O servidor que roda o hub.atp.usp.br e o rstudio.atp.usp.br foi atualizado em setembro de 2024. Neste servidor, denominado `edustats1` o usuário root roda os serviços Jupyterhub e RStudio. Um outro servidor, `gateway`, tem um IP público e encaminha tráfego a estes serviços via `haproxy`. Algumas anotações:

### Características do servidor `edustats1`
É um VM na [nuvem USP](https://internuvem.usp.br/client/). Atualmente há
* 8 vCPU, 32GB RAM
* Debian 12
* Três discos em `/var/dados1` (100GB), `/var/dados2` (500GB) e `/var/dados3` (1,5TB). Por agora no dados1 e dados2 tem os home dos usuários e em dados3 tem microdados comuns (do inep, pisa, etc.) 
* Node / npm instalado com nvm: 
```shell
edustats1 ~ $ nvm current
v22.8.0
```
* python3.11 e R4.4 instalados via apt, mas com poucos pacotes. Outros pacotes foram instalados usando `pip` (num venv) e `install.packages()` respectivamente (veja abaixo). Para instalar pacotes somente para seu usuário, veja abaixo para [R](#r) ou [Python](#python)
* Pacotes do R instalados via apt, em `/usr/lib/R/library/`:
```
edustats1 ~ $ ls /usr/lib/R/library/
base  class    codetools  datasets  graphics   grid        lattice  Matrix   mgcv  nnet      rpart    splines  stats4    tcltk  translations
boot  cluster  compiler   foreign   grDevices  KernSmooth  MASS     methods  nlme  parallel  spatial  stats    survival  tools  utils
```
* Outros pacotes R foram instalado via o terminal R (conta root) com `install.packages`:
```
 edustats1 ~ $ ls /usr/local/lib/R/site-library/
audio      callr       Deriv     fansi         generics     htmltools  listenv   mirt        pkgbuild   promises       rematch2     R.utils      sourcetools  vegan
base64enc  cli         desc      fastmap       globals      httpuv     lpSolve   mirtCAT     pkgconfig  ps             rlang        sass         testthat     waldo
beepr      commonmark  diffobj   fontawesome   glue         jquerylib  magrittr  parallelly  pkgload    R6             R.methodsS3  sessioninfo  tibble       withr
brio       crayon      digest    fs            GPArotation  jsonlite   markdown  pbapply     praise     rappdirs       R.oo         shiny        tidyselect   xfun
bslib      curl        dplyr     future        gridExtra    later      memoise   permute     processx   Rcpp           rprojroot    SimDesign    utf8         xtable
cachem     dcurver     evaluate  future.apply  gtable       lifecycle  mime      pillar      progressr  RcppArmadillo  RPushbullet  snow         vctrs
```
* Pacotes de Python instalado via apt, veja `dpkg -l | grep python3`
* Mas Jupyterhub, Jupyterlab e a maior parte do stack científico (`numpy`, `pandas`, etc. etc. ) foi instalado num venv:
```
python3 -m venv /srv/jupyterhub
source bin/activate
pip install -U xxx
```
* O Jupyterhub, Jupyterlab etc. estão rodando neste virtual environment que deve ser ativado com Jupyterhub rodando (`jupyterhub -f /etc/jupyterhub/jupyterhub_config.py`) cada vez quando o servidor é rebooted.

* Git, Pandoc e Texlive instalado via apt

### Após rebootar o servidor
O Rstudio é instalado como serviço do systemd, mas estamos rodando o Jupyterhub sem ser um serviço oficial do systemd, então é preciso rodar novamente o serviço num screen:
```
screen
cd /srv/jupyterhub
source bin/activate
jupyterhub -f /etc/jupyterhub/jupyterhub_config.py
```

Para deixar o Voila rodar os notebooks em `ewout@edustats1:~/voila`:
```
cd ~/voila
ewout@edustats1:~/voila$ source /srv/jupyterhub/bin/activate
voila  --no-browser --Voila.ip='0.0.0.0' .
```
E isso deve levantar um serviço no `http://edustats1:8866/` (que é onde o `haproxy` no `gateway` vai encaminhar requisições para https://voila.atp.usp.br.

### Instalando pacotes de R ou Python no seu próprio home

#### R
Pacotes podem ser instalado usando o interface do RStudio, ou num console R usando
```
install.packages("nome-do-pacote")
```
Eles ficarão no seu home, no diretório `home/user/R/x86_64-pc-linux-gnu-library/4.4/

#### Python
##### Usando um `venv`
No terminal do hub.atp.usp.br está trabalhando no venv Jupyterhub e não vai poder usar simplesmente o `pip`:
```
ewout@edustats1:/var/dados2/home/ewout/idd$ pip install -U pymer4 --user
ERROR: Can not perform a '--user' install. User site-packages are not visible in this virtualenv.
```
Mas de qualquer maneira, é melhor (mais limpo, mais fácil de manter e mais reprodutível) usar um outro venv para instalar os pacotes que precisa para seu projeto. Primeiro, mude para o diretório do seu projeto e crie o venv:
```
python3 -m venv iddenv
source iddenv/bin/activate
pip install -U pip
pip install -U ipykernel
python3 -m ipykernel install --user --name=iddenv
```
É interessante colocar o diretório do venv no .gitignore do repositório. Após ativar, use pip para se auto-atualizar e instalar `ipykernel`, necessário para o passo seguinte, que deixe o venv visível para os notebooks em Jupyterlab. 

Agora pode instalar os pacotes e usar com um notebook com o kernel que criou acima. E.g.
```
pip install -U pymer4
```
Pode fechar o terminal, e os notebooks com este kernel vão continuar funcionar. Mas lembre que para instalar outros pacotes, vai ser que ativar o venv: `source iddenv/bin/activate`

Para remover o kernel e o venv:
```
jupyter kernelspec list
jupyter kernelspec uninstall iddenv
deactivate (se o venv estava ativo)
rm -rf iddenv
```
##### No terminal do servidor
Fora do ambiente Jupyterhub pode usar pip install --user para instalar pacotes:
```

```






