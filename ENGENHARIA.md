# Bocal Sem Fio — Engenharia completa
## Iluminação e energia por ressonância magnética, um transmissor por cômodo

**Inventor:** Julio Cesar Campos Machado · Like Look Solutions
**Data do projeto:** 19/12/2026
**Conceito (palavras do inventor):** "um transmissor dentro da casa e as lâmpadas não teriam mais fiação — era só um terminal transmitindo e colocava a lâmpada, a lâmpada entrava na casa já funcionava, porque é tudo hoje de LED. Ou um bocal de recepção do sinal."

---

## 1. Princípio físico

Transferência de energia por **acoplamento magnético ressonante** (campo próximo), na banda ISM de **6,78 MHz** — a faixa internacional reservada para transferência de energia sem fio (padrão AirFuel). Uma bobina transmissora no cômodo cria um campo magnético oscilante; cada receptor (bocal da lâmpada, pilha-antena, capa do celular) tem sua própria bobina sintonizada exatamente na mesma frequência e colhe a energia do campo.

Por que ressonância, e não rádio (RF)? Energia por RF de campo distante (Wi-Fi, 4G) entrega microwatts — 100 mil vezes menos que uma lâmpada precisa. A ressonância magnética em campo próximo entrega **watts** a 1–3 metros, com eficiência de 30–65% na zona útil. É o mesmo princípio do carregador sem fio do celular, ampliado para a escala do cômodo.

Por que LED torna isso viável: uma lâmpada LED de 9 W ilumina como uma incandescente de 60 W. Pouca energia pedida = campo modesto sustenta a casa.

## 2. Arquitetura do sistema (um cômodo)

```
Rede elétrica (127/220 V)
        │
[Transmissor do cômodo]  ← placa no teto ou atrás de móvel alto
  fonte chaveada → amplificador GaN 6,78 MHz → rede de casamento
  → bobina transmissora (espira Ø 1,8 m ou 4 bobinas segmentadas)
        │  campo magnético ressonante (zona útil: raio ≈ 2 m sob o painel)
        ├── [Bocal receptor E27] → lâmpada LED comum rosqueada
        ├── [Bocal receptor E27] → lâmpada LED comum rosqueada
        ├── [Capa receptora]     → celular carregando (bobina na capa)
        ├── [Pilha-antena AA]    → controle remoto / sensor (nunca troca pilha)
        └── [Receptor de parede] → interruptor/sensor sem fio e sem bateria
```

O transmissor **enxerga cada receptor**: a bobina de cada aparelho reflete uma impedância de volta ao transmissor, que mede e distribui a energia — lâmpada acesa tem prioridade, celular recebe o excedente, controles vivem de migalhas (1–5 mW médios). Sem receptor legítimo por perto, o campo cai para o modo de espera (detecção por pulsos curtos).

## 3. Transmissor do cômodo

| Item | Especificação |
|---|---|
| Frequência | 6,78 MHz (ISM, transferência de energia) |
| Bobina TX | Espira circular Ø 1,8 m (raio 0,9 m), 6 voltas de fio Litz 200×0,1 mm; alternativa: 4 bobinas segmentadas de Ø 0,6 m para cômodos grandes |
| Indutância TX | ≈ 224 µH (calculada) → capacitor de ressonância ≈ 2,5 pF (banco de capacitores cerâmicos NP0 de alta tensão) |
| Amplificador | Classe E/Φ2 com MOSFETs GaN (ex.: EPC2010 / GS61004B), 150 W de pico |
| Corrente na bobina | 3–8 A RMS conforme a carga |
| Campo gerado | ≈ 3,8 µT a 1 m com 3 A (abaixo da referência ICNIRP de ~27 µT para público geral nessa faixa) |
| Controle | Microcontrolador mede a impedância refletida de cada receptor, regula potência, detecta objeto metálico estranho (FOD) e desliga o campo forte sem receptor |
| Alimentação | Fonte chaveada 24 V / 200 W ligada à rede (único fio do sistema) |
| Instalação | Placa fina (Ø 1,8 m × 2 cm) no teto, sobre o lustre, ou atrás de móvel alto; zona útil = cone de raio ≈ 2 m abaixo dela |

**Zona útil honesta:** lâmpadas de teto ficam a 0,3–0,8 m do painel (eficiência 50–65%). Celular sobre a mesa, a 1,5–2 m, recebe 5–12 W. Fora do cone (cantos do cômodo), a energia cai — por isso o desenho é **um transmissor por cômodo**, não um por casa.

## 4. Bocal receptor E27 (o coração da invenção)

O bocal é uma rosca E27 comum por fora — a lâmpada LED que a pessoa já tem rosqueia nele. Por dentro:

| Camada | Função |
|---|---|
| Rosca E27 (latão) | Recebe qualquer lâmpada LED E27 do mercado |
| Bobina receptora | Ø 44 mm, 18 voltas, L ≈ 28 µH, sintonizada em 6,78 MHz (C ≈ 19 pF), Q alto |
| Retificador | Ponte de diodos Schottky de baixo Vf ou retificação síncrona → barramento DC |
| Driver LED | Conversor buck com corrente constante, compatível com lâmpadas LED de 5–15 W |
| Amortecimento | Supercapacitor pequeno (0,5–1 F) para atravessar microinterrupções do campo sem piscar |
| Proteção | Sensor de temperatura + corte por sobretensão |

Tensão induzida calculada (bobina TX de 6 voltas, 3 A): 4,4 V a 1 m, 1,0 V a 2 m em circuito aberto — com o Q da ressonância (50–100), o retificador entrega o barramento de trabalho do driver. A 0,5 m (lâmpada de teto sob o painel), a margem é larga: 9 W contínuos com folga.

**A lâmpada entra na casa e já funciona:** sem fio chegando ao bocal, sem instalação, sem eletricista. Trocar a lâmpada de lugar é só desrosquear e rosquear em outro bocal receptor — ou pendurar o bocal onde quiser, dentro da zona do transmissor.

## 5. Pilha-antena (a pilha que vira antena)

Uma "pilha" AA/AAA que não é pilha: é um receptor em formato de pilha.

- Corpo cilíndrico AA (Ø 14 × 50 mm) com bobina ressonante enrolada no corpo (a "antena"), retificador, supercapacitor de 1 F e regulador de 1,5 V / 3 V.
- Entrega alvo: 20–50 mW a 2 m do transmissor — 10× o consumo médio de um controle remoto (1–5 mW com ciclo de trabalho).
- O controle remoto, o sensor de presença, o relógio de parede: **nunca mais trocam pilha** enquanto estiverem no cômodo. Fora da zona, o supercapacitor segura horas de uso.

## 6. Capa receptora de celular (ponte com a Capa Piezo)

A bobina receptora de 6,78 MHz entra na capa do celular — a mesma família da Capa Piezo Geradora. A capa passa a ter **duas fontes**: colhe som/vibração/sol (piezo + solar) e bebe do campo do cômodo quando está em casa. Meta: 8–12 W líquidos na mesa a 1,5 m — o Redmi Note 14 (21,3 Wh) enche em ~2,6 h sem encostar em nada.

## 7. Orçamento de energia do cômodo (números honestos)

| Carga | Potência útil |
|---|---|
| 4 lâmpadas LED de 9 W | 36 W |
| Celular carregando | 12 W |
| Controles, sensores, standby | 1,1 W |
| **Total útil** | **≈ 49 W** |

- Eficiência média 45% → transmissor consome **≈ 109 W**
- Eficiência média 35% → transmissor consome **≈ 140 W**

**Este sistema não economiza energia — ele elimina fios.** O argumento é liberdade: luz em qualquer ponto, sem obra, sem eletroduto, sem eletricista; lâmpada que muda de lugar em segundos; controles sem pilha para sempre. Em prédios novos, dispensa parte da infraestrutura elétrica de iluminação; em casas antigas, resolve sem quebrar parede.

## 8. Segurança e normas

- **Exposição humana:** campo magnético de 6,78 MHz com limites ICNIRP bem estudados; o projeto trabalha abaixo da referência de público geral (~27 µT) nas posições ocupadas, e o campo forte só existe com receptor legítimo acoplado.
- **Objetos metálicos:** detecção de objeto estranho (FOD) por variação de impedância — moeda, chave ou panela no campo derrubam a potência (mesma proteção dos carregadores Qi atuais).
- **Regulação:** banda ISM 6,78 MHz é a faixa internacional de transferência de energia; no Brasil, o equipamento passa por homologação Anatel como radiador intencional de baixa potência. Nada de FM, nada de interferência em telecomunicações.
- **Térmica:** receptores com corte térmico; transmissor com dissipação dimensionada para 150 W contínuos.

## 9. Limites honestos

1. **Um transmissor por cômodo** — um só para a casa inteira não sustenta eficiência útil nos cômodos distantes.
2. **Zona útil é um cone** sob o painel (raio ≈ 2 m); cantos fora do cone recebem pouca energia.
3. **Custo de energia maior** que o fio de cobre (perdas de 55–65% no caminho) — troca-se eficiência por liberdade.
4. **Metais grandes** perto do campo (estrutura de aço, geladeira) desviam energia e exigem o FOD atuando.
5. **Celular a 3 m+** recebe carga lenta (2–5 W) — a mesa de trabalho deve ficar dentro do cone.

## 10. Preço de pré-lançamento (base de negociação)

| Item | Pré-lançamento | Lançamento |
|---|---|---|
| Transmissor de cômodo | US$ 149 · R$ 749 | US$ 199 · R$ 999 |
| Bocal receptor E27 | US$ 19 · R$ 99 | US$ 25 · R$ 129 |
| Pilha-antena AA | US$ 9 · R$ 49 | US$ 12 · R$ 59 |
| Kit cômodo (1 TX + 4 bocais + 2 pilhas-antena) | US$ 239 · R$ 1.199 | US$ 299 · R$ 1.499 |

Custo industrial estimado do kit: ≈ US$ 95. Royalties de mercado: 4% das vendas líquidas (não exclusiva) ou 6% com exclusividade de lançamento mundial por 12 meses — mesmo padrão da Capa Piezo.

## 11. Registro

Projeto publicado em 19/12/2026. Proteção pretendida: modelo de utilidade no INPI (prazo de graça até 18/12/2027). Licenciamento aberto — quem assina primeiro leva a exclusividade de lançamento.
