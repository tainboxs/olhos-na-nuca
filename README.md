# Olhos na Nuca 🚴‍♂️👁️

**Projeto: A solução para a segurança dos ciclistas.**

Projeto acadêmico desenvolvido para a unidade curricular de *Modelagem e simulação de sistemas elétricos e magnéticos* do Centro Universitário IBMR - Barra da Tijuca (Rio de Janeiro, 2025).

## 👥 Integrantes da Equipe
- Ana Cristina
- Gabrielly de Souza
- João Pedro Alves
- Miguel Angelo Perim
- Pedro Henrique Gonçalves
- Tainá Reis

## 🚨 O Problema
A insegurança e a vulnerabilidade enfrentadas diariamente pelos ciclistas no trânsito. Dados apontam que cerca de um ciclista é morto a cada 19 horas no Brasil. O objetivo deste trabalho foi buscar uma alternativa prática e tecnológica que ajude a mitigar esses acidentes e garanta mais proteção a esse grupo social.

## 💡 A Solução
O projeto **"Olhos na Nuca"** consiste em um sistema integrado para bicicletas composto por:
*   **Microcontrolador Arduino** (Uno ou similar);
*   **Sensor de Movimento PIR (HC-SR505)** posicionado na parte traseira para identificar a aproximação de veículos dentro de um ângulo de 60° e até 5 metros de distância;
*   **LED de Alerta** posicionado no guidão, que se acende ao detectar movimento;
*   **Mini câmera** transmitindo imagens em tempo real para o celular do ciclista via Bluetooth, evitando desvios abruptos de trajeto.

## 🛠️ Componentes Utilizados
*   Kit Arduino Compatível Uno R3
*   Mini Sensor de Movimento Presença PIR HC-SR505
*   Mini Câmera A9 WiFi com gravação em tempo real
*   LED + Resistor
*   Bateria + Conversor de Voltagem (Step-Down)
*   Jumpers e Protoboard

## 💻 Simulação do Circuito
O circuito elétrico foi modelado e simulado utilizando a plataforma Tinkercad. 
🔗 [Acesse a Simulação no Tinkercad](https://www.tinkercad.com/things/3SrQaFL5Oe5-daring-elzing-fulffy?sharecode=g0ddEObKMZL_6Zl3gt_vV_431yjXVzgTkiAUYf8pJY8)

## ⚙️ Código do Projeto
A lógica do algoritmo consiste em monitorar constantemente o pino de leitura do sensor PIR. Caso haja detecção de movimento, a placa envia um sinal digital para acender o LED por um intervalo de 5 segundos.

*   **Arquivo do código:** O algoritmo completo de funcionamento do Arduino está documentado no arquivo [olhos_na_nuca.ino](./olhos_na_nuca.ino).

---
*Orientador: Prof. Jheison Lopes (IBMR)*
