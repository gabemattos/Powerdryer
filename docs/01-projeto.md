# 01 — Projeto

## 1. Bobina de referência

| | |
|---|---|
| Diâmetro | 200 mm (projetar para 205 mm) |
| Largura | 70 mm (projetar para 80 mm) |
| Massa | 1,0 kg de filamento + ~180 g de carretel |

## 2. Layout

Grade **4 colunas × 4 linhas**, todas as bobinas num único plano, eixo
horizontal perpendicular à porta. Passo de **220 mm** nos dois sentidos, o que
deixa **20 mm de folga** entre bobinas para o ar passar.

```
            880 mm
   ┌──────────────────────┐  ─┐
   │  ( )  ( )  ( )  ( )  │   │  ZONA A — quente (60–80 °C)
   │  ( )  ( )  ( )  ( )  │   │  PA, PC, PETG-CF, ASA
   ├──────────────────────┤  ─┤  ← divisória isolada 40 mm    920 mm
   │  ( )  ( )  ( )  ( )  │   │  ZONA B — morna (45–55 °C)
   │  ( )  ( )  ( )  ( )  │   │  PLA, PETG, TPU
   └──────────────────────┘  ─┘
```

### Por que duas zonas

Este é o ponto que mata a maioria dos gabinetes grandes de bobina, e vale
entender antes de cortar madeira:

**PLA amolece perto de 55 °C.** A 60 °C um carretel de PLA deforma e as voltas
podem fundir entre si — a bobina vira sucata. Nylon, por outro lado, só seca de
verdade a 70–80 °C.

Uma câmara única obriga você a rodar tudo na temperatura do material mais
frágil, isto é, 50 °C — inútil para nylon. Duas zonas independentes resolvem
isso por ~R$ 200 a mais (uma resistência, uma ventoinha e um sensor extras).

A zona quente vai **em cima**: o calor que escapa dela sobe e sai, em vez de
subir para dentro da zona fria.

### Corte da parede

```
  câmara                                            ambiente
    │                                                    │
    │  liner Al 0,8 mm                                   │
    │  ├── PIR 40 mm ──────────────────┤                 │
    │                    costela de pinho 20 × 40 mm     │
    │                    (a cada 220 mm)                 │
    │                                  pele externa 12 mm│
    └────────────── 55 mm ───────────────────────────────┘
```

## 3. Dimensões

| | L | A | P |
|---|---|---|---|
| Zona útil (cada) | 880 | 440 | 210 |
| Câmara total | 880 | 920 | 210 |
| Externo | 990 | 1030 | 320 |

Volume interno ≈ **170 L**. Massa carregada ≈ **35 kg** — precisa de rodízios
travados ou fixação em parede estrutural, não em drywall.

Dos 210 mm de profundidade: **130 mm** para a bobina e o eixo, **80 mm** para o
*plenum* traseiro (resistência, ventoinha, cartucho de sílica).

## 4. Circuito de ar

Cada zona tem seu próprio plenum traseiro, separado da câmara por uma chapa
perfurada:

```
        ┌─── chapa perfurada ───┐
   ┌────┤                       │◄── retorno pelas fendas do perímetro
   │    │  ( )   ( )   ( )      │
   │    │                       │
   │ ▲  │  ( )   ( )   ( )      │
   │ │  └───────────────────────┘
   │ ├── ventoinha 120 mm ──► sopra para a câmara
   │ ├── PTC 200 W
   │ └── cartucho de sílica gel (removível pela traseira)
   └── plenum, 80 mm
```

## 5. Dois modos de operação

Esta é a distinção que quase todo projeto caseiro erra:

> **Secar é expulsar água. Armazenar é impedir que ela volte.**
> São dois problemas diferentes e pedem dois modos diferentes.

### Modo SECAGEM — purga contínua

Dessecante **não** serve para secar 16 kg de filamento. Nylon encharcado carrega
até 3 % de água — 480 g. Nenhuma quantidade razoável de sílica absorve isso, e
ela satura em horas.

A solução é jogar a umidade **para fora**, com uma purga contínua de ar externo
aquecido. Funciona porque aquecer ar já o deixa sequíssimo, sem gastar nada com
dessecante:

| Ar externo | Aquecido a 65 °C | Aquecido a 80 °C |
|---|---|---|
| 25 °C / 60 % UR | **7,6 % UR** | **4,0 % UR** |

Vazão de purga: **3–5 m³/h**, com entrada baixa e exaustão alta.
Custo energético ≈ **60 W** a 4 m³/h — significativo, por isso a purga é ligada
só no modo secagem.

### Modo ARMAZENAGEM — circuito fechado

Purga desligada, damper fechado, 45 °C, recirculação através do cartucho de
sílica gel indicadora. Aqui o dessecante é a ferramenta certa: a carga de
umidade é só a infiltração residual, e ele segura a câmara abaixo de **10 % UR**
indefinidamente.

Ciclo típico: **secar 6–12 h** conforme o material → **armazenar** até usar.

## 6. Balanço térmico

Área média de troca ≈ 2,85 m². Com PIR 40 mm (k = 0,023 W/m·K):

```
U = k / L = 0,023 / 0,040 = 0,575 W/m²·K
Q = U × A × ΔT = 0,575 × 2,85 × 45 = 74 W
```

| Item | Potência |
|---|---|
| Perda pelas paredes (ΔT 45 K) | 74 W |
| Pontes térmicas (fator 1,4) — costelas, porta, 16 passa-fios, dobradiças | +29 W |
| **Perda em regime** | **≈ 103 W** |
| Purga, modo secagem, 4 m³/h | +60 W |
| **Total, modo secagem** | **≈ 163 W** |

**Instalado: 2 × 200 W = 400 W.** A folga de ~2,4× é o que dá aquecimento rápido
e recuperação depois de abrir a porta.

### Tempo de aquecimento

Massa térmica (20 → 65 °C):

| Item | Massa | c_p | kJ/K |
|---|---|---|---|
| Filamento | 16 kg | 1,8 | 28,8 |
| Carretéis | 2,9 kg | 1,8 | 5,2 |
| Liner de alumínio | 5,0 kg | 0,90 | 4,5 |
| Estrutura interna e racks | 6 kg | 1,7 | 10,2 |
| **Total** | | | **≈ 48,7** |

```
E = 48,7 kJ/K × 45 K            ≈ 2 190 kJ
P_líquida = 400 W − 55 W médios  = 345 W
t = 2 190 000 / 345             ≈ 6 350 s ≈ 1 h 45 min
```

Irrelevante frente a um ciclo de secagem de 6–12 h.

## 7. Alvos por material

| Material | Zona | Temp. | Tempo |
|---|---|---|---|
| PLA | B | 45–50 °C | 6 h |
| PETG | B | 55 °C | 6 h |
| TPU | B | 50 °C | 8 h |
| ABS / ASA | A | 65 °C | 6 h |
| PC | A | 75 °C | 10 h |
| PA (nylon) | A | 75–80 °C | 12 h |
| Armazenagem | ambas | 45 °C | contínuo |

> Nunca coloque PLA na zona A.
