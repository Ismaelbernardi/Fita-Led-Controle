# Fita LED Controle

Página web (Web Bluetooth) para controlar uma fita de LED BLE (dispositivo `GATT--DEMO`, app original Miracles Star / MR Star).

## Como usar

- **iPhone:** abra a página no navegador **Bluefy** (o Safari não suporta Web Bluetooth).
- **Android / computador:** Chrome ou Edge.
- Feche o app oficial antes: a fita aceita uma conexão por vez.
- Toque em **Conectar** e escolha o `GATT--DEMO`.

## Protocolo

Serviço `FFF0`, escrita em `FFF3`, notificações em `FFF4`. Formato do quadro: `BC <cmd> <tamanho> <dados> 55`.

| Função | Comando |
|---|---|
| Ligar/desligar | `BC 01 01 <0\|1> 55` |
| Cor | `BC 04 06 <matiz 2B> <saturação 2B> 00 00 55` (matiz 0-360, saturação 0-1000) |
| Brilho | `BC 05 06 <valor 2B> 00 00 00 00 55` (3-1000) |

Extraído do app MR Star 1.0.1 (com.frok.mrstar) e confirmado em teste com a fita.
