# Bocal Sem Fio — peças do protótipo (preços observados em 19/12/2026)

Preços de varejo internacional (AliExpress/Alibaba/Newegg Business) convertidos a ≈ R$ 5,40/US$. São preços de bancada para provar o conceito; em escala industrial o custo cai muito. Nada foi comprado.

## Etapa 1 — prova de bancada (acender LED sem fio a 10–45 mm)

| Peça | Preço observado | Uso |
|---|---|---|
| Módulo LED sem fio XKT-511 (TX + 3 receptores LED) | US$ 3,67–4,08 (≈ R$ 20–22) | Primeira prova: LED acende sem fio |
| Módulo TX/RX DIY 5 V 1–2 A | US$ 2,50–3,20 (≈ R$ 14–17) | Bancada de acoplamento |
| Módulo XKT412-01 (TX/RX, até 2 MHz) | US$ 4–8 (≈ R$ 22–43) | Testes de distância e carga |
| Chip XKT-511 (SOP-8, avulso) | US$ 0,53–0,58 (≈ R$ 3) | Placa própria do transmissor |

## Etapa 2 — protótipo do cômodo (6,78 MHz)

| Peça | Preço estimado | Uso |
|---|---|---|
| MOSFETs GaN 100 V (par, classe E) | US$ 8–15 (≈ R$ 43–81) | Amplificador do transmissor |
| Fio Litz 200×0,1 mm (10 m) | US$ 12–20 (≈ R$ 65–108) | Bobina TX Ø 1,8 m + bobinas RX |
| Capacitores NP0 alta tensão (banco) | US$ 5–10 (≈ R$ 27–54) | Sintonia 6,78 MHz TX/RX |
| Fonte chaveada 24 V / 200 W | US$ 18–25 (≈ R$ 97–135) | Alimentação do transmissor |
| Bocal E27 + lâmpada LED 9 W | R$ 25–40 (varejo BR) | Receptor da lâmpada |
| Diodos Schottky + driver LED buck | US$ 3–6 (≈ R$ 16–32) | Retificação e driver do bocal |
| Supercapacitor 1 F / 5,5 V | R$ 19,50 (observado) | Anti-piscada do bocal / pilha-antena |
| Microcontrolador (ESP32 ou STM32) | R$ 30–60 (varejo BR) | Controle, FOD e distribuição de potência |
| Placas, conectores, caixa, dissipador | R$ 60–100 | Montagem |

**Total estimado do protótipo do cômodo: ≈ R$ 450–650** (1 transmissor + 1 bocal + 1 pilha-antena). Kit industrial projetado: custo ≈ US$ 95/unidade em escala.

## Fontes dos preços
- Módulos XKT e kits LED sem fio: listagens Alibaba/AliExpress e Newegg Business consultadas em 19/12/2026.
- Supercapacitor: mesmo preço observado no projeto Capa Piezo (Shopee BR, 18/12/2026).
- Demais itens: estimativas de varejo marcadas como estimativa.
