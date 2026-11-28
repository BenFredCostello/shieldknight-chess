# Shieldknight Chess

Normal chess, except every knight carries a shield on one side.

**Play:** https://benfredcostello.github.io/shieldknight-chess/

## The rule

- Each time you move a knight, you choose one of 8 directions for its shield (shown as a brass bar).
- No piece can capture the knight from the side its shield faces: nothing on that file, rank or diagonal, including kings and pawns.
- Enemy knights can always capture it, and so can anything from the other 7 directions. Shielded knights still block lines.
- You can't turn a knight without moving it. Knights start facing forward.

## Features

Play a bot (easy / medium / hard, runs in a Web Worker) or a friend on the same screen. Tap or drag to move, works on touch screens. Undo, flip board, move list.

Moves use a simple wire format (`g1f3:1` = from, to, promotion, shield facing 0–7, where 0 = toward rank 8, going clockwise), ready for adding online play later.
