# Blackjack on FPGA with HDMI Output

## 1. Project Information

| Parameter | Description |
|---|---|
| Author | Maciej Święch |
| University | AGH University of Krakow |
| Course | Digital Systems Design |
| Academic Year | 2026/2027 |
| HDL | Verilog |
| Development Environment | Gowin EDA |
| Hardware Platform | Sipeed Tang Nano 9K |
| FPGA Device | Gowin GW1NR-9 |
| Project Status | Planned |

## 2. Project Overview

The goal of the project is a simple Blackjack card game implemented on an FPGA.
The game is displayed on a monitor through the HDMI output of the board and controlled
with two buttons (HIT – take a card, STAND – end the turn). The player plays against
the dealer, who follows the standard rule of drawing cards until reaching 17 points.

## 3. Initial Requirements

### Functional Requirements

- [ ] Image output to a monitor through HDMI (640×480)
- [ ] Game control with two buttons (HIT / STAND)
- [ ] Random card drawing
- [ ] Basic Blackjack rules (card values, Ace as 1 or 11, bust above 21, dealer draws to 17)
- [ ] Displaying the cards of the player and the dealer
- [ ] Displaying the result of the round (win / lose / draw)

### Optional Features

- [ ] Card graphics with ranks and suits
- [ ] Simple animations (e.g. dealing a card)
- [ ] Betting and money balance
- [ ] Dealer character drawn on the screen

### Technical Requirements

- System clock frequency: 27 MHz (on-board oscillator), clocks for HDMI generated with a PLL
- Input interfaces: 2 on-board buttons
- Output interfaces: HDMI, on-board LEDs (debugging)
- External peripherals: HDMI monitor
- Other constraints: limited on-chip memory – the image will be generated on the fly, without storing a full frame

## 4. System Architecture

Planned main blocks:

```
buttons → game logic (FSM) ← random generator
                 ↓
video timing → image generator → HDMI output → monitor
```

| Module | Description |
|---|---|
| `top` | Top-level module |
| `clock_gen` | Generation of the clocks needed for HDMI (PLL) |
| `video_timing` | Horizontal / vertical counters and sync signals for 640×480 |
| `buttons` | Button debouncing |
| `random` | Pseudo-random number generator (LFSR) for drawing cards |
| `game_fsm` | Game state machine and point counting |
| `image_gen` | Generates the colour of each pixel (table, cards, text) |
| `hdmi_out` | TMDS encoding and serialization of the signal for HDMI |

## 5. Simulation and Verification

Planned:
- Testbenches for the main modules (video timing, game logic, random generator)
- Test of the HDMI output with a simple test image (colour bars)
- Testing of the game on the board

Results: TBD

## 6. FPGA Implementation Results

| Parameter | Result |
|---|---|
| LUT utilization | TBD |
| Flip-flop utilization | TBD |
| Block RAM utilization | TBD |
| DSP utilization | TBD |
| Target clock frequency | TBD |
| Worst Negative Slack (WNS) | TBD |
| Timing constraints met | TBD |

## 7. References and External Resources

- Sipeed Tang Nano 9K documentation
- Gowin FPGA documentation
- DVI / HDMI (TMDS) specification
