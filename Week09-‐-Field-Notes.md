What does the page invite the visitor to do?

Pocket Garden asks the visitor to name something they would like to grow, such as patience, courage, or a new idea. Their answer becomes a seed that they can water until it blooms.

The interaction connects an abstract intention to a visible process. Each click represents a small act of care, and the garden changes in response. I wanted the visitor’s actions to feel connected rather than like separate button demonstrations.

How does the page communicate what is possible?

The question and placeholder text introduce the first action. The “Plant a seed” button explains what submitting the answer will do. Watering is initially disabled, then becomes available after planting.

The page provides feedback through the illustration, written responses, button labels, progress indicator, and growing notes. These changes help communicate both what has happened and what the visitor can do next.

One possible weakness is that visitors might overlook the water button while it is disabled. A peer test would help determine whether the planting response makes the next step clear enough.

What changed when I introduced visitor input?

The visitor’s words give the garden a personal meaning. Growing “patience” feels different from growing “a new idea,” even though both follow the same visual sequence. The page includes the intention in its responses, acknowledging what the visitor contributed.

The page also responds to an empty answer by asking for an intention and offering examples. Unexpected words are accepted because the question is open-ended. There does not need to be a correct answer.

What does the page need to remember?

The page remembers the intention and the number of waterings during the visit. The first watering reveals a sprout, the second produces more growth, and the third reveals a flower.

This makes the same action produce different results depending on what happened before. Once the flower blooms, the water button becomes disabled and reads “Fully grown.” “Start again” clears the previous garden and its notes. Refreshing the page also creates a fresh start.

What was challenging about describing a response through code?

A central challenge was keeping the different kinds of feedback consistent. The plant, response text, progress indicator, and controls all need to represent the same stage.

HTML provides the structure, CSS describes the plant’s possible appearances, and JavaScript decides when those appearances change. JavaScript also creates new list elements for the growing notes, turning the visitor’s actions into a visible history.

This helped me think about an interaction as a sequence of states, rather than just a click followed by a change.

When does the interaction feel meaningful?

The interaction feels meaningful when the visitor can connect their attention to the garden’s growth. The flower is a consequence of their participation, and the intention gives that consequence a personal context.

The ending also matters. Disabling watering after the flower blooms communicates that the garden has received enough care. The visitor can enjoy the result or choose to begin again.

Testing and Reflection

I asked another person to try Pocket Garden without explaining how it worked first. They found the interaction simple and easy to follow, but felt that the experience could include more animation.

Based on their feedback, I would add a brief watering animation, gently unfolding leaves, and a more gradual blooming effect. These changes could make each click feel more connected to the garden’s growth and give visitors more noticeable feedback.