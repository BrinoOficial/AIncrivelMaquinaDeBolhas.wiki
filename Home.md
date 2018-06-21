# Bem vindo a wiki da AIncrivelMaquinaDeBolhas.

## Sobre:
Projeto de uma máquina com braço robótico para fazer bolhas iradas quando um botão irado é pressionado. Macacos me mordam não deixe de fazer esse projeto.

## Passos:
O Projeto pode ser montado seguindo os passos:
1. Montagem do circuito
2. Montar o Pan Tilt e a estrutura
3. Upload do código
4. Se divertir!

## Componentes:
- 1 x Arduino Uno R3
- 1 x Cabo USB para Arduino Uno
- 2 x Servo motores 9g
- 1 x Suporte Pan Tilt (Modelo 3D na pasta)
- 1 x Fan/Cooler 12V
- 1 x Fonte de alimentação 12V
- 1 x Fios e protoboard
- 1 x Módulo Relé
- 1 x Recipiente para o sabão
- 1 x Argola para fazer as bolhas
- 1 x Botão
- 1 x Uma base para montar tudo (um pedaço de madeira deve servir)

## Passo a passo:
É recomendado que se faça o download do projeto para facilitar seu andamento!
### 1. Monte o circuito (Também disponível para o fritzing no arquivo AIncrivelMaquinaDeBolhas.fzz)

![Circuito maquina bolhas](https://raw.githubusercontent.com/BrinoOficial/AIncrivelMaquinaDeBolhas/master/Imagens/AIncrivelMaquinaDeBolhas.png)

Aqui está o exemplo do circuito que montamos:

### 2. Montar o Pan Tilt e a estrutura

Para que a maquina possa mergulhar a argola e depois leva-la ate o "ventilador" optamos por um pequeno braço robótico. No caso ele foi impresso em 3D e usa dois servos motores. O modelo usado esta disponivel em  [thingverse](https://www.thingiverse.com/thing:708819) e foi feito por [fbuenonet](https://www.thingiverse.com/fbuenonet/about). Após montado, ele foi fixado em uma madeira MDF que será usada como base.

![Pan Tilt](https://raw.githubusercontent.com/BrinoOficial/AIncrivelMaquinaDeBolhas/master/Imagens/PanTilt.JPG)

Usando um pouco de cola quente e fita dupla face é possível fixar as peças necessárias na base. No caso foi usada também uma peça impressa em 3d para fixar a argola ao braço, mas um pedaço de arame, ou outro material disponível, deve servir. A parte elétrica foi montada com os fios e uma prototipar.

### 3. Upload do código "AIncrivelMaquinaDeBolhas.brpp" ou "AIncrivelMaquinaDeBolhas.ino" para a placa alvo

Conecte sua placa Arduino ao computador e envie o código para ela. Você pode optar pelo código em Arduino (disponível na pasta "Arduino") ou em Br.ino (disponível na pasta "Brino"), ambos possuem a mesma funcionalidade. Para isso, garanta que você possui o programa necessário para tal, no caso ou o [Arduino](https://www.arduino.cc/en/Main/Software) ou o [Br.ino](http://brino.cc/download).

### 4. Se divertir!
Agora basta usar sua incrível maquina de bolhas, aperte o botão e veja a mágica acontecer!

Aqui está como ficou o nosso controle montado:

![Circuito final](https://raw.githubusercontent.com/BrinoOficial/AIncrivelMaquinaDeBolhas/master/Imagens/circuitoBrino.JPG)

![Final.jpg](https://raw.githubusercontent.com/BrinoOficial/AIncrivelMaquinaDeBolhas/master/Imagens/Final.JPG)

