# 00 — Viabilidade da estrutura em espuma injetada

## A ideia

Construir o gabinete como uma casca quase oca (duas peles finas + costelas) e
injetar espuma de poliuretano expansiva no vão, para que ela faça **duas**
funções ao mesmo tempo: isolamento térmico e rigidez estrutural.

## Veredito

O **princípio está certo**. Isso é um painel sanduíche estrutural (SIP), e é
exatamente como se constrói câmara fria, baú de caminhão frigorífico, porta de
geladeira e casco de barco. Duas peles finas separadas por um núcleo leve dão
rigidez à flexão desproporcional ao peso, porque a rigidez cresce com o
**quadrado** da distância entre as peles. Uma casca de 55 mm com peles de 1 mm
é dezenas de vezes mais rígida que uma chapa maciça de 2 mm, pesando menos.

No mundo da impressão 3D isso é de fato incomum — quase todo secador de bobina
é caixa de MDF ou caixa plástica com manta. Como *arquitetura*, sua ideia é
melhor que o padrão do hobby.

O problema não é o conceito. São quatro detalhes de execução que, ignorados,
transformam o gabinete em prejuízo.

---

## As 4 armadilhas

### 1. Cura por umidade — o miolo que nunca endurece

Espuma de lata (poliuretano **monocomponente**) não cura sozinha: ela reage com
o vapor de água do ar. Numa cavidade fechada e vedada não há reposição de
umidade. O resultado clássico é uma casca externa curada de 10–15 mm e um miolo
pegajoso, mole, que fica assim por semanas — às vezes para sempre. Você só
descobre quando abre o painel.

**Regra:** monocomponente só cura de forma confiável em camadas de **até
30–40 mm**, com umidade disponível.

**Soluções, em ordem de qualidade:**
- Espuma **bicomponente** (kit A+B, tipo *Froth-Pak* / poliuretano de injeção
  para marcenaria e náutica). Cura por reação química entre os componentes, não
  depende de umidade. É a resposta correta para cavidade fechada.
- Monocomponente em **camadas finas**, borrifando água nas paredes antes de
  cada camada e esperando cura completa entre elas.

### 2. Pressão de expansão — o painel que estufa

Espuma de lata expande 2 a 3× depois de aplicada; espuma bicomponente de baixa
densidade expande muito mais. A pressão gerada durante a expansão é suficiente
para **empenar permanentemente** MDF de 6 mm ou chapa de alumínio de 1 mm num
vão de 800 mm. O painel fica barrigudo, a porta não veda mais, e não tem
conserto — a espuma já colou.

**Mitigação:**
- Costelas internas a cada **200–250 mm**, sempre.
- **Furos de respiro** no topo de cada cavidade, para o excesso sair em vez de
  empurrar a pele.
- Encher no máximo **50–60 % do volume** por camada, de baixo para cima.
- Manter as duas peles **presas mecanicamente** (sargentos, travessas, contra-
  molde plano) durante toda a cura.

### 3. Temperatura de serviço

PU rígido aguenta tipicamente 80–90 °C contínuos, alguns formulados até 100 °C.

- Zona B (PLA/PETG, 45–55 °C): folga enorme.
- Zona A (nylon/PC, 70–80 °C): **no limite**. A face interna da espuma vê
  praticamente a temperatura da câmara.

Confira a ficha técnica do produto que você comprar. Se a espuma não declarar
≥ 90 °C contínuos, coloque uma camada de 10 mm de lã de rocha ou manta cerâmica
entre o liner interno e a espuma **na zona quente**.

### 4. VOC e cheiro — a mais subestimada

PU cheira, e aquecido cheira mais. Espuma nova libera aminas catalisadoras e
isocianato residual por semanas. Uma câmara fechada, quente, com 16 kg de
polímero higroscópico dentro, é o pior lugar possível para isso.

**Isso é inegociável:** a espuma **nunca** pode ter face exposta à câmara.

- Liner interno **contínuo e estanque**: chapa de alumínio 0,8 mm, com **todas**
  as emendas seladas com fita de alumínio (a de verdade, com adesivo acrílico —
  não fita prateada de tecido).
- Selar também cada furo de passa-fio, cada dobradiça, cada passagem de cabo.
- **Bake-out obrigatório**: 48 h a 70 °C, exaustor no máximo, ambiente arejado,
  **vazio**, antes da primeira bobina entrar.

---

## A versão melhor da sua ideia: híbrido

Espuma injetada tem uma vantagem real — preenche geometria irregular e cola
estruturalmente as duas peles. Mas nas **faces planas grandes**, que são ~95 %
da área, ela só traz risco: pressão, cura duvidosa, densidade irregular.

Placa rígida de PIR (poliisocianurato com face de alumínio, k ≈ 0,023 W/m·K) é
**melhor que a espuma injetada em todos os aspectos** numa face plana: mesmo
isolamento ou melhor, zero pressão, zero problema de cura, muito menos VOC,
mais barato e completamente previsível.

**Portanto:**

| Onde | O quê | Por quê |
|---|---|---|
| Faces planas (~95 % da área) | Placa PIR 40 mm | previsível, sem pressão, sem cura duvidosa |
| Cantos, quinas, encontros de painel | Espuma injetada | preenche o que placa não preenche |
| Ao redor de passa-fios, dobradiças, cabos | Espuma injetada | mata ponte térmica e sela contra vapor |
| Colagem PIR ↔ costela | Espuma em cordão | vira a colagem estrutural do sanduíche |

Você mantém exatamente o que a sua ideia tem de bom — o sanduíche estrutural,
a casca monolítica, a espuma colando e selando tudo — e elimina as quatro
armadilhas. A parede continua sendo um SIP de verdade.

Se ainda assim quiser fazer **um** painel 100 % injetado para provar o conceito,
faça a porta primeiro: é o menor painel, é removível, e se estufar você refaz só
ela. O procedimento está em [02 — Construção](02-construcao.md).

---

## Alerta de incêndio

Poliuretano é **combustível** e, queimando, libera cianeto de hidrogênio. Um
gabinete com 400 W de resistência dentro de uma casca de PU exige as três
camadas de proteção descritas em
[03 — Eletrônica e segurança](03-eletronica-seguranca.md). Não é opcional, e
não é paranoia: é o único ponto deste projeto que pode machucar alguém.
