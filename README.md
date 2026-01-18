# Mosaic Mini

Web-based implementation of the strategic board game "Mosaic".  
Stack your pieces, trigger chain reactions, and be the first to place all your stones!

## Features
- **3D Stacking Logic**: Pieces are placed on a 5-layer pyramid structure.
- **Auto-Placement**: Forming a 2x2 base with 3+ same-colored stones triggers an automatic placement on the layer above.
- **Chain Reactions**: Strategic placement can trigger cascading moves.
- **CPU Opponent**: Challenge 3 difficulty levels:
  - **Level 1**: Beginner (Random)
  - **Level 2**: Intermediate (Tactical)
  - **Level 3**: Advanced (Deep Lookahead AI)
- **Responsive Design**: Playable on Desktop and Mobile devices.

## How to Play
1. **Objective**: Be the first player to place all 13 of your stones.
2. **Placing a Stone**:
   - You can place a stone on any empty cell in the bottom layer.
   - To place on upper layers, there must be a 2x2 square of stones directly beneath.
3. **Auto-Placement Rule**:
   - If a 2x2 square is formed and 3 or more of the 4 supporting stones are the same color, a stone of that color is automatically placed on top.
   - This can trigger further auto-placements (Chains).
4. **Neutral Stone**: The center of the board starts with a neutral stone helping to form bases.

## Setup
Simply open `index.html` in any modern web browser. No installation or server required.

## Tech Stack
- HTML5
- CSS3 (Responsive, Animations)
- JavaScript (Vanilla, Minimax AI)

## License
MIT License
