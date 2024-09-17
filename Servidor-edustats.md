O servidor que roda o hub.atp.usp.br e o rstudio.atp.usp.br foi atualizado em setembro de 2024. Neste servidor, denominado `edustats1` o usuário root roda os serviços Jupyterhub e RStudio. Um outro servidor, `gateway`, tem um IP público e encaminha tráfego a estes serviços via `haproxy`. Algumas anotações:

### Características do servidor `edustats1`
É um VM na [nuvem USP](https://internuvem.usp.br/client/). Atualmente há
* 8 vCPU, 32GB RAM
* Debian 12
* Node / npm instalado com nvm: 
```shell
edustats1 ~ $ nvm current
v22.8.0
```
* python3.11 e R4.4 instalados via apt, mas com poucos pacotes. 
* Pacotes do R instalados via apt, em `/usr/lib/R/library/`:
```
edustats1 ~ $ ls /usr/lib/R/library/
base  class    codetools  datasets  graphics   grid        lattice  Matrix   mgcv  nnet      rpart    splines  stats4    tcltk  translations
boot  cluster  compiler   foreign   grDevices  KernSmooth  MASS     methods  nlme  parallel  spatial  stats    survival  tools  utils
```
* Pacotes de Python instalado via apt






