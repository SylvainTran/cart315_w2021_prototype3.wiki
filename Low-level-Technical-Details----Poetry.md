# Concept

A first iteration is to use the Transform component of the player's game object to apply regular linear transformations (translation mainly).

The intention was to create a very intention and discrete movement controller. As such, every key press is meaningful. 

However, a major component of Kendo is the notion of weight transfer or counterbalance. There is a **torque ** force applied during the movement of the rising sword. The hind leg accumulates tension while the front leg pulls down firmly, or stomping. The momentum where the weight is shifted from the hind leg to the stomp is explosive but critical in that movement's success. The effect is a thundering sound on the ground (lightning step) and a strong sword slice that could cut a rock.

These details are interesting for designing the impact of the movement and animation. I do not think it would be beneficial or interesting to create a realistic Kendo simulator, however, although the learning prospects for game mathematics and physics here are excellent. I will attempt to recuperate the concepts that make this interesting, without going to deep into the physics of it. Timing, weightfulness, explosiveness and grace are the factors. These factors can be joined with creative elements like poetry. What if the swordsman was a poet?

## Implementation

One must enable isKinematic to continue using transform related operations on the rigidbody. I also need to experiment with torque. The scale of the model will be important too, that is something to finalize early on.