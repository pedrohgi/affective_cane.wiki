 1.0 Introdução
<p align="justify"> Este documento visa descrever o funcionamento do nosso Protocolo que criamos para fazer a separação,identificação e análise dos dados recebidos pela porta serial.
</p>
2.0 Como funciona 
<p align="justify"> Receberemos uma String da porta serial e teremos que identificar, a partir da entrada recebida, qual sinal estamos recebendo e os bytes de magnitude referentes a determinado sinal.
</p>
#3.0 Bit de Sinal
Anteriormente o cada sinal tinha uma quantidade de bits específicas,mas agora os bytes possuem uma quantidade de bits correspondente ao que for recebido pela porta serial, ou seja, todas os números recebidos pelo após o byte de sinal são bytes de magnitude e o Protocolo consegue reconhecer quantidades de números digitados diferentes.

3.1 Byte de sinal igual a um
<p align="justify">Quando o byte de sinal é igual a um é referente ao sensor de batimento cardíaco</p>
3.2 Byte de sinal igual a dois
<p align="justify">>Quando o byte de sinal é igual a dois é referente ao sensor de Temperatura da mão</p>
3.3 Byte de sinal igual a três
<p align="justify">>Quando o byte de sinal é igual a três é referente ao sensor GSR</p>
3.4 Byte de sinal igual quatro
<p align="justify">>Quando o byte de sinal é igual a quatro é referente ao sensor de Temperatura ambiente</p>
3.5 Byte de sinal igual a cinco
<p align="justify">>Quando o byte de sinal é igual a cinco é referente ao sensor de Umidade</p>
3.6 Byte de sinal igual a seis 
<p align="justify">>Quando o byte de sinal é igual a seis é referente ao sensor de GPS</p>
3.7 Byte de sinal igual a sete
<p align="justify">>Quando o byte de sinal é igual a sete é referente ao sensor de Luminosidade</p>
3.8 Byte de sinal igual a oito
<p align="justify">>Quando o byte de sinal é igual a oito é referente ao sensor de FSR</p>
3.9 Byte de sinal igual a nove
<p align="justify">>Quando o byte de sinal é igual a nove é referente ao sensor de Rotação</p>
3.10 Byte de sinal igual a dez
<p align="justify">>Quando o byte de sinal é igual a dez é referente ao sensor de Distancia da bengala ao chão</p>
3.10 Byte de sinal igual a onze
<p align="justify">>Quando o byte de sinal é igual a onze é referente ao sensor de pisada (atualmente o botão)</p>