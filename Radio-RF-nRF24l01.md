Nesta apostila vamos utilizar o módulo de rádio frequência [nRF24l01](http://www.nordicsemi.com/eng/Products/2.4GHz-RF/nRF24L01) fabricado pela Nordic, este módulo trabalha na frequência de 2.4 GHz.

A conexão é realizada por um conector de 8 pinos muito próximos uns dos outros, o que impossibilita a conexão direta do módulo com a protoboard, sendo assim a conexão com o módulo pode ser feita com jumpers macho-femea, outra possibilidade é construir um _shield_ para adaptação como exemplo o _shield_ da figura XXX.

FIGURA SHIELD NRF

O alcance do módulo varia de 10 metros em ambiente fechado à 50 metros em ambiente aberto. Uma outra vantagem é que um mesmo módulo pode atuar como emissor ou receptor, apenas realizando-se uma configuração por software. Sua tensão de alimentação é de 1,9 à 3.6V, e os pinos de sinal podem trabalhar normalmente com nível de sinal de 5V. 

Existe uma versão do módulo com antena externa, essa versão possibilita distancia maior de comunicação entre os módulos, porém tem preço mais maior e não é tão compacto quanto o módulo com antena embutida. 

![nrf24l01](https://github.com/lohmanndouglas/Iot-Compute-Voce-Mesmo/blob/master/Imagens/FNRF24L01-RF-Board-2.jpg?raw=true)

O Arduino é conectado ao radio, essa ligação pode ser observada em [Conectando o Arduino ao Rádio](Conectando o Arduino ao Rádio)