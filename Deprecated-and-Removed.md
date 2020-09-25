#### Contents
- [Deprecated in 0.1.x](#deprecated-in-01x)
- [Deprecated in 0.4.x](#deprecated-in-04x)
- [Deprecated in 0.5.x](#deprecated-in-05x)
- [Deprecated in 0.6.x](#deprecated-in-06x)
- [Deprecated in 0.7.x](#deprecated-in-07x)
- [Deprecated in 0.8.x](#deprecated-in-08x)

## Deprecated in 0.1.x
None of these have been removed yet.

Name & Link | Replacement
-|-
[FluidVolume.areFullyEqual()](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/fluid/volume/FluidVolume.java#L406-L410) | Replace with a normal "Objects.equals()" check.

## Deprecated in 0.4.x
None of these have been removed yet.

Name & Link | Replacement
-|-
[FixedItemInvView.offerSelfAsAttribute()](https://github.com/AlexIIL/LibBlockAttributes/blob/8f580c8edfd21b8c76807bdc86374784a450691d/src/main/java/alexiil/mc/lib/attributes/item/FixedItemInvView.java#L197-L208) | Offer the inventory to the AttributeList directly.
[SimpleFixedItemInvInsertable](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/item/impl/SimpleFixedItemInvInsertable.java) | Use [GroupedItemInvFixedWrapper](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/item/impl/GroupedItemInvFixedWrapper.java) instead.
[SimpleFixedItemInvExtractable](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/item/impl/SimpleFixedItemInvExtractable.java) | Use [GroupedItemInvFixedWrapper](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/item/impl/GroupedItemInvFixedWrapper.java) instead.
[FixedFluidInvView.offerSelfAsAttribute()](https://github.com/AlexIIL/LibBlockAttributes/blob/8f580c8edfd21b8c76807bdc86374784a450691d/src/main/java/alexiil/mc/lib/attributes/fluid/FixedFluidInvView.java#L213-L224) | Offer the inventory to the AttributeList directly.
[SimpleFixedFluidInvInsertable](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/fluid/impl/SimpleFixedItemInvInsertable.java) | Use [GroupedItemInvFixedWrapper](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/fluid/impl/GroupedFluidInvFixedWrapper.java) instead.
[SimpleFixedFluidInvExtractable](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/fluid/impl/SimpleFixedItemInvExtractable.java) | Use [GroupedItemInvFixedWrapper](https://github.com/AlexIIL/LibBlockAttributes/blob/0.8.x-1.16.x/src/main/java/alexiil/mc/lib/attributes/fluid/impl/GroupedFluidInvFixedWrapper.java) instead.

## Deprecated in 0.5.x
None of these have been removed yet.

Name & Link | Replacement
-|-
[Attribute.appendCustomAdder()](todo) | It's been renamed to appendBlockAdder
new [Attribute(Class, CustomAttributeAdder)](todo) | Call the constructor, then appendBlockAdder instead of a single constructor call.
new [DefaultedAttribute(Class, T, CustomAttributeAdder](todo) | Call the constructor, then appendBlockAdder instead of a single constructor call.
[LimitedFixedItemInv.ItemSlotLimitRule.noInsertionLimits]() | Use noInsertionFilter instead as it's less confusing.
[SimpleFixedItemInv]() | Use either FullFixedItemInv or DirectFixedItemInv. (Full reasoning below - copied from the class javadoc).
todo [todo](todo) |  todo

#### SimpleFixedItemInv
Full explanation: As of LBA 0.5.0 there's been a large change to how inventories work to be much closer to vanilla - inventories no longer return immutable stacks from {@link FixedItemInvView#getInvStack(int)}, and 2 new sub-interfaces have been created to handle the different ways of using this, either `ModifiableFixedItemInv` (which exposes a markDirty() method just like vanilla {@link Inventory} does), or `CopyingFixedItemInv` (which returns copies of the internal {@link ItemStack} and supports complete filtering and listener capabilities).<p> You should replace this class with either: <ul> <li>{@link FullFixedItemInv} if you either need exact per-slot listening or the full filtration capabilities</li> <li>{@link DirectFixedItemInv} if you'd rather use a more vanilla oriented approach of being able to directly modify items in an inventory.</li> </ul>


## Deprecated in 0.6.x
None of these have been removed yet.

Name & Link | Replacement
-|-
todo [todo](todo) |  todo

## Deprecated in 0.7.x
None of these have been removed yet.

Name & Link | Replacement
-|-
todo [todo](todo) |  todo

## Deprecated in 0.8.x
None of these have been removed yet.

Name & Link | Replacement
-|-
todo [todo](todo) |  todo
