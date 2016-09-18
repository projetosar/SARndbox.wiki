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
Uma vez instalado o Sistema Operacional, é preciso instalar os *drivers* de vídeo da NVidia. Para fazer isso, com a Área de Trabalho visível na tela, deve-se clicar na opção “Menu” (Figura 2 - 1º). Isso abre um Menu de opções. Nesse Menu, selecione a opção “Tudo” (ou *All Applications*) (Figura 2 - 2º).

![Figura 2: Menu para instalação dos drivers de vídeo](https://github.com/projetosar/images/blob/master/passo1.png)

No menu que é apresentado (Figura 3), utilize a barra de rolagem para visualizar outras opções. Encontre e selecione a opção “Gerenciador de Drivers” (*Driver Manager*).

![Figura 3: Seleção de Menu para Instalação de *Drivers* de vídeo](https://github.com/projetosar/images/blob/master/passo2.png)

Após a seleção, será solicitado que se forneça a senha do usuário “root” (definida na instalação do Sistema Operacional). Uma vez que a senha é introduzida, é apresentado um painel com uma lista de drivers disponíveis para instalação (Figura 4).

![Figura 4: Interface para Instalação dos Drivers de Vídeo](https://github.com/projetosar/images/blob/master/passo3.png)

Selecione o driver binário Nvidia recomendado e em seguida no botão “Aplicar alterações” (*Apply Changes*). Aguarde a instalação e reinicie o computador. Isso conclui a instalação dos drivers da placa de vídeo.

##Criação das Teclas de Atalho

Uma vez que os drivers de vídeo estão instalados, recomenda-se atribuir teclas de atalho para alternar as janelas da aplicação entre os modos de tela cheia (*full screen*) e de janela.

Para isso, no Menu apresentado na Figura 5, selecione as opções “Centro de Controle”, “Atalhos de teclado”. Alternativamente, pode-se inserir o texto “atalho” na caixa de pesquisa que é apresentada ao abrir o Menu principal, como mostra a Figura 5.

![Figura 5: Acesso ao Menu "Atalhos de Teclado"](https://github.com/projetosar/images/blob/master/atalhoo.png)

Ao selecionar a opção de Atalhos, uma nova janela é apresentada (Figura 6). Nessa janela, localize a opção “Gerenciador de Janela” (*Window Management*), e depois “Alternar o modo de tela cheia”.

![Figura 6: Interface para Definição de Teclas de Atalho](https://github.com/projetosar/images/blob/master/atalho2.png)

Uma vez selecionada essa opção, atribua um novo atalho, por exemplo Ctrl+Alt+F. Essa combinação de teclas irá fazer uma aplicação em modo janela alternar para tela cheia, ou vice-versa.

Embora a combinação de teclas é opcional, ou seja, cada usuário pode selecionar quais teclas devem ser pressionadas de acordo com sua conveniência, será considerada a combinação Ctrl+Alt+F nesse guia.

##Instalação do Software SARndbox e Dependências

Os passos a seguir descrevem como proceder para instalar o software da SARndbox, e dos demais pacotes de software utilizados para que sua execução ocorra sem problemas. É importante que o usuário a fazer essa instalação seja administrador do sistema (“root”).

Inicialmente, abra uma janela do terminal e digite precisamente os comandos a seguir (em caso de dúvida, recortar e colar diretamente deste manual, uma linha de cada vez). O símbolo “∼” é uma abreviação para o diretório home do usuário.

```shell
cd ~
git clone https://github.com/projetosar/SARndbox.git
cd SARndbox
mv Build-Ubuntu.sh ..
```
Estes comandos são utilizados para fazer download dos arquivos que serão utilizados para instalação dos softwares Vrui, Kinect e SARndbox. Uma vez que essas instruções tenham concluído sua execução, deve-se proceder com os comandos:

```shell
cd ~
bash Build-Ubuntu.sh
```

Ao executar a instrução da linha 2, será solicitada a senha do usuário para instalar bibliotecas de pré-requisitos e então implantar o Vrui VR toolkit. Isso pode demorar um pouco e, ao final da execução, deve ser apresentada uma janela contendo um globo terrestre em movimento.

Se a janela não aparecer, significa que ocorreu algum erro na instalação. Os erros podem ser diversos, sendo que os mais comuns são:

+ a placa de vídeo não é adequada;
+ existe dependência de alguma biblioteca, ou seja, é preciso instalar alguma biblioteca exigida pelo Vrui;
+ o *driver* da placa de vídeo foi instalado, porém o computador não foi reiniciado.
+ o computador não está conectado à internet

Se não ocorrer nenhum erro, ou seja, a janela contendo o globo terrestre apareceu, então essa janela pode ser fechada e, novamente no terminal, os seguintes comandos devem ser digitados,para que seja instalado o software que faz a comunicação com o sensor Kinect:

```shell
cd ~/SARndbox/
mv Kinect-2.8-002.tar ~/src/
cd ~/src
tar xfz Kinect-2.8-002.tar
cd Kinect-2.8-002
make
make install
make installudevrule
```

Finalmente, deve-se instalar o software da SARnbox, digitando as seguintes instruções no terminal:
```shell
cd ~/SARndbox
mv SARndbox-1.6.tar ~/src/
cd ~/src
rm ~/SARndbox/ -rf
tar xfz SARndbox-1.6.tar
cd SARndbox-1.6
make
```

Após a instalação, todos os utilitários e aplicativos de suporte (RawKinectViewer e KinectViewer) estarão instalados em ∼/Vrui-3.1/bin e os utilitários de calibração e aplicação principal da SARndbox estará em /src/SARndbox-1.6/bin.

