Modules are the 'pieces' that make up every aspect of a spell.

## **CONCEPT:**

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

## **MODIFIER CLASS STRUCTURE:**
***
```java
package com.teamwizardry.wizardry.common.module.effects;

import com.teamwizardry.wizardry.api.spell.ITargettable;
import com.teamwizardry.wizardry.api.spell.Module;
import com.teamwizardry.wizardry.api.spell.ModuleType;
import com.teamwizardry.wizardry.api.spell.RegisterModule;
import com.teamwizardry.wizardry.api.util.Utils;
import net.minecraft.entity.Entity;
import net.minecraft.entity.EntityLivingBase;
import net.minecraft.init.Items;
import net.minecraft.item.ItemStack;
import net.minecraft.util.math.Vec3d;
import net.minecraft.world.World;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.awt.*;

/**
 * Created by LordSaad.
 */
@RegisterModule
public class ModuleEffectBlink extends Module implements ITargettable {

    public ModuleEffectBlink() {
    }

    @NotNull
    @Override
    public ItemStack getRequiredStack() {
        return new ItemStack(Items.CHORUS_FRUIT_POPPED);
    }

	@Override
	public Color getColor() {
		return Color.MAGENTA;
	}

	@NotNull
	@Override
    public ModuleType getModuleType() {
        return ModuleType.EFFECT;
    }

    @NotNull
    @Override
    public String getID() {
        return "effect_blink";
    }

    @NotNull
    @Override
    public String getReadableName() {
        return "Blink";
    }

    @NotNull
    @Override
    public String getDescription() {
        return "Will teleport the target to the position of the spell";
    }

    @Override
    public double getManaToConsume() {
	    return 300;
    }

    @Override
    public double getBurnoutToFill() {
	    return 200;
    }

    @Override
    public boolean run(@NotNull World world, @Nullable EntityLivingBase caster, @NotNull Vec3d target) {
	    if (caster != null) {
		    Utils.blink(caster, target.distanceTo(caster.getPositionVector()));
		    return true;
	    }
	    return false;
    }

    @Override
    public boolean run(@NotNull World world, @Nullable EntityLivingBase caster, @NotNull Entity target) {
	    if (caster != null) {
		    Utils.blink(caster, target.getPositionVector().distanceTo(caster.getPositionVector()));
		    return true;
	    }
	    return false;
    }

    @NotNull
    @Override
    public ModuleEffectBlink copy() {
        ModuleEffectBlink module = new ModuleEffectBlink();
        module.deserializeNBT(serializeNBT());
	    process(module);
	    return module;
    }
}```