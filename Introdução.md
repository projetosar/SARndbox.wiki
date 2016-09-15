#Introdução

A SARndbox é um projeto desenvolvido em parceria pela Universidade da Califórnia, Centro de Pesquisa Ambiental de Tahoe, e Aquário e Centro de Ciências ECHO Lake. Trata-se de uma caixa de areia que utiliza o sensor do Kinect para gerar interações por meio de Realidade Aumentada para a promoção de estudos topográficos. Esse projeto permite que usuários criem modelos topográficos em uma superfície e, em tempo real, gera-se um mapa de cores de elevação, linhas de contorno topográficas e água simulada.

O objetivo deste documento é prover instruções para que pessoas interessadas sejam capazes de selecionar o equipamento necessário, instalar, configurar e executar a SARndbox. Todo o processo descrito nesse documento é baseado no material disponível no [site do projeto] (http://idav.ucdavis.edu/~okreylos/ResDev/SARndbox/) , em vídeos tutoriais e na experiência dos autores. Adicionalmente, são fornecidas sugestões de roteiros de aula que utilizam esse sistema como apoio ao ensino de conceitos como relevo, legislação, declividade, entre outras coisas.

##Materiais Necessários para Construção

A ___Augmented Reality Sandbox___ – (SARndbox - Caixa de Areia de Realidade Aumentada), requer para seu funcionamento, a seguinte configuração mínima de hardware:

+ um computador com placa gráfica dedicada (offboard), executando Sistema Operacional Linux;
+ um sensor de profundidade Microsoft Kinect 1.0. O software utilizado pela SARndbox (Kinect 3D Video Package) é compatível com os três modelos da primeira geração Kinect (Kinect para a Xbox 1414, 1473 e Kinect para Windows);
+ um projetor digital de dados com uma interface de vídeo digital, como HDMI, DVI ou DisplayPort;
+ uma caixa de areia de forma que seja possível instalar o sensor Kinect e o projetor acima.

#####**Nota**: a segunda geração do sensor Kinect não é suportada pela SAR descrita nesse manual

##Características do Computador

Para executar o software da SARndbox, recomenda-se utilizar um computador com placa de vídeo *offboard*, como por exemplo, uma AMD/ ATI Radeon ou NVidia GeForce. O processador (CPU) do computador deve ser rápido (Intel Core i5 é suficiente). O sistema não requer grande quantidade de memória RAM, sendo que 2 GB são suficientes. Quanto ao disco rígido (**Hard Disk** – HD), 20 GB bastam para a instalação do Sistema Operacional e do software.

Embora existam relatos de execução desse sistema em Sistemas Operacionais MacOS X, os desenvolvedores recomendam utilizar Linux por questões de estabilidade na execução.

Em suma, a configuração de hardware mínima sugerida pelos desenvolvedores é:

+ um computador com processador Intel Core i5 ou Core i7, executando em velocidade de pelo menos 3 GHz;
+ placa de vídeo [NVidia GeForce GTX 970](http://www.nvidia.com.br/object/geforce-gtx-970-br.html);
+ HD de 20GB;
+ 2GB de memória RAM
+ Sistema Operacional [Linux Mint](http://www.linuxmint.com), versão MATE de 64-bit

O sistema da SARndbox possui dois componentes principais: um renderizador do mapa topográfico – que gera as curvas projetadas sobre a superfície da areia, e um componente responsável pela simulação de fluxo de água.

O primeiro executa com relativa facilidade em processador e placa de vídeo de desempenho médio (*mid-end*) e funciona na maioria dos laptops ou PCs disponíveis no mercado. O componente de simulação de água, por sua vez, requer hardware de um alto desempenho (*high-end*), razão da recomendação de utilizar uma placa de vídeo como a Nvidia GeForce GTX 970, ou superior, capaz de processar dados gráficos e gerar animações em tempo real. Caso não seja possível instalar o sistema um computador com as características recomendadas, é possível desativar a simulação de água.

O maior benefício de utilizar um computador exclusivo é permitir que a SARndbox atue como uma instalação interativa independente em uma sala, museu ou exposição. Uma vez que o sistema SAR não necessita de uma conexão com a Internet, é possível instalar o software e configura-lo para iniciar automaticamente toda vez que o computador é ligado, dispensando o uso de mouse, teclado e monitor.

##Características do Projetor

Idealmente, o projetor deve ter um comprimento de curta distância e uma proporção dimensional nativa de 4:3 para coincidir com o campo de visão da câmera do sensor Kinect. A resolução de 1024x768 pixels é suficiente, uma vez que a resolução total do sistema é limitada pela câmera do Kinect (640x480 pixels). O projetor ideal é do tipo “projetor de linha central”, para ser montado diretamente ao lado da câmera Kinect.

Finalmente, não é recomendado utilizar conexão analógica (VGA) entre o projetor e o computador, pois a qualidade de imagem pode ser degradada, além de introduzir desalinhamento entre a imagem projetada e a superfície de areia.

##Construção da Caixa

A caixa utilizada deve ter uma proporção de 4:3, para corresponder tanto ao campo de visão da câmera do Kinect quanto à área de cobertura do projetor. O tamanho da caixa é limitado pelas distâncias mínima e máxima da câmera Kinect e pela resolução desejada. O ângulo do campo de visão da câmera do sensor Kinect é de cerca de 90o, por isso, o sensor deve ser posicionado o mais alto possível acima da superfície da areia, diretamente acima do centro da caixa (Figura 1).

A recomendação dos desenvolvedores é utilizar uma caixa de 1m x 0.75m, com o sensor Kinect posicionado entre 0.4m e 1m de altura. Nessa posição, a resolução horizontal nominal da câmera é de 1.56mm, e sua efetiva resolução horizontal é alta o suficiente para resolver recursos na ordem de 5mm. Caso seja de interesse aumentar o tamanho da caixa de areia, a altura necessária para posicionar o sensor e o projetor também aumenta.

![Figura 1: Instalação Típica de Projetor e Sensor Kinect Acima da Caixa de Areia](https://github.com/projetosar/images/blob/master/Sandbox.png "Instalação Típica de Projetor e Sensor Kinect Acima da Caixa de Areia")

##Areia

A caixa de areia deve ser preenchida com areia a uma profundidade de cerca de 4cm a 10cm. Os desenvolvedores recomendam o uso do produto comercial [*Sandtastik White Play Sand*](www.amazon.com/Sandtastik-White-Play-Sand-SND025/dp/B001AZ0CGG) , que possui excelentes propriedades de projeção. É recomendado manter a areia ligeiramente úmida para facilitar a criação de contornos.

#####NOTA DOS AUTORES: No contexto do projeto implementado na UTFPR-CM, foi utilizada areia de construção como substituto do produto comercial recomendado, com resultados bastante satisfatórios.

##Preocupações com a Saúde

A areia de construção é, basicamente, a sílica cristalina, principalmente na forma de quartzo. A sílica não é tóxica quando ingerida oralmente, porém a inalação da poeira de sílica muito fina pode causar efeitos adversos à saúde.

O produto recomendado pelos desenvolvedores (e similares comerciais) não contém poeira de sílica. No caso da substituição desse produto por areia comum, adquirida em lojas de materiais de construção, deve-se higienizar esse material antes a fim de reduzir a quantidade de partículas de poeira contidas nela.

O processo de higienização consiste de, inicialmente, remover as partículas sólidas visíveis da areia (utilizando uma peneira) e, em seguida, lavar apenas com água repetidamente, drenando totalmente a areia a cada lavagem, até que o líquido utilizado permaneça cristalino. Após a lavagem, deixar a areia secar naturalmente.

