#Processo de Instalação da SARndbox

Todo o processo de instalação da SARndbox em um computador, desde o Sistema Operacional, passando pelo *download* e instalação dos pacotes de software necessários, até a configuração do sistema é descrito aqui. Nesse processo, são utilizados: 

+ Sistema Operacional [Linux Mint 17.3 “Rosa” com interface MATE e arquitetura de 64 bits em Português do Brasil](http://blog.linuxmint.com/?p=2946) ;
+ [Vrui Vr Toolkit 3.1-004](https://github.com/projetosar/SARndbox) lançada em 12/14/2013, e o script do Ubuntu 14.04 denominado “Build-Ubuntu.sh”  ;
+ [Software para interface com o sensor “Kinect-2,8-002”] (https://github.com/projetosar/SARndbox);
+ [Software do sistema “SARndbox-1.6"](https://github.com/projetosar/SARndbox);

Recomenda-se utilizar esse conjunto de aplicativos, pois existem interdependências entre esses pacotes de software. Por exemplo, a versão 1.6 do software da SARndbox requer a versão “Kinect-2,8-002” e a versão “Vrui 3.1-004”.

Todo o processo de instalação, passo-a-passo, dos softwares listados é demonstrado ao longo dessa descrição. A fim de obter um resultado satisfatório, é importante que a sequência de passos estabelecida nesse manual seja rigorosamente obedecida.

##Instalação do Sistema Operacional
A instalação do sistema operacional deve ser feita em uma máquina real. Embora alguns sistemas executem bem em máquinas virtuais, o sistema da SARndbox possui funcionalidades que não podem ser executadas nesse tipo de ambiente.

O processo de instalação do Linux Mint não faz parte do escopo desse manual. Caso exista dúvida a respeito, existe uma descrição bastante detalhada disponível neste [site](http://pt.wikihow.com/Instalar-o-Linux-Mint).

##Instalação dos drivers de Vídeo
Uma vez instalado o Sistema Operacional, é preciso instalar os drivers de vídeo da NVidia. Para fazer isso, com a Área de Trabalho visível na tela, deve-se clicar na opção “Menu” (Figura 2 - 1º). Isso abre um Menu de opções. Nesse Menu, selecione a opção “Tudo” (ou All Applications) (Figura 2 - 2º).

