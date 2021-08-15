Easily create entities and modify their data!

Select an entity you'd like to spawn and give it a location:
```JAVA
Bee bee = Entities.BEE.spawn(Location);
```

Interally used is ```Entities.Spawner```, you can make your own "Spawner" like so:
```JAVA
public class TestSpawner extends Entities.Spawner<PolarBear> {
	public TestSpawner() {
		super(EntityType.POLAR_BEAR);
	}

	@Override
	public PolarBear spawn(@NotNull Location location) {
		return super.spawn(location);
	}
}
```