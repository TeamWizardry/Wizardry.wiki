Wizardry's spells operate on SpellStacks. You can sort of imagine them like ItemStacks except they only parse and manage them instead of physically holding them.

This is part of the SpellStack class we're going to walk through first:

	public HashMap<Item, Module> fields = new HashMap<>();
	public ArrayList<Module> compiled = new ArrayList<>();

	public SpellStack(List<ItemStack> inventory) {
		List<List<ItemStack>> branches = brancher(inventory, ModItems.FAIRY_DUST);
		if (branches.size() != 2) return; // If no fairy dust was found to split the spell twice, stop.

		// PROCESS FIELDS
		List<List<ItemStack>> fieldLines = brancher(branches.get(0), Items.WHEAT_SEEDS); // Get all the fields before the fairy dust.
		if (fieldLines.isEmpty()) return; // If no fields where found stop.

		for (List<ItemStack> fieldLine : fieldLines) {
			Deque<ItemStack> queue = new ArrayDeque<>(fieldLine);

			ItemStack stack = queue.pollFirst(); // Get the head module of the field. PollFirst removes it from the list too.
			if (!(identifiers.contains(stack.getItem())))
				continue; // If the field doesn't start with an identifier, skip.

			Module head = ModuleRegistry.INSTANCE.getModule(queue.pollFirst());
			if (head == null) continue;
			if (head instanceof IModifier) continue;

			head.processModifiers(new ArrayList<>(queue)); // Everything else gets processed as a modifier.

			fields.put(stack.getItem(), head);
		}

		List<List<ItemStack>> lines = brancher(branches.get(1), ModItems.DEVIL_DUST); // Get all the code lines of the second half of the spell.

		// PROCESS CHILDREN OF LINE HEADS
		for (List<ItemStack> line : lines) {
			Deque<ItemStack> queue = new ArrayDeque<>(line);

			for (ItemStack ignored : line) {
				if (queue.size() <= 1) break;
				if (fields.containsKey(queue.peekLast().getItem())) {
					Module lastField = fields.get(queue.pollLast().getItem());
					if (fields.containsKey(queue.peekLast().getItem())) {
						Module beforeLastField = fields.get(queue.peekLast().getItem());
						beforeLastField.nextModule = lastField;
					}
				}
			}

			if (queue.peekFirst() != null && fields.containsKey(queue.peekFirst().getItem()))
				compiled.add(fields.get(queue.peekFirst().getItem()));
		}
	}

	@NotNull
	public static List<List<ItemStack>> brancher(List<ItemStack> inventory, Item identifier) {
		List<List<ItemStack>> branches = new ArrayList<>();
		List<ItemStack> temp = new ArrayList<>();
		for (ItemStack stack : inventory) {
			if (ItemStack.areItemsEqual(new ItemStack(identifier), stack)) {
				if (!temp.isEmpty()) branches.add(temp);
				temp = new ArrayList<>();
			} else temp.add(stack);
		}
		if (!temp.isEmpty()) branches.add(temp);
		return branches;
	}

Ok first things first:

	public SpellStack(List<ItemStack> inventory) {

The input to create a spellstack is a stream of items with order preserved.

The way the system works, briefly, is by splitting spell parsing into 2 halves. The first half (pre-fairy dust) is where all the "fields" are stored. The second half (post-fairy dust) is where all the "execution" or "order" or "linking" of the fields takes place.

What I mean by "fields" is a set of identifiers used. You can convert them to pseudo code like so:

	public Module blink = new ModuleBlink();
	public Module onCollide = new ModuleOnCollideBlock();
	public Module beam = new ModuleBeam(Modifiers: EXTEND, EXTEND, EXTEND, ...);
	> FAIRY DUST SPLITTER
	public void run() {
		if (beam.hitBlockSuccessfully) -> beam.run(onCollideBlock);
		-> onCollideBlock.run(blink);	
	}

So first of all, we need to split the stream of items into the 2 halves with the splitter item being (TEMPORARILY, MAY HAVE CHANGED) fairy dust.
So we first did:

		List<List<ItemStack>> branches = brancher(inventory, ModItems.FAIRY_DUST);
		if (branches.size() != 2) return; // If no fairy dust was found to split the spell twice, stop.

Now to actually parse the fields, we have the following:

		// PROCESS FIELDS
		List<List<ItemStack>> fieldLines = brancher(branches.get(0), Items.WHEAT_SEEDS); // Get all the fields before the fairy dust.
		if (fieldLines.isEmpty()) return; // If no fields where found stop.

		for (List<ItemStack> fieldLine : fieldLines) {
			Deque<ItemStack> queue = new ArrayDeque<>(fieldLine);

			ItemStack stack = queue.pollFirst(); // Get the head module of the field. PollFirst removes it from the list too.
			if (!(identifiers.contains(stack.getItem())))
				continue; // If the field doesn't start with an identifier, skip.

			Module head = ModuleRegistry.INSTANCE.getModule(queue.pollFirst());
			if (head == null) continue;
			if (head instanceof IModifier) continue;

			head.processModifiers(new ArrayList<>(queue)); // Everything else gets processed as a modifier.

			fields.put(stack.getItem(), head);
		}

So what we first do is get the first half of the spell (see: branches.get(0);), and then we split THAT into the separate fields. At the time of this writing, the item splitting each field (Or in technical terms of pseudo code, acting like the line break ';') is Wheat Seeds. 

		List<List<ItemStack>> fieldLines = brancher(branches.get(0), Items.WHEAT_SEEDS); // Get all the fields before the fairy dust.

Then we start looping through the list.

In each iteration of the loop, we get a list holding the items representing each field. Identifier, Type, Modifiers, and all excluding the wheat seeds.

We converted this list into an arrayDeque.

			Deque<ItemStack> queue = new ArrayDeque<>(fieldLine);

An arrayDeque is a neat list that has methods for order and queue managing.
Then we get the first item in the list which **MUST** be an IDENTIFIER.

			ItemStack stack = queue.pollFirst(); // Get the head module of the field. PollFirst removes it from the list too.

The identifier acts as the key or representative of the module.
In pseudo code such as

	public Module potatoesAreCool = new BlinkModule();

The identifier is "potatoesAreCool". At the time of this writing, there's a manually set list of items that act as identifiers.

	public static Set<Item> identifiers = new HashSet<>();

	static {
		identifiers.add(Items.GOLD_NUGGET);
		identifiers.add(Items.ROTTEN_FLESH);
		identifiers.add(Items.SPECKLED_MELON);
		identifiers.add(ModItems.FAIRY_WINGS);
		identifiers.add(Items.BEETROOT);
		identifiers.add(Items.SPIDER_EYE);
		identifiers.add(Items.PUMPKIN_SEEDS);
		identifiers.add(Items.GHAST_TEAR);
		identifiers.add(ModItems.FAIRY_IMBUED_APPLE);
		identifiers.add(Items.STRING);
		identifiers.add(Items.BONE);
	}

But This may have changed to a new system that allows other mods to add identifiers. So ignore this for now.

Second of all, when we got the first item, the identifier, of the field, we used
 
			ItemStack stack = queue.pollFirst(); // Get the head module of the field. PollFirst removes it from the list too.

This will get the first item from the field and then remove it from the list.
We then checked if it's an identifier. If not, skip the field entirely.

			if (!(identifiers.contains(stack.getItem())))
				continue; // If the field doesn't start with an identifier, skip.

Then we need to get the module which should (has) to be the item after the identifier.

			Module head = ModuleRegistry.INSTANCE.getModule(queue.pollFirst());
			if (head == null) continue;
			if (head instanceof IModifier) continue;

We used queue.pollFirst() again here because we removed the identifier from the top of the list, and now we removed the new top item which should be the module. If this module is null, skip the field entirely. If it's a modifier, skip the field entirely.

Everything else in the field must be a modifier after these 2 things.

			head.processModifiers(new ArrayList<>(queue)); // Everything else gets processed as a modifier.

			fields.put(stack.getItem(), head);

So since head is the module, process it's modifiers which is everything left in the queue.
Then add the module to the fields map which saves the identifier and it's module.

***

We've now saved all the fields by getting the identifier, then getting the module, then processing it's modifiers.

Now comes the spell processing.

		List<List<ItemStack>> lines = brancher(branches.get(1), ModItems.DEVIL_DUST); // Get all the code lines of the second half of the spell.

		// PROCESS CHILDREN OF LINE HEADS
		for (List<ItemStack> line : lines) {
			Deque<ItemStack> queue = new ArrayDeque<>(line);

			for (ItemStack ignored : line) {
				if (queue.size() <= 1) break;
				if (fields.containsKey(queue.peekLast().getItem())) {
					Module lastField = fields.get(queue.pollLast().getItem());
					if (fields.containsKey(queue.peekLast().getItem())) {
						Module beforeLastField = fields.get(queue.peekLast().getItem());
						beforeLastField.nextModule = lastField;
					}
				}
			}

			if (queue.peekFirst() != null && fields.containsKey(queue.peekFirst().getItem()))
				compiled.add(fields.get(queue.peekFirst().getItem()));
		}

At the time of this writing, we're splitting each (in pseudo code, lines of code) blocks/chains by devil dust.

		List<List<ItemStack>> lines = brancher(branches.get(1), ModItems.DEVIL_DUST); // Get all the code lines of the second half of the spell.

Notice: We got the second half of the spell from branches.get(1).

Then we loop through the list made of up lines ending with devil dust (excluding the devil dust itself).

We then converted the line of code/chain into an arrayDeque and looped through the items of the chain or line.

				if (fields.containsKey(queue.peekLast().getItem())) {

Note: (we used queue.peekLast() to get the last item without removing it from the list)
If the fields list of identifiers & modules contains the last item of this line/chain/code block,

					Module lastField = fields.get(queue.pollLast().getItem());

Get the last field (with pollLast to remove it from the queue)

					if (fields.containsKey(queue.peekLast().getItem())) {
						Module beforeLastField = fields.get(queue.peekLast().getItem());
						beforeLastField.nextModule = lastField;
					}

Then get the field BEFORE the last one and set it's nextModule to the LAST field.
In other words:
beam -> collide block -> blink ;

get Blink, get collide block. Then set the nextModule of collide block to Blink
> collideBlock.nextModule = blink.

Then the loop continues until the list is done

				if (queue.size() <= 1) break;

And then we end up with 1 module with a next module which has a next module which has a next module, etc...

			if (queue.peekFirst() != null && fields.containsKey(queue.peekFirst().getItem()))
				compiled.add(fields.get(queue.peekFirst().getItem()));

We then finally add everything left to the list called "compiled".


***
All other methods left in SpellStack are helper methods for running the spell or getting it's modules.

	public static void runModules(@NotNull ItemStack spellHolder, @NotNull World world, @Nullable EntityLivingBase caster, Vec3d pos)

This method will run the spell from the itemstack which should hold the nbt of the spell (module.serialize), the world it's spawning in, the possible caster, and the position. If the position is not an ITargettable, it'll be wherever the spell originated from.

Each head module runs it's run methods which trigger the nextModule and the next and the next, etc..

You can get a list of the modules of the spell from SpellStack.getModules. There are multiple methods for it for convenience.
