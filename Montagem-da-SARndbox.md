#Montagem da SARndbox

A correta execução do sistema requer que todos os componentes físicos (caixa de areia, câmera do sensor Kinect e projetor) estejam instalados adequadamente. Além disso, os componentes de software precisam de ser calibrados uns em relação aos outros. Para tanto, recomenda-se que:

+ a câmera do sensor kinect, posicionada acima da caixa de areia, esteja apontando para baixo de forma que seja possível observar a superfície inteira da areia. O aplicativo RawKinectViewer (instalado junto com o Vrui) deve ser utilizado para alinhar a profundidade da câmera enquanto ignora a câmera de cor;
+ as dimensões da superfície de areia em relação ao sistema interno de coordenadas da câmera do sensor Kinect sejam medidas usando KinectViewer em conjunto com uma ferramenta de medição 3D;
+ a imagem do projetor, montado acima da superfície da areia, deve sobrepor o máximo possível do campo de visão do sensor Kinect;
+ seja obtida uma matriz de calibração para mapear o espaço da câmera do sensor Kinect para o espaço do projetor usando o utilitário CalibrateProjector e um objeto circular de calibragem.

As seguintes seções detalham as atividades que devem ser obedecidas de forma a satisfazer as recomendações.

##Posicionamento o Sensor Kinect

Em teoria, a câmera do sensor Kinect pode ser apontar para a superfície da areia a partir de qualquer posição e/ou ângulo. No entanto, melhores resultados são obtidos quando a câmera é posicionada de forma que ela aponte diretamente para a superfície, sobrepondo seu campo de visão exatamente às extensões da caixa de areia.

A distância utilizada na construção da SARndbox da UTFPR-CM foi de 1 metro, medido a partir do sensor kinect até a superfície areia. O sensor foi posicionado precisamente acima do centro da caixa.

##Instalação do Projetor

Assim como com a câmera Kinect, a SARndbox é capaz de lidar com alinhamentos arbitrários. Desde que exista sobreposição entre campo de visão da câmera do Kinect e a imagem projetada, é possível calibrar um em relação um ao outro.

Apesar dessa possibilidade, é melhor alinhar o projetor cuidadosamente de modo que se projete perpendicularmente à superfície de areia. A principal razão para isso é evitar a distorção de pixels: se a projeção é fora do eixo, o tamanho dos pixels projetado altera os pixels ao longo da superfície da areia.

O software da SARndbox é capaz de controlar a distorção geométrica geral, porém não pode alterar o tamanho dos pixels apresentados. A imagem projetada fica melhor se todos os pixels são quadrados e possuem o mesmo tamanho, por essa razão é melhor que a projeção seja perpendicular à superfície da areia.

A medida utilizada no projeto foi de 1.20m, 20 centímetros mais alto que a altura da câmera do sensor Kinect. Isso ocorre porque foi utilizado um projetor com uma resolução mais baixa que a recomendada (800 x 600 pixels). Assim, para que a imagem projetada correspondesse à superfície da areia foi necessário posicionar o projetor mais alto. O
projetor não ficou exatamente sobre o centro da caixa, mas sim, próximo a uma das bordas, como sugerido pelos desenvolvedores (Figura 1).

A altura em que o projetor deve ser posicionado pode mudar, de acordo com as propriedades do projetor. Por exemplo, se o projetor tiver uma resolução maior (1024x768), essa altura deverá ser menor.

##Medição da Extensão da Superfície

O software da SARndbox precisa saber as extensões laterais visíveis da superfície da areia no que diz respeito ao plano da base. 

Esses valores são definidos medindo as posições 3D dos quatro cantos da superfície de areia usando uma ferramenta chamada RawKinectViewer, que permite obter *feedback* visual em tempo real enquanto a câmera Kinect é alinhada.

Para iniciar a RawKinectViewer, é preciso abrir uma janela do terminal e digitar os seguintes comandos:

```shell
cd ~/src/SARndbox-1.6
~/Vrui-3.1/bin/RawKinectViewer -compress 0
```

Isso inicia a aplicação, cuja interface é mostrada na Figura 7.

![Figura 7: Interface da Ferramenta RawKinectViewer](https://github.com/projetosar/images/blob/master/RawKinectViewer.png)

Nessa interface, duas imagens são apresentadas. Se o sensor estiver devidamente posicionado, é possível visualizar, à esquerda, uma imagem gerada pelo RawKinectViewer, enquanto na parte direita temos a imagem capturada pela câmera do sensor, que deve ser a da caixa de areia.

Alteramos a visualização de forma que a imagem gerada pelo RawKinectViewer ocupe o centro da janela e, com o cursor do mouse posicionado sobre essa imagem, pressionamos a tecla CTRL e selecionamos a opção “Extract Planes” no menu de
contexto que é apresentado (Figura 8).

![Figura 8: Menu de Contexto para a opção "Extract Planes"](https://github.com/projetosar/images/blob/master/menu1.png)

Após isso, um clique com o botão direito do mouse deve fazer surgir outro menu (Figura 9), onde será possível selecionar a opção “Average Frames”. Essa operação deve demorar cerca de 2 segundos de execução e fará a imagem congelar.

![Figura 9: Seleção da Opção "Average Frames"](https://github.com/projetosar/images/blob/master/menu2.png)

O próximo passo é definir a área da imagem que corresponde à superfície da areia (retângulo destacado na Figura 10). Isso é feito da seguinte forma: posiciona-se o cursor do mouse no canto superior esquerdo do retângulo, pressiona-se a tecla CTRL e o botão esquerdo do mouse, e desloca-se o cursor até o canto inferior direito.

![Figura 10: Definição da Área Correspondente à Superfície da Areia](https://github.com/projetosar/images/blob/master/retangulo.png)

Nessa etapa, deve-se evitar as áreas da imagem em preto (fora da superfície da areia). Esse processo deve ser repetido até que o retângulo seja selecionado apenas dentro da área da areia. Se tudo ocorreu corretamente, na janela do terminal 2 valores serão escritos: *Depth-Space* e *Camera Space*, e pode-se desmarcar a opção “Average Frames”.

Uma vez que foi definida a área na imagem, é preciso criar uma ferramenta de medição 3D. No mesmo menu de contexto apresentado na Figura 9 (botão CTRL + botão esquerdo do mouse), selecionamos a opção “Measure 3D Positions”, em seguida, novamente fazemos surgir o menu de contexto para escolher “Average Frames”.

Posicionamos o mouse nos quatro cantos da imagem da superfície da areia, obedecendo a ordem: canto inferior esquerdo, canto inferior direito, canto superior esquerdo, canto superior direito. Em cada canto, deve-se clicar com o botão esquerdo do mouse.

Ao final desse procedimento, na janela do terminal teremos duas linhas: depth-space e camera-space, seguidas por quatro linhas, cada uma com os valores referentes às coordenadas de cada um dos pontos na caixa de areia (Figura 11). Caso essas linhas não sejam exibidas, é preciso refazer esse passo.

![Figura 11: Tela do Terminal Após a Medição da Superfície da Areia](https://github.com/projetosar/images/blob/master/saidaFinal.png)

Após isso, pode-se fechar a ferramenta RawKinectViewer, copiar os valores exibidos no terminal e colar em um arquivo texto, que deve ser salvo com o nome de BoxLayout.txt 

Uma vez obtidos esses dados, deve-se gravar esses valores em um arquivo chamado BoxLayout.txt. Esse arquivo está localizado dentro da pasta SARndbox-1.6 (Caso a instalação tenha sido feita obedecendo as configurações padrão).

Os valores copiados são apresentados na Figura 12 (destacados em vermelho). Note que o primeiro valor – camera-space possui um sinal de igual (=), que deve substituído por uma vírgula (,) no arquivo. Na Figura 12 também é apresentado o resultado final do arquivo BoxLayout, após as modificações (os valores vão variar de acordo com os dados obtidos a cada configuração).

![Figura 12: Resultado Final do Processo e Formato do Arquivo BoxLayout.txt](https://github.com/projetosar/images/blob/master/valores2.png)

Existe um vídeo descritivo que pode ser usado para auxiliar essa etapa. O processo descrito aqui é apresentado nos 10:10 minutos iniciais do [vídeo](www.youtube.com/watch?v=EW2PtRsQQr0).

##Cálculo da Matriz de Calibração

tada sobre a superfície da areia. Esse processo é o mais sensível e pode requerer que seja reiniciado diversas vezes.
O último passo da montagem é calibrar a câmera Kinect e o projetor um em relação ao outro. Esta etapa deve ser realizada com cautela, ou as cores e linhas de contornos topográficas não vão aparecer no lugar certo.

A partir do momento que iniciar a calibração não se deve alterar a posição do sensor Kinect, nem do projetor, e esse processo deve ser repetido toda vez que esses componentes forem movidos. O processo de calibração utiliza a ferramenta
CalibrateProjector. Para iniciar sua execução, em uma janela do terminal, digitamos:

```shell
cd ~/src/SARndbox-1.6
./bin/CalibrateProjector -s <width> <height>
```

onde <width> <height> são a largura e altura da imagem do projetor em pixels. Por exemplo, para um projetor com de resolução 1024x 68 (que é a resolução recomendada), o comando seria:

```shell
cd ~/src/SARndbox-1.6
./bin/CalibrateProjector -s 1024 768
```

Nessa etapa será utilizado um objeto circular que servirá como um alvo. Este objeto deve ter seu centro marcado de alguma forma.

É recomendado utilizar um CD com um dos lados coberto com papel. No lado que do papel trace duas linhas ortogonais que se cruzam no centro do disco, formando uma cruz. A Figura 13 mostra o alvo utilizado para o processo descrito aqui.

![Figura 13: Marcador Utilizado no Processo de Calibração](https://github.com/projetosar/images/blob/master/alvo.jpg)

O procedimento de calibração requer posicionar o alvo em uma seguência de posições, definidas pela imagem projetada. Quando CalibrateProjector é iniciado, uma imagem de fundo da superfície da caixa de areia, é capturada. É importante não interromper o processo, nem colocar nenhum objeto entre a câmera e a superfície da areia. A tela inicial da ferramenta CalibrateProjector é apresentada na Figura 14.

![Figura 14: Interface Inicial da Ferramenta CalibrateProjector](https://github.com/projetosar/images/blob/master/captura_da_area.png)

Após a tela vermelha desaparecer, é necessário criar um atalho para captura dos pontos coletados e captura do *background*.

No processo aqui descrito, será definido um atalho para a tecla ‘2’. Após a imagem vermelha desaparecer, pressione ‘2’ no teclado. Isso faz com que seja exibido um menu de contexto com algumas opções. Posicione o cursor do mouse sobre a opção “capture” (Figura 15). A seleção da opção “capture” faz surgir um novo menu de contexto, no qual pode-se escolher qual tecla será usada para a captura do *background*. No processo descrito aqui, foi selecionada a tecla ‘c’ (Figura 16).

![Figura 15: Criação de Atalho na Ferramenta CalibrateProjector](https://github.com/projetosar/images/blob/master/capture_atalho1.png)

![Figura 16: Menu para Selecionar Tecla para Captura do Background](https://github.com/projetosar/images/blob/master/capture_atalho2.png)

Assim, foram criados os dois atalhos usados no processo de calibração. A tecla “2” serve para capturar os pontos necessários para que o sistema defina a matriz de calibração, enquanto a tecla “c” serve para capturar uma nova imagem de fundo.

Uma vez definidos os atalhos, deve-se obter uma sequência de pontos distribuídos no espaço. Esse processo requer que o disco seja posicionado em diversos locais aleatórios distribuídos na área da caixa de areia, com elevações variadas (acima e abaixo da areia).

Com a imagem sendo projetada sobre a areia, posicione o alvo tal que as linhas brancas projetadas na interface da ferramenta (Figura 17) na superfície da areia correspondam exatamente com o centro do disco.

![Figura 17: Interface da Ferramenta para Captura dos Pontos de Calibração](https://github.com/projetosar/images/blob/master/Calibrate.png)

Para certificar de que o alvo está sendo reconhecido, o alvo deve ser identificado com a cor verde e estável. A superfície do disco deve estar paralela à areia, e deve-se variar a altura do alvo até a cor projetada sobre ele seja verde.

Uma vez que se obtém o círculo verde, pressione o botão definido para capturar o ponto (no nosso processo, foi definido como a tecla ‘2’) e aguarde até que o ponto seja capturado. É importante não mover o alvo ou mover obstruir sua imagem enquanto isso ocorre.

Tão logo o ponto seja capturado corretamente, um novo par de linhas é exibido em outro local da superfície. Esse processo é repetido automaticamente até que os 12 pontos sejam capturados.

Se, durante o processo de calibração, for necessário mudar a superfície da areia (por exemplo, escavando um buraco para posicionar o alvo em um ponto abaixo da superfície), deve-se utilizar o atalho para capturar novo *background* (definido nesse processo como a tecla ‘c’). Isso é feito sem que seja necessário reiniciar a calibração.

Uma vez que o conjunto de pontos tenha sido recolhido, uma matriz de calibração é calculada e exibida na tela, e esses dados são salvos dentro de um arquivo de configuração da SARndbox.

Opcionalmente, pode-se continuar a capturar pontos para que a calibração seja melhorada. A cada captura adicional esse arquivo de configuração é atualizado. Para encerrar o processo, basta fechar o aplicativo CalibrateProjector.
Após a primeira captura bem sucedida de pontos, a ferramenta CalibrateProjector passa a controlar o destino de calibração em tempo real e indica a sua posição com uma mira vermelha. Para verificar a qualidade de calibração, basta posicionar o alvo em qualquer lugar acima da superfície, retirar as suas mãos e verificar se que a cruz
vermelha cruza no centro do alvo.

Como material de apoio para esse processo, recomenda-se assistir ao [vídeo](www.youtube.com/watch?v=EW2PtRsQQr) dos desenvolvedores, a partir do instante 10m10s até o final.

testeste



