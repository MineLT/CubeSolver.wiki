### Here is the explanation of how our algorithm work to solve rubik's cubes.

Our first idea was to solve the cube as it's done in blind speedcubing because we wouldn't have to code movements to change the representation of the cube in the code. We only needed a representation of the scrambled cube and we could solve it. We coded this with the basic Pochmann method but it was very slow (~ 300 moves to solve the cube), so we started searching for faster blind methods. We learned about the [Beyer-Hardwick method](https://www.speedsolving.com/wiki/index.php/Beyer-Hardwick_Method) to solve the edges. It was really fast, so we decided to use it. Then Lucas had the brilliant idea that we have an advantage over blind speedsolvers: we can modify the representation of the cube in our 'head'(ie. our program). We were reconsidering our first decision to not code any movement in our code but it was necessary to be faster. So we needed the fastest way to solve corners. He then had another brilliant idea, solving corners of a 3x3x3 cube is like solving a 2x2x2 cube! So we choosed to use the [Ortega method](https://www.speedsolving.com/wiki/index.php/Ortega_Method) to solve corners. That's the main idea of our algorithm, here is some more in depth explanation.

**Remember that this absolutely not the fastest method to solve a cube, it was only the simplest for us with basic knowledge of coding.**

### First part: solving corners

As we explained, we solve corners using the Ortega method. The principle is to get all white corners on the white face, all yellow corners on the yellow face then, you only have 5 cases to solve corners.

- We choosed to place white corners first.
- We first check if there is any corners already well placed.
- Then, while all white corners are not well placed:
  - We first check if the Yellow-Green-Orange (called JVO (french initials of the three colors) in the code) corner has white (i.e if one of his sticher is white).
  - If it's the case, we look where there is place to put the corner on the white face.
    - We do the coresponding moves to place the corner on the white face with the white sticker of the corner facing the white face.
  - If it's not the case, we check another corner until we find one and repeat previous steps.
- When all white corners are on the white face with their white sticker facing the white face, all yellow corners are now
 on the yellow face.
- We now need to align corners (make yellow sticker of each corner facing the yellow face of the cube)
- The Orthega method gives us method to do this (it's like [OLL](https://www.speedsolving.com/wiki/index.php/OLL) but without placing edges so algorithms are shorter). So we detect the case by looking at where are placed yellow stickers of corners and apply the corresponding algorithm.
- We then look at colors of corners to know in which case of the Orthega method we are.
- We apply the corresponding algorithm.

Corners are now solved!

### Second part: solving edges

As we eplained previously, we use the Beyer-Hardwick method to solve edges. The principle is to use an edge as a buffer, look where this edge need to go then look at the edge at this location and look where this edge need to go. Every combination of 2 edges (because even if we look at 3 edges, the first one we look is always in the place of the buffer and we only place two of them, the one located in the buffer, the first, and the one located at the place of the previous one) is listed in this method, so we apply the corresponding moves and the first edge (the one in the buffer) and the second (the one located in the place of the previous one) will be send to their good location. We continue this process until the cube is solved.

- We first look if there is any already well placed edge.
- We then look if there is any inverted edge (edge in their position but reverted), we will solve them at the end.
- We look at the edge in the buffer place (we chose the BLUE-RED one).
  - If the edge is the buffer itself, we look for the first two free locations (locations where this is not the correct edges present there) and we do the corresponding algorithm to get a new edge in the location of the buffer.
  - If not, we look where this edge need to go:
    - If the edge in this location is the buffer (BLUE-RED edge), we find a free place for this edge and we apply the algortihm that will send the first edge to her place, send the buffer to the free place and send the edge in the free place to the buffer place.
    - If the edge is not the buffer, this is a normal case and we look where this edge need to go and we apply the corresponding algortihm.
- We repeat this until all edges are in their correct place.
- We will now treat the problem of inverted edges, if there was one inverted edge at the start of the solve, the buffer is neccessarily inverted at the end. If there was more than one edge inverted at the start, it depends on the case.
- The goal is to bring inverted edges on the top face and apply algorithm that invert edges
- If an inverted edge is already on the top face we don't touch it.
- If an inverted edge is on the rest of the cube, we check what places on the top face are free and we apply moves to bring it there.
- Depending on the number of edges and where they areplaced, we use different algortihm (algorithm that invert two edges facing each other, algortihm that invert two edges next to each other ...)
- When all edges are inverted:

#### The rubik's cube is solved! FINALLY!

### Pre-solve moves

The previous method gave us way faster solves (80-100 moves) but we wanted to be faster. Our algorithm is not perfect and due to how it's coded (always checking for corners in the same order...), a slight change at the start of the solve can make a big difference afterward. So we thought about testing a combination of 2 moves before solving it to see the impact it would have on the rest of the solve. Thus, we test all combinations of 2 moves before solving the cube and we keep the shortest solution (taking in count pre-solve moves of course). Hence we are solving 262 cubes, as it was pretty fast to solve one cube, doing this was not a problem.
So we do each of those couples before solving the cube and we keep the sortest solve : 

```
R concatened with L, L', L2, F, F', F2, D, D', D2, U, U', U2, B, B', B2
R' concatened with L, L', L2, F, F', F2, D, D', D2, U, U', U2, B, B', B2
R2 concatened with L, L', L2, F, F', F2, D, D', D2, U, U', U2, B, B', B2
L concatened with F, F', F2, D, D', D2, U, U', U2, B, B', B2
L concatened with F, F', F2, D, D', D2, U, U', U2, B, B', B2
L2 concatened with F, F', F2, D, D', D2, U, U', U2, B, B', B2
F concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2, B, B', B2
F' concataned with R, R', R2, L, L', L2, D, D', D2, U, U', U2, B, B', B2
F2 concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2, B, B', B2
B concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2
B' concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2
B2 concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2
U concatened with R, R', R2, L, L', L2, F, F', F2, D, D', D2, B, B', B2
U' concatened with R, R', R2, L, L', L2, F, F', F2, D, D', D2, B, B', B2
U2 concatened with R, R', R2, L, L', L2, F, F', F2, D, D', D2, B, B', B2
D concatened with R, R', R2, L, L', L2, F, F', F2, B, B', B2
D' concatened with R, R', R2, L, L', L2, F, F', F2, B, B', B2
D2 concatened with R, R', R2, L, L', L2, F, F', F2, B, B', B2
```

Each solution is also optimized. The principle of our algorithm is to concatenate little algortihm solving cases, it is possible that two moves are cancelling each other (an R followed by and R' etc), so we delete those useless moves from the soluton.

Regarding of counting moves to know which solution is faster, we are counting all '2 moves as two movements. Our robot is able to turn opposed faces (R and L faces, U and D faces, B and F faces) at the same time, it's very interesting because M, S and E moves (which became L'R, F'B and D'U) are very often used in the Beyer-Hardwick method. We can do two movements at the same time, thus RL count as only one movement, R2L count as only two movements etc.

Doing this can be very interesting and bring solves of 65 moves in average (normal count of moves, R2 = 1 move etc).

For example, we let our program run for hours searching for the fastest solution it could find, here it is:
```
Scramble (blue face front, yellow face up): B R' D' R U2 L2 B2 D B2 L2 D2 F R F2 D' B2 L2 B D F2 L2 B2 R' B' D2
Solve (without pre-solve moves): R2UF'U'FDL2U'L2U2F2U'F2UFLF2B2R'F'RF2B2L'ULDU'F'UFD'UL'U2BRDU'B'U2BD'UR'U2B'L'F2B2RBR'F2B2LB'DRL'B'R'LD'RL'BRLFB'D2F'B
Solve (with pre-solve moves): L'B' R2U'L'FUFUF'D'URL'B2R'LUR'LF'RF'BU'FUFB'L'R2FB'D2F'B (the solve is pretty insane though!)
```
You can see that the first two moves ' L'B' ' are ***VERY*** interesting and divide the lenght of the solve by two!

#### That's it for our algorithm!