The **artifact** fairy chess engine will support the following chess variants: 

| Variant            | Rules |
|--------------------|-------|
| Standard           | Essentially... |
| Capture the King   | Win by capturing the king! |
| No Castling        | Standard rules, but _the king cannot castle_. |
| Self-Capture       | You can now _take your own pieces_. |
| Torpedo            | Pawns can now move two squares forward always. En passant can also now happen almost anywhere on the board. |
| Early Promotion    | You can now have the option to promote pawns on the square right before the promotion square. Early Promotion is _optional_ (unlike normal promotion which is _forced_.) In Early Promotion, you can promote to: <br>- A **Knight**<br>- A **Bishop**<br>You cannot promote a Knight or Bishop in normal promotion anymore. |
| Dash               | Alongside all other moves, you can choose to _empower_ your king, giving it the option to dash. A dash allows the king to move two squares in any direction (like the queen). You cannot empower an already empowered king. Normal king moves keep your king empowered, but if you make a dashing move (two squares), your king is unempowered, and you must use another move to empower it for another dash. |
| Walls              | Pawns can now capture directly in front of them. |
| Leap               | Your king now moves like a Knight. |
| Ice                | Knights can now _no longer_ capture pieces. Any piece they can see is _frozen_. |
| Fusion             | If a piece captures another piece, it can gain the movements of those pieces! <br><br>The following fusions are possible:<br>- **Knight + Bishop**: Archbishop (moves like Knight + Bishop)<br>- **Knight + Rook**: Empress (moves like Knight + Rook)<br>- **Bishop + Rook**: Queen<br>- **Queen + Knight**: Amazon |
| Forced-Capture     | If you can capture, you must. Win by capturing the king! |
| King of the Hill   | You win if your king reaches one of the four center squares. |
| Three Check        | Win if you check the opp king three times. |
| Explosion          | Pieces _(now pawns)_ can now explode, taking out themselves and every piece in their line of sight _including friendly pieces!_ Explosions are not forced and take a move to enact. |
| Capitalist         | Takes place on a 10x8 board.<br><br>Next to the rooks on the edges are two **Investors**!<br>Investors:<br>- Can jump two squares orthogonally or diagonally _(even if pieces are in the way)_<br><br>At the start of your turns (right before you make a move):<br>- Gain **2 points** + **1 point per Investor you have**.<br>- Moves now cost **1 point** per square travelled (rounded).<br><br>Additional moves:<br>- **Pass**: costs 0 points, skips your turn<br>- **Swap**: costs 20 points, swap any two of your pieces _(excluding the king)_<br>- **Summon**: costs 40 points, summon a pawn on the second rank |
| Duck               | After your move, you can place a duck that cannot be captured taking one square, hindering your opponent's movement. |
| Pawndown           | Pawns can now only move one square at a time. Pawns can now move _backwards_. Each of your moves now can move two pieces: a pawn and a piece. You can choose to not move a pawn or piece, or make a _passing move_. |
| Swap               | At any point, you can use a **Swap** move to swap pieces with similar value alternatives. This uses your turn. <br><br>New pieces:<br>- **Prince** (King move)<br>- **Nightrider** (Knight but multi-jump)<br>- **Chancellor** (Rook + Knight)<br>- **Archbishop** (Bishop + Knight)<br><br>Allowed swaps:<br>- Knight / Bishop / Prince<br>- Rook / Nightrider<br>- Queen / Chancellor / Archbishop |
| Archer             | Bishops are replaced with Archers. <br><br>Archers:<br>- Can move (not capture) to any square directly adjacent (like a King)<br>- Can capture on any square two squares away orthogonally (not diagonally), even if a piece is in the way<br>- Do _not_ go to the captured square when capturing |
| Slowdown           | After moving a piece, you can't move that piece again on your next move. |
| Crowns             | When you promote:<br>- All pawns are promoted to the **Prince** piece _(moves like King)_. |
| Boosters           | Bishops and Rooks _(not Queens)_ can now jump a single square over friendly pieces! |
| Gothic             | Applied on a 10x8 board.<br>Involves two new pieces: the Archbishop and Chancellor. |
