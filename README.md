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

| Modo pronto | `BC 06 02 <índice 2B> 55` (índices 1-10, 26-32, 35-62, 76-93) |
| Sentido do efeito | `BC 07 01 <0\|1> 55` |
| Velocidade | `BC 08 01 <0-100> 55` |
| Quantidade de pixels | `BC 03 02 <8-300, 2B> 55` |
| Ordem das cores | `BC 02 01 <1-6> 55` (RGB, RBG, GRB, GBR, BRG, BGR) |

O controlador não tem comando para LEDs individuais: o app original só envia cor/brilho da fita inteira e escolhe efeitos prontos.

## Recursos da página

- Cor (roda + saturação), brilho, cores rápidas, ligar/desligar.
- 52 modos prontos do app, com velocidade e sentido.
- Barra de LEDs: acende só os primeiros K LEDs (usa o comando de quantidade de pixels).
- Editor de ciclos próprios (sequência de cores com tempo, transição suave ou corte), com exemplos.
- Ajustes: quantidade de pixels e ordem das cores.

Extraído do app MR Star 1.0.1 (com.frok.mrstar) e confirmado em teste com a fita.
