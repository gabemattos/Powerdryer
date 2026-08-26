# 04 — Lista de materiais

Preços estimados, mercado brasileiro, referência 2026. Ordem de grandeza para
decidir se o projeto vale a pena, não orçamento.

## Estrutura

| Item | Qtd. | R$ |
|---|---|---|
| Sarrafo de pinho 20 × 40 mm | ~30 m | 180 |
| Chapa de alumínio 0,8 mm (liner interno) | 4 m² | 400 |
| ACM 4 mm (pele externa) | 4 m² | 320 |
| Placa PIR 40 mm com face de alumínio | 3,5 m² | 280 |
| Espuma PU (juntas e selagem) | 3 latas | 120 |
| Fita de alumínio, adesivo acrílico | 2 rolos | 80 |
| Adesivo MS-polímero | 3 tubos | 120 |
| Lã de rocha (zona quente + compartimento da resistência) | 1 m² | 60 |
| | | **1 560** |

## Porta e vedação

| Item | Qtd. | R$ |
|---|---|---|
| Perfil de vedação EPDM | 4 m | 120 |
| Policarbonato 4 mm (janela dupla) | 0,3 m² | 90 |
| Dobradiças de sobrepor | 3 | 60 |
| Fecho de compressão | 2 | 70 |
| | | **340** |

## Térmica e ar

| Item | Qtd. | R$ |
|---|---|---|
| PTC 200 W com aletas | 2 | 180 |
| Ventoinha 120 mm, rolamento duplo | 2 | 120 |
| Ventoinha 40 mm (exaustão de purga) | 1 | 30 |
| Servo + flap do damper | 1 | 50 |
| Chapa perfurada (plenum) | 1 m² | 90 |
| | | **470** |

## Eletrônica

| Item | Qtd. | R$ |
|---|---|---|
| ESP32 DevKit | 1 | 60 |
| SHT31 (I2C) | 4 | 200 |
| SSR 25 A + dissipador | 2 | 120 |
| Fonte 12 V 5 A | 1 | 70 |
| Display OLED 1,3" | 1 | 40 |
| Fusível térmico 98 °C | 2 | 20 |
| Termostato KSD301 85 °C NC | 2 | 40 |
| Cabo de silicone, prensa-cabos, conectores | — | 120 |
| Disjuntor + DR 30 mA | 1 | 130 |
| | | **800** |

## Racks e saídas

| Item | Qtd. | R$ |
|---|---|---|
| Eixo inox 8 mm | 16 | 160 |
| Rolamento 608 | 32 | 130 |
| Acoplamento PC4-M10 | 16 | 100 |
| Tubo PTFE 4 × 2 mm | 5 m | 60 |
| Filamento ASA/PETG para as peças impressas | ~1,5 kg | 180 |
| | | **630** |

## Dessecante

| Item | Qtd. | R$ |
|---|---|---|
| Sílica gel indicadora laranja | 4 kg | 160 |
| Cartuchos (impressos + tela) | 4 | 60 |
| | | **220** |

## Diversos

| Item | Qtd. | R$ |
|---|---|---|
| Rodízios com trava | 4 | 120 |
| Parafusos, cola, consumíveis | — | 150 |
| **Detector de fumaça** | 1 | 80 |
| | | **350** |

---

## Total

| Grupo | R$ |
|---|---|
| Estrutura | 1 560 |
| Porta e vedação | 340 |
| Térmica e ar | 470 |
| Eletrônica | 800 |
| Racks e saídas | 630 |
| Dessecante | 220 |
| Diversos | 350 |
| **Total** | **≈ 4 370** |

**≈ R$ 273 por bobina.** Para comparação, um secador comercial de 2 bobinas sai
por R$ 600–1 200, ou R$ 300–600 por bobina — e não armazena, não tem duas zonas,
e não alimenta a impressora direto.

## Onde economizar

| Troca | Economia | Custo real |
|---|---|---|
| XPS 40 mm no lugar do PIR | −150 | k = 0,033 vs 0,023 → perda sobe de 103 para ~148 W |
| MDF 12 mm no lugar do ACM | −200 | +8 kg, precisa de pintura/selagem |
| Zona única | −250 | perde nylon **ou** perde PLA — releia [01 §2](01-projeto.md) |

## Onde não economizar

- **Liner de alumínio e a fita acrílica.** É a barreira de VOC. Falhou aqui,
  falhou o projeto.
- **Sensores SHT31.** Sensor barato = número errado = todo o resto é enfeite.
- **As três camadas de proteção térmica.** São ~R$ 190 do orçamento inteiro.
