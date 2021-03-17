# Design questions

My main design question is, what are those elements that will be conducive to making the player's ride on the rollercoasters feel like a "metaphor"? The second main design question: Is the experience on the rollercoaster enough for this metaphor? Should my attention be spent more on the rollercoaster's design or are scenes in-between necessary?

_24-02-2021_

Started thinking about prototype 3. The strongest contenders are : 
- A Kendo combat game with elements from other games that I liked. I always liked this sport and I was good at it in college. It combines speed and reflexes, but also explosiveness and cunning.
- A dramatic shopkeeper game. Gangsters invade your shop at night. Defend it then and cook during the day. Place traps to prepare for them?
- A more advanced builder game.
- A game where you walk around and peddle wares to people who do the real hero's job. I've always liked games where you just trade things and manage a business basically.
 I.e., a peddling merchant throwing sacks of goods at passing adventurers, and refilling stocks along the way by trading  and buying goods to sell.

I put up a simple menu, and imported game assets from prototype 2. 
I'm going to test run the Kendo idea. Should it have a 3rd person view with a centered camera aim lock, or a first-person view?

Day's results:

- I have a basic controller and scene environment setup. The controller will be very discrete and translational, not continuous. It may slerp for certain inflection movements. Also added special key-press movements like the Thunder step move in Kendo (need to press shift and arrow keys at the same time).
- I iterated something for a very deliberate Kendo-based shunpo/movement system. it uses a UNIT action system that I made up.
- Flowing, deliberate, discrete movement. As sensei would say, like a moving mountain, or someone looking far at the horizon. :: Add a mountain background.
- Added a calming water pond and sakura petals for effect. Zen is the desired sensation.
- Idea: Add moving words that are influenced by the player / enemy's very deliberate/intentional shunpo. Haikus or some kind of poetry? Movement-Poetry. Merging poetry and combat together deeply.
- The explosiveness and intent of Kendo movements must be felt.

Questions: Does the enemy mirror the player's movement? Can the player circle around the enemy and vice-versa? (Circle-discrete movement)

_28-02-2021_

I decided today to the peddling merchant idea instead. I'm not sure I can pull the Kendo idea in the timeframe I have (without being very glitchy). Hnmn...

Day's results:

- I played back Skyrim's whiterun marketplace area again to get immersed in the merchant idea. Got a few tips! Was actually worth and enjoyable.
- I researched the medieval merchant's life a bit, was useful.
- I laid down a big chunk of the UML for the game. If I can specify/lay out requirements clearly, then the implementation which is separate is going to be clear, so the game design will be clear. Hopefully. This is a bit of an experiment, but so far I think it's a good idea. I will then worry about implementing the functions in Unity, without worrying about the graphical view handling details.

_02-03-2021_

Continuing on with iterations. I don't know what the game is yet. I added a bezier curve editor with the goal of putting the player on it like a railcoaster, after noticing that a large building looked like a distant goal to reach. Maybe a roadtrip game?

_03-03-2021_

I settled on a railcoaster death trivia game. The player has flashbacks about ridiculous memories (e.g., how many twinkies they ate on a particular day). If they fail to recall the facts, they fall off their seat and die! Hmm... This idea is feasible.

_08-03-2021_

It's become an educational game narrative! Make your child answer these math questions correctly OR THEY WILL FALL TO THEIR DEATH AND EXPLODE!
The railcoaster is an interesting narrative foil. The player's performance/decision could alter the path of the demonic railcoaster at runtime (e.g., going towards an unbuilt deadend vs. looping back to a safe place). The railcoaster becomes a clear and engaging metaphor of decision-making risks and vertigo. I'm experimenting with tiny railcoaster paths. Simply putting a camera on the FPS player and making that player object a path follower attached to the railcoaster does the trick. Bézier curves are a God send. On a side note, these curves and the trailrenderer component go quite well together: interesting to think about what kinds of effects one could have.
What about a museum of tiny railcoasters? Small experiences -- Walk on a miniature railcoaster with its own specific quirks and tailored questions/themes. Or the original plan which is to have a gigantic railcoaster, to accentuate the danger.

_16-03-2021_

Fixed the seat unfair ejection!
My design question revolves around the idea of the rollercoaster as a metaphor. Riding the rollercoaster is supposed to make the player feel or experience something related to what the theme of the game is.
My main design question is, what are those elements that will be conducive to making the player's ride on the rollercoasters feel like a "metaphor"? The second main design question: Is the experience on the rollercoaster enough for this metaphor? Should my attention be spent more on the rollercoaster's design or are scenes in-between necessary?
