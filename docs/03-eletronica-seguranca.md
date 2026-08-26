# 03 — Eletrônica e segurança

## Arquitetura

```
   rede 220 V ──► disjuntor + DR 30 mA
                       │
                       ├─► fonte 12 V  ──► ESP32, ventoinhas, damper
                       │
                       └─► por zona:
                             fusível térmico 98 °C (one-shot)
                                   │
                             KSD301 85 °C NC (rearmável)
                                   │
                             SSR ──► PTC 200 W
                                   ▲
                                   └── ESP32, PID
```

## Componentes

| Item | Escolha | Por quê |
|---|---|---|
| Controlador | ESP32 + ESPHome | PID pronto, Wi-Fi, log, integra com Home Assistant |
| Aquecedor | PTC 200 W com aletas, 1 por zona | autolimitante — não dispara térmico se o ar parar |
| Chaveamento | SSR 25 A, dissipador **fora** da câmara | o SSR precisa dissipar em ar frio |
| Sensor T/UR | **SHT31** ou SHT45, 2 por zona | −40…125 °C, precisa em UR baixa |
| Ventoinha | 120 mm, **rolamento duplo**, 1 por zona | mancal de bucha morre em semanas a 70 °C |
| Damper de purga | servo + flap, ou ventoinha 40 mm + aba de gravidade | fecha o circuito no modo armazenagem |

> **Não use DHT22 / AHT20.** DHT22 sai de faixa acima de 60 °C e é impreciso
> justamente abaixo de 20 % UR — que é toda a região que importa aqui. Você
> gastaria o projeto inteiro para ler um número errado.

Dois sensores por zona não é redundância decorativa: se as leituras divergirem
mais de 5 °C, um deles falhou, e o firmware deve cortar a resistência.

## As três camadas de proteção

Independentes por construção — cada uma funciona com as outras duas mortas.

**1. Software (ESP32)**
- PID com limite rígido de setpoint por zona (B nunca acima de 55 °C)
- Corta se `T > setpoint + 10 °C`
- Corta se um sensor não responder por 10 s
- Corta se os dois sensores da zona divergirem > 5 °C
- Corta se a ventoinha da zona parar (leitura do tacômetro)
- Watchdog de hardware

**2. Termostato bimetálico KSD301 85 °C NC**

Em série com a resistência, parafusado no plenum. Rearma sozinho ao esfriar.
Pega travamento de SSR e software congelado.

**3. Fusível térmico 98 °C, one-shot**

Colado no corpo do PTC, em série. Queima e não volta. É a última linha, para o
caso de o bimetálico colar.

## Regras de instalação

- Resistência em **compartimento metálico separado**, forrado com lã de rocha.
- **Nenhuma espuma PU a menos de 50 mm do PTC.** Use lã de rocha ou manta
  cerâmica nessa vizinhança.
- Todo o cabeamento interno com isolação de **silicone**, não PVC — PVC endurece
  e racha a 80 °C.
- Cada passagem de cabo pela parede: prensa-cabo + selagem com espuma.
- Detector de fumaça no cômodo. Se o gabinete for rodar de madrugada sem
  ninguém por perto, isso não é opcional.

## Interface

- Display OLED: temperatura e UR por zona, modo, tempo restante
- Perfis por material (tabela em [01 — Projeto §7](01-projeto.md))
- Log de UR — a curva de secagem estabilizando é o sinal de que a bobina secou,
  melhor que qualquer temporizador fixo
- Alerta quando a sílica indicadora precisar de regeneração

## Regeneração da sílica

Cartucho removível pela traseira, **sem abrir a câmara**. Regenerar em forno a
**120 °C por 3 h**, ou em air fryer. Sílica indicadora laranja (isenta de
cobalto — a azul contém cloreto de cobalto, tóxico).

Dois cartuchos por zona permitem trocar sem parar o gabinete.
