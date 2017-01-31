Modules are the 'pieces' that make up every aspect of a spell.

**CONCEPT:**

***
There are 4 types of modules: Shape, Event, Effect, Modifier.

**Shape Modules:**
They are what initially cast a spell. A created spell cannot run without a shape module as it's head. Examples of shape modules would be like the Beam module. It creates a beam that runs the next module on it's target block or entity. Another would be the Self module. It runs the spell on the caster him/her/itself.

**Event Modules:**
A shape module must (or is recommended to) have an event module after it. Whenever something in a shape module happens that can be described as an 'event', that event is run if it's next in the queue of the spell.

An even module can be, for example: On Collide With Entity. This event will run the spell on the entity hit. Event modules tell the spell WHEN a thing is supposed to happen and where.

A beam module + on collide with entity event module would equate to a spell that runs every tick the beam hits an entity.

**Effect Modules:**
These are the most important part of the spell. They are what decide what effect is to be done like Leap, Gravity Well, Blink, etc... They are the "magical" part of the system.

An effect is best run after an event module. For example: On Collide With Block -> Blink will teleport/blink the caster or target (depends on the modifier) on the block collided passed from the event module.

**Modifier Modules**:
These modules are what modify every module if said module can support it. An Extend modifier module can be passed into a beam module, then the beam will be longer.
Modifiers fit anywhere, but will only ever be effective on a module if the module actually uses/checks for it.
