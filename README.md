<div align="center">

# Estacionamento Inteligente com IoT

Sistema de monitoramento de vagas de estacionamento utilizando **ESP32**, sensores ultrassônicos, MQTT e notificações via WhatsApp, com cálculo automático de cobrança por tempo de permanência.

![ESP32](https://img.shields.io/badge/ESP32-000000?style=flat-square&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Adafruit%20IO-purple?style=flat-square)
![Status](https://img.shields.io/badge/status-prot%C3%B3tipo-yellow?style=flat-square)

</div>

---

## 📖 Sobre o projeto

Este projeto simula um **estacionamento inteligente com 3 vagas**, capaz de detectar automaticamente a presença de veículos usando sensores ultrassônicos, calcular o valor a ser cobrado com base no tempo de permanência, enviar os dados para a nuvem via **MQTT (Adafruit IO)** e notificar o responsável pelo pátio via **WhatsApp** sempre que um carro deixa uma vaga.

Os dados de faturamento (ganho total) e número de carros atendidos são persistidos na memória interna do ESP32 (**SPIFFS**), garantindo que as informações não se percam em caso de reinicialização.

---

## ⚙️ Funcionalidades

- 🚗 Detecção automática de veículos em 3 vagas, usando sensores ultrassônicos HC-SR04
- 💡 Indicação visual do status de cada vaga através de LEDs
- 💰 Cálculo automático do valor a pagar, com base no tempo de permanência
- ☁️ Envio dos dados (ganho total e quantidade de carros) para a plataforma **Adafruit IO** via MQTT
- 📲 Notificação automática via **WhatsApp** (CallMeBot API) ao final de cada uso de vaga
- 💾 Persistência de dados (ganho total e quantidade de carros) em memória flash (SPIFFS), mesmo após reinicializações
- 📶 Conexão WiFi (simulação via Wokwi)

---

## 🔩 Componentes utilizados

| Componente | Quantidade | Função |
|---|---|---|
| ESP32 | 1 | Microcontrolador principal |
| Sensor ultrassônico HC-SR04 | 3 | Detecção de presença de veículo em cada vaga |
| LED | 3 | Indicação visual do status de cada vaga (ocupada/livre) |
| Módulo WiFi (integrado ao ESP32) | — | Conexão com a internet |

---

## 🗺️ Mapeamento de pinos

| Vaga | Pino TRIG | Pino ECHO | LED |
|---|---|---|---|
| Vaga 1 | GPIO 13 | GPIO 14 | GPIO 22 |
| Vaga 2 | GPIO 26 | GPIO 18 | GPIO 32 |
| Vaga 3 | GPIO 25 | GPIO 19 | GPIO 33 |

---

## 🧠 Como funciona

1. Cada sensor ultrassônico mede continuamente a distância até o topo da vaga.
2. Se a distância detectada for **menor que 5 cm**, o sistema entende que há um carro estacionado e acende o LED correspondente, registrando o horário de entrada.
3. Quando o carro sai (distância volta a aumentar), o sistema:
   - calcula o tempo total de permanência;
   - calcula o valor a ser cobrado com base em faixas de tempo;
   - soma o valor ao ganho total do estacionamento;
   - incrementa o contador de carros atendidos;
   - publica os dados atualizados no **Adafruit IO** via MQTT;
   - envia uma **mensagem no WhatsApp** com o resumo do atendimento;
   - salva os dados atualizados na memória interna (SPIFFS).

### 💵 Tabela de cobrança (protótipo)

| Tempo estacionado | Valor |
|---|---|
| Até 15 segundos | Gratuito |
| 15s – 1 min | R$ 10 |
| 1 min – 2 min | R$ 12 |
| 2 min – 3 min | R$ 14 |
| Acima de 3 min | R$ 16 |

> ⏱️ Os tempos estão em escala reduzida (segundos), representando horas/minutos reais para fins de simulação e testes do protótipo.

---

## ☁️ Integrações

### Adafruit IO (MQTT)
Os dados de **ganho total** e **quantidade de carros** são publicados nos seguintes tópicos:

usuario/feeds/ganhoTotal


usuario/feeds/quantidadeCarros


### CallMeBot (WhatsApp)
A cada saída de veículo, uma mensagem automática é enviada via WhatsApp informando o ganho total acumulado e a quantidade de carros atendidos.

---

## 🚀 Como executar

1. Abra o projeto no **Wokwi** ou carregue o código em um **ESP32** físico usando a Arduino IDE.
2. Instale as bibliotecas necessárias:
   - `WiFi.h`
   - `PubSubClient.h`
   - `HTTPClient.h`
   - `FS.h` / `SPIFFS.h`
3. Configure suas credenciais no código:
```cpp
   #define IO_USERNAME  "seu_usuario_adafruit"
   #define IO_KEY       "sua_chave_adafruit"
   const char* ssid = "nome_da_rede";
   const char* password = "senha_da_rede";
   const char* callMeBotAPIKey = "sua_api_key";
   const char* callMeBotPhone = "seu_numero_whatsapp";
```
4. Compile e envie o código para o ESP32.
5. Monitore o funcionamento pelo **Serial Monitor** (115200 baud) e acompanhe os dados no painel do Adafruit IO.

> ⚠️ **Atenção:** não compartilhe suas chaves de API (Adafruit IO e CallMeBot) publicamente. Recomenda-se movê-las para variáveis de ambiente ou um arquivo de configuração `.gitignore`d antes de subir o projeto para o GitHub.

---

## 🔮 Melhorias futuras

- [ ] **Desenvolver uma interface visual (dashboard web ou app)** para acompanhar em tempo real o status das vagas, o ganho total e o histórico de veículos, substituindo o acompanhamento apenas via Serial Monitor/Adafruit IO
- [ ] Adicionar autenticação e configuração das credenciais fora do código-fonte
- [ ] Suporte a mais vagas de forma escalável
- [ ] Histórico de atendimentos com data e hora
- [ ] Integração com sistema de pagamento

---

## 🛠️ Tecnologias

- **ESP32** (C/C++, Arduino Framework)
- **PubSubClient** — comunicação MQTT
- **Adafruit IO** — armazenamento e visualização dos dados na nuvem
- **CallMeBot API** — envio de notificações via WhatsApp
- **SPIFFS** — sistema de arquivos interno do ESP32 para persistência de dados
- **Wokwi** — simulação do circuito

## 🎓 Informações Acadêmicas

Este projeto foi desenvolvido **academicamente, em dupla**, como parte de atividade avaliativa.

**Alunas:**
- Déborah Kelly Macedo de Sousa
- Júlia Lima dos Santos
