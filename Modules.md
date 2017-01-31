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

## **MODULE CLASS STRUCTURE:**
***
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

    @RegisterModule // Annotate your module class with this to register it.
    // Class has to extend Module. Module can OPTIONALLY implement ITargettable to mark this module as "position specific"; IE: Accurate positioning and target is essential.
    public class ModuleEffectBlink extends Module implements ITargettable {

        // Class has to have an empty constructor.
        public ModuleEffectBlink() {}

        @NotNull
        @Override
        // The Itemstack to identify this module by during crafting of the spell.
        public ItemStack getRequiredStack() {
            return new ItemStack(Items.CHORUS_FRUIT_POPPED);
        }

        @Override
        // The general color of the module. Used in particle effects.
        public Color getColor() {
            return Color.MAGENTA;
        }

        @NotNull
        @Override
        // The type of module. IE: if it's an effect, modifier, event, or shape. This one is an effect
        public ModuleType getModuleType() {
            return ModuleType.EFFECT;
        }

        @NotNull
        @Override
        // The internal string ID to identify this module by. This string is used for serializing/deserializing.
        public String getID() {
            return "effect_blink";
        }

        @NotNull
        @Override
        // The readable name of the spell. Used in the worktable and pearl itemstack naming.
        public String getReadableName() {
            return "Blink";
        }

        @NotNull
        @Override
        // The description of the module. Mainly what it does. Used in the worktable.
        return "Will teleport the target to the position of the spell";
        public String getDescription() {}

        @Override
        // The amount of mana to consume per cast. 300 is an ok number. Beginners start with a default of ~100 unless modified by a pack author. 
        public double getManaToConsume() {
            return 300;
        }

        @Override
        // The amount of burnout to fill per cast. 200 is an ok number. Beginners start with a default of ~100 unless modified by a pack author. 
        public double getBurnoutToFill() {
            return 200;
        }

        @Override
        // This method is added from ITargettable. Do whatever you need to do here if you need a target location to run the spell at.
        public boolean run(@NotNull World world, @Nullable EntityLivingBase caster, @NotNull Vec3d target) {
            if (caster != null) {
                Utils.blink(caster, target.distanceTo(caster.getPositionVector()));
                return true;
            }
            return false;
        }

        @Override
        // This method is added from ITargettable. Do whatever you need to do here if you need a target entity to run the spell on.
        public boolean run(@NotNull World world, @Nullable EntityLivingBase caster, @NotNull Entity target) {
            if (caster != null) {
                Utils.blink(caster, target.getPositionVector().distanceTo(caster.getPositionVector()));
                return true;
            }
            return false;
        }

        @NotNull
        @Override
        // THIS IS NOT AN OPTIONAL THING TO OVERRIDE.
        // To make a functional Module class, you NEED to override the copy() method.
        // Set the return type to the class itself and copy the below code by readjusted to your (this) module class.
        public ModuleEffectBlink copy() {
            ModuleEffectBlink module = new ModuleEffectBlink();
            module.deserializeNBT(serializeNBT());
            process(module);
            return module;
        }
    }

A Modifier module is a little bit different:

Instead of overriding the run methods of a modifier module class, you'll want to first implement IModifier

    public class ModuleModifierExtend extends Module implements IModifier

And then override this:

	@Override
	public void apply(Module module) { }

The way this works is you get the module that is to be modified by this modifier. To modify this module, you access the attributes hashmap in the module and add x amount of units to your modifier's attribute. Attributes can be found in the Attributes class.

An example of the apply method:

	@Override
	public void apply(Module module) {
		int power = 2;
		module.attributes.setDouble(Attributes.EXTEND, module.attributes.getDouble(Attributes.EXTEND) + power);
	}

I'm getting the attribute of the module and adding 2 to it here. The attributes can then be accessed from that module's run method if it wants it.

**Extra things about Modules:**

A class can implement IContinuousSpell to have this spell run continuously while it's spell holder acts like a bow's drawback. This is used in the Beam class for example.


You can override this:

    public int getChargeUpTime() {
        return <AMOUNT IN TICKS. ~50 is average> ;
    }

to make the pearl holder act like a bow's charge up for the amount of ticks provided and then cast the spell.

You can get the caster's IWizardryCapability by this neat method:

	@Nullable
	public IWizardryCapability getCap(EntityLivingBase entity) {
		if (entity != null && entity instanceof EntityPlayer)
			return WizardryCapabilityProvider.get((EntityPlayer) entity);
		return null;
	}

You simple call getCap(EntityLivingBase) and it'll return a nullable cap. Don't forget to check for the null.

To add a particle effect to your module, you can override the following:

	public void runClient(@NotNull World world, @Nullable ItemStack stack, @Nullable EntityLivingBase caster, @NotNull Vec3d pos)

This method is run client side. You can run all your particles and sided shit here.

If your module is a shape module or something that can run the next module in the queue, use this field:

	@Nullable
	public Module nextModule = null;

The nextModule is the module after your current one that is to be run under the conditions of your current module.
So, for example, if your module is On Collide block, you can do nextModule.run(...) in your run module based on specific actions like if the raytrace in you On Collide Block actually hit a block.

If you need the final mana cost of the spell or final burnout cost of the spell, you can use these parameters:

	/**
	 * The final calculated cost of mana this spell consumes.
	 */
	public double finalManaCost = 10;

	/**
	 * The final calculated cost of burnout this spell fills.
	 */
	public double finalBurnoutCost = 10;

(10 is just a default).
These fields represent the final burnout/mana costs AT THAT POINT of the spell. In other words, it's the cost of the spell from your current module and all it's children ONLY. In other other words, the summative amount of mana/burnout from your module, its nextModule, it's nextModule's nextModule, etc...

If you need the percentage of burnout of an ENTITY like the caster/player to multiply by something, you can use:

	public double calcBurnoutPercent(IWizardryCapability cap) {
		return ((cap.getMaxBurnout() - cap.getBurnout()) / cap.getMaxBurnout());
	}

This number is between: 0 < x < 1.