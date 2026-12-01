# Hiss Heist — Maodie at Home

A Unity 2D platform game for UCI GDIM 31 Final Milestone 2.

[Play in your browser](https://wanqiliang.itch.io/hiss-heist)

[Download the Unity project](Hiss-Heist-Unity-Project.zip). Extract it into a folder and open that folder in Unity Hub.

Knock the cat food, toilet paper roll, yarn ball, and glass tumbler onto the living-room floor in ten seconds. The glass is on the top shelf. An item that lands on another shelf still needs to reach the floor.

- **A / D** move
- **W** jump
- **S** crouch
- **Space** swat and hiss

## Run and build

Open this project in Unity 6000.5.5f1. Open `Assets/Scenes/MaodieAtHome.unity`, enter Play Mode, and click **Start**. To export the web player, install Web Build Support and use **Hiss Heist → Build Web Player**. The build goes to `Builds/MaodieAtHome-Final-Web`.

## Milestone 2 Devlog

After I put the glass on the top shelf, I thought of a problem. What if it hits a lower shelf on the way down? The old check in `Kickable.OnCollisionEnter2D` only looked at how far below the original shelf the collision happened. So the glass could disappear and get checked off while it was still on a shelf. You've only got 10 seconds, so it's easy to think it already hit the floor.

I moved the landing check into `Kickable.CheckLanding`. Now it checks what the item hit, how high the contact point is, and whether the surface faces up. The item has to hit something on the ground layer, and the contact point has to be close to `HomeLayout.Floor`. If the glass lands on a lower shelf, it stays there and you can swat it again. Once it hits the floor, the effect plays, you get points, and the item gets checked off. `GameController` only counts it as a win when all four items are on the floor.

## Credits

Based on the instructor’s [Final-2D Unity starter](https://github.com/UCI-GDIM31/Final-2D). The project uses the course UI, tiles, sound effects, explosion animation, and music. Maodie’s full-body and tail frame sequences were produced with Claude-assisted tools.
