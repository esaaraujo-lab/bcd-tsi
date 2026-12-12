# BCD TSI — mapeamento Traktor para Behringer BCD3000 (v3)

Mapeamento **Generic MIDI** (arquivo `.tsi`) para usar a controladora
**Behringer BCD3000** no **Traktor**, na versão **v3**, com os LEDs
corrigidos e uma camada shift.

Arquivo: [`BCD3000-Traktor-v3.tsi`](BCD3000-Traktor-v3.tsi)

## Como instalar

1. Ligue a BCD3000 e abra o Traktor.
2. **Settings → Controller Manager**.
3. Em **Device**, clique em **Add... → Import** e escolha o arquivo
   `BCD3000-Traktor-v3.tsi`.
4. Em **In-Port** e **Out-Port**, selecione **BCD3000**.
5. Pronto. Os LEDs acendem conforme o estado dos decks.

## O que a v3 traz

- **Comandos modernizados**: o `.tsi` original era da era do Traktor 3 LE.
  Os comandos antigos foram trocados pelos equivalentes do Traktor atual
  (Jog Turn, Deck Flavor, FX Knob 1–3, Dry/Wet, FX Unit On,
  Effect Selector, Beat Tap, Beatjump, Quantize).
- **Camada shift** — segure o botão **FX On** e use:
  - **Search << / >>** (cada deck): Load Previous / Load Next
  - **Set Cue**: Loop In
  - **Reloop**: Loop Out
  - **Sync**: Flux On
- **LEDs corrigidos** (os 25 LEDs da controladora):
  - Os LEDs do **FX ▲ / FX ▼ / FX On** acendem juntos quando a unidade
    de FX do deck selecionado está ligada. (Antes, FX ▲/▼ eram comandados
    por seleção de efeito/beatjump e não mostravam o estado do botão.)
  - O LED do **Sync** também acende com o **Flux** ligado.

## Comportamento dos LEDs do FX

Os botões de FX são compartilhados entre os decks. Os LEDs do FX mostram
o estado do deck selecionado pelos botões **Cue Select A / Cue Select B**:

- Cue Select A → os LEDs do FX mostram o deck A.
- Cue Select B → os LEDs do FX mostram o deck B.

O LED **Action** acende com o **Quantize** ligado no deck selecionado.
Isso é o comportamento esperado do mapeamento.

## Observações

- A BCD3000 é class-compliant no macOS (não precisa de driver) e usa o
  canal MIDI 1.
- Load e Loop (da camada shift) não têm LED porque os botões
  Search / Set Cue / Reloop não têm LED físico na controladora.
- Mapeamento testado no Traktor com a BCD3000 (LEDs do FX confirmados).
