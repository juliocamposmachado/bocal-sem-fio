# Tomada Sem Fio — energia para a televisão (19/12/2026)

A televisão é o aparelho que mais pede fio na sala. A **Tomada Sem Fio** é um receptor do campo do cômodo que entrega **127 V (ou 220 V) em corrente alternada senoidal**, numa tomada padrão brasileiro (NBR 14136) — a TV liga nela como ligaria na parede, mas não há fio nenhum atrás.

## Como é por dentro
- **Bobina receptora** Ø 90 mm, 15 espiras de fio Litz, ≈ 35 µH, sintonizada em 6,78 MHz com capacitor ≈ 16 pF.
- **Retificação síncrona** → barramento de ≈ 200 V CC.
- **Inversor ponte completa** com modulação senoidal (SPWM 60 Hz) → **127 V CA senoidal, até 150 W** (versão 220 V: até 200 W).
- **Formato:** placa de parede padrão 4×2 (120 × 80 mm) que cola/parafusa na parede atrás da TV — ou versão "puck" de mesa. Sem caixa de embutir, sem obra.
- Proteções: sobrecarga, curto, temperatura; desligamento se o campo cair (a TV desliga limpo, sem piscar).

## A conta honesta da carga (a pergunta certa: "a carga é suficiente?")
Consumo típico de TVs LED: 32" ≈ 40 W · 43" ≈ 65 W · 50" ≈ 85 W · 55" ≈ 105 W · 65" ≈ 145 W.

Cadeia de eficiência até a tomada: amplificador do transmissor 88% × acoplamento (depende da distância) × retificação 92% × inversor 90%.

| Distância da TV ao painel | Acoplamento | Entrega à TV (transmissor no máximo, modo TV) | Serve para |
|---|---|---|---|
| 1,0 m | ≈ 60% | **≈ 75–85 W** | TVs até 50" |
| 1,5 m | ≈ 50% | **≈ 60–70 W** | TVs até 43" |
| 2,0 m | ≈ 40% | **≈ 45–55 W** | TVs até 32–43" (brilho moderado) |
| 2,5 m+ | < 30% | < 40 W | só standby/eletrônicos leves |

**Modo TV:** quando a Tomada Sem Fio pede potência, o transmissor prioriza ela e reduz o excedente das lâmpadas (elas continuam acesas, com o básico garantido). O consumo total da parede sobe para ≈ 230–260 W no pico — o preço honesto de tirar o fio da TV.

**Para TVs de 55"+:** transmissor **Pro de 300 W** (dois painéis sincronizados ou painel reforçado) — entrega ≈ 130–150 W à tomada a 1,5 m. Mesma tomada, mesmo sistema.

## Preço
- **Tomada Sem Fio: US$ 49 / R$ 249** (pré-lançamento) · US$ 59 / R$ 299 (lançamento)
- Kit Sala de TV (1 transmissor + 1 tomada + 2 bocais): **US$ 249 / R$ 1.249**

## Registro
Concebida e publicada em 19/12/2026 no mesmo registro de autoria do Bocal Sem Fio (prazo de graça INPI até 18/12/2027).
