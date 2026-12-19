# Transmissor de cômodo — desenho final (Rev. A, 19/12/2026)

O transmissor é o coração do Bocal Sem Fio: um painel circular de teto que cria o campo de energia do cômodo em 6,78 MHz. Este documento fixa o desenho final para registro (anexo do modelo de utilidade no INPI) e para a foto comercial do produto.

## Forma e dimensões
- **Painel circular** Ø 1.800 mm, espessura 28 mm, carcaça em ABS branco fosco com anel de luz difusa na borda (indicador de campo ativo).
- **Peso:** ≈ 6,5 kg. Fixação: suporte central de teto com 4 parafusos + cabo de segurança de aço (queda impossível).
- **Alimentação:** 127/220 V bivolt automático (fonte chaveada interna 48 V/4 A). Consumo máximo 160 W; típico ≈ 109 W entregando 49 W úteis ao cômodo.

## Bobina transmissora (o desenho que importa)
- **6 espiras** de fio Litz 0,1 mm × 200, distribuídas em anéis concêntricos de Ø 1.200 a Ø 1.700 mm sob a tampa do painel.
- Indutância total ≈ **224 µH**; capacitor de sintonia em série ≈ **2,5 nF** (banco de capacitores de mica/NP0 em paralelo, 2 kV) → ressonância em 6,78 MHz.
- Corrente de operação 3–8 A (controle por amplitude); campo magnético ≈ 3,8 µT a 1 m com 3 A — abaixo da referência ICNIRP de ≈ 27 µT para a faixa.
- Blindagem: folha de alumínio aterrada sobre a bobina (lado do teto) concentra o campo para baixo e protege a fiação da casa.

## Eletrônica
- **Amplificador classe E com GaN** (EPC2035 ou equivalente), 150 W de pico, eficiência de estágio ≈ 88%.
- **Controle:** microcontrolador com detecção de carga por receptor (varredura de impedância), divisão de potência com prioridade para iluminação, e **proteção FOD** (objeto estranho metálico desliga o setor afetado em < 100 ms).
- **Indicadores:** anel de luz (verde = campo ativo; âmbar = objeto estranho; vermelho = falha) + LED de status.
- **Conectividade:** Wi-Fi/BLE para aplicativo (horários, intensidade por setor, consumo) — opcional, o painel funciona sem rede.

## Cone útil e limites (declarados)
- Cone útil: raio ≈ 2 m sob o painel, altura útil até ≈ 3 m.
- Um transmissor por cômodo; cômodos grandes usam dois painéis sincronizados.
- Eficiência ponta a ponta ≈ 45% no ponto típico (honesto: o ganho é liberdade de fiação, não economia de energia).

## Registro
Desenho final publicado em 19/12/2026 como parte do registro de autoria do Bocal Sem Fio; anexo do depósito de modelo de utilidade no INPI (prazo de graça até 18/12/2027). Hash SHA-256 do desenho técnico e da foto comercial publicados na página do projeto.
