# Example: How to add item with rarity level
##### BTA 7.2pre1
```java
public static final ItemBuilder GenericItemBuilder = new ItemBuilder(MOD_ID);
public static Item makeItem(int id, String name, RarityLevel rarity) {
		Item item = GenericItemBuilder
			.build(new Item(name, id));

		((IItemRarityMixin) item).rarityLib$setRarityLevel(rarity);
		return item;
	}
```

# Example: How to add item with rarity level
##### BTA 7.1_01
```java
public static final ItemBuilder GenericItemBuilder = new ItemBuilder(MOD_ID);
public static Item makeItem(int id, String name, RarityLevel rarity) {
		Item item = GenericItemBuilder
			.build(new Item(name, id));

		((IItemRarityMixin) item).rarityLib$setRarityLevel(rarity);
		return item;
	}
```