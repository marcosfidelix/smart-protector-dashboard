# Smart Protector

Sistema inteligente de monitoramento elétrico, proteção ativa e telemetria IoT baseado em **ESP32** e sensor **PZEM-004T**, voltado ao acompanhamento de grandezas elétricas e à proteção de cargas críticas (como quadros e gabinetes de painéis de LED em rede de 220 V).

## Visão Geral

O **Smart Protector** combina medição elétrica em tempo real, atuação de proteção via relé/contator, alertas e comandos remotos via **Telegram Bot API** e registro/visualização em nuvem no **Firebase Realtime Database** e dashboard web.

## Principais Funcionalidades

* **Monitoramento Elétrico:** leitura de tensão, corrente, potência, fator de potência, frequência e energia acumulada via sensor PZEM-004T.
* **Proteção e Reconexão:** atuação contra subtensão, sobretensão, sobrecorrente e desvios de frequência, com temporização e lógica de reconexão automática após normalização.
* **Controle e Alertas Remotos:** envio de notificações de eventos e execução de comandos remotos por bot do Telegram.
* **Dashboard Web e Nuvem:** sincronização com Firebase Realtime Database, visualização de histórico, gráficos e exportação de dados em CSV.

## Arquitetura do Sistema

```text
[Rede Elétrica / Carga (ex.: Painel de LED 220 V)]
       │
       ├──► PZEM-004T (UART / Serial) ──► [ESP32] ──► Relé / Contator ──► Carga
       │                                    │
       │                                    ├──► Telegram Bot API (Alertas / Comandos)
       │                                    └──► Firebase Realtime Database
       │                                                │
       └────────────────────────────────────────────────▼
                                        Dashboard Web (HTML/JS / GitHub Pages)
```
