Lista de Periféricos: 

	Plataforma:
		Arduino UNO

	Transmissão:
		Bluetooth [HC05]

	Interface HC
		OLED	


	Módulo Ambiental 
		Umidade relativa e Temperatura [DHT11]
		Luminosidade [LDR]

	Módulo M-Health
		Temp Mão [Termistor]

			Interface : 1 pino analógico qualquer

		Oximetria [PulseSensor]
  
			Interface : 1 pino analógico qualquer
				A - Pino A

		[Pode Ser Posto no local do de TempMão.] Resistencia Galvanica. [GSR V1.2]

			http://wiki.seeedstudio.com/Grove-GSR_Sensor/
			
			Interface: 
				GND	Black
				5V	Red
				NC	White
				A0	Yellow

	Módulo Locacional

		GPS [TinyGPS uBlox]
			Alimentação: 5V
			Interface: 2 pinos digitais quaisquer 
						TX - Pino D3
						RX - Pino D4
			Dependencias:
					SoftwareSerial
					TinyGPS

			Código Referencia:
				https://create.arduino.cc/projecthub/ruchir1674/how-to-interface-gps-module-neo-6m-with-arduino-8f90ad
		

		Distancia Beng. Chão [HRCSR04]
		
		Quartênios (X,Y,Z) [MPU4050]

		Detector de pisada.

