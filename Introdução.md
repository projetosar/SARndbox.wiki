#Introdução
A SARndbox é um projeto desenvolvido em parceria pela Universidade da Califórnia,
Centro de Pesquisa Ambiental de Tahoe, e Aquário e Centro de Ciências ECHO Lake. Trata-se de
uma caixa de areia que utiliza o sensor do Kinect para gerar interações por meio de Realidade
Aumentada para a promoção de estudos topográficos. Esse projeto permite que usuários criem
modelos topográficos em uma superfície e, em tempo real, gera-se um mapa de cores de
elevação, linhas de contorno topográficas e água simulada.

O objetivo deste documento é prover instruções para que pessoas interessadas sejam capazes de
selecionar o equipamento necessário, instalar, configurar e executar a SARndbox. Todo o
processo descrito nesse documento é baseado no material disponível no [site do projeto] (http://idav.ucdavis.edu/~okreylos/ResDev/SARndbox/) , em vídeos tutoriais e na experiência dos autores. Adicionalmente, são fornecidas sugestões de roteiros de aula que utilizam esse sistema como apoio ao ensino de conceitos como relevo,
legislação, declividade, entre outras coisas.

##Materiais Necessários para Construção
A ___Augmented Reality Sandbox___ – (SARndbox - Caixa de Areia de Realidade Aumentada),
requer para seu funcionamento, a seguinte configuração mínima de hardware:

+ um computador com placa gráfica dedicada (offboard), executando Sistema Operacional
Linux;
+ um sensor de profundidade Microsoft Kinect 1.0. O software utilizado pela SARndbox
(Kinect 3D Video Package) é compatível com os três modelos da primeira geração Kinect
+ (Kinect para a Xbox 1414, 1473 e Kinect para Windows) (**Nota**: a segunda geração do sensor Kinect não é suportada pela SAR descrita nesse manual) ;
+ um projetor digital de dados com uma interface de vídeo digital, como HDMI, DVI
ou DisplayPort;
+ uma caixa de areia de forma que seja possível instalar o sensor Kinect e o
projetor acima.

##Características do Computador
Para executar o software da SARndbox, recomenda-se utilizar um computador com placa
de vídeo **offboard**, como por exemplo, uma AMD/ ATI Radeon ou NVidia GeForce. O processador
(CPU) do computador deve ser rápido (Intel Core i5 é suficiente). O sistema não requer grande
quantidade de memória RAM, sendo que 2 GB são suficientes. Quanto ao disco rígido (**Hard Disk**
– HD), 20 GB bastam para a instalação do Sistema Operacional e do software.

Embora existam relatos de execução desse sistema em Sistemas Operacionais MacOS X, os
desenvolvedores recomendam utilizar Linux por questões de estabilidade na execução.

Em suma, a configuração de hardware mínima sugerida pelos desenvolvedores é:

+ um computador com processador Intel Core i5 ou Core i7, executando em velocidade de
pelo menos 3 GHz;
+ placa de vídeo NVidia GeForce GTX 970;
