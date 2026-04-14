# DESCRIÇÃO DO PROJETO 
Este projeto foi desenvolvido para a Vinheria Agnello com o objetivo de monitorar a luminosidade do ambiente de armazenamento de vinhos. A exposição inadequada à luz pode comprometer a qualidade do vinho, sendo necessário manter níveis controlados.

O sistema utiliza um sensor LDR conectado ao Arduino para realizar a leitura da luminosidade e, com base nesses dados, indicar o estado do ambiente por meio de LEDs e um buzzer.

# Funcionamento
O sensor LDR realiza a leitura da intensidade luminosa do ambiente, gerando valores analógicos entre 0 e 1023. Esses valores são interpretados pelo Arduino e classificados em três níveis:

Valores baixos indicam ambiente adequado
Valores intermediários indicam situação de alerta
Valores altos indicam condição crítica

Para cada situação, o sistema responde da seguinte forma:

Ambiente adequado: LED verde aceso
Situação de alerta: LED amarelo aceso
Condição crítica: LED vermelho aceso e acionamento do buzzer por 3 segundos

# Componentes Utilizados
-Arduino Uno
-Sensor LDR
-3 LEDs (verde, amarelo e vermelho)
-Resistores
-Buzzer
-Protoboard
-Jumpers

# Estrutura do Sistema
O LDR está conectado à entrada analógica A0, formando um divisor de tensão com um resistor. Os LEDs estão conectados aos pinos digitais 8, 9 e 10, enquanto o buzzer está conectado ao pino 7.

O Arduino realiza leituras contínuas do sensor e, com base em limites previamente definidos, controla os dispositivos de saída.

# Instruções para a execução

-Montar o circuito no Tinkercad ou na placa Arduino UNO conforme especificado
-Inserir o código no Arduino
-Iniciar a simulação
-Variar a luminosidade do sensor LDR
-Observar a resposta do sistema por meio dos LEDs e do buzzer

# Integrantes

Mateus Alves Borges - 571424
Anthony Leal Monteiro - 569616
Arthur de Sá Lopes - 569526