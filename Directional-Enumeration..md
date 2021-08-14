#### Cardinals
Labyrinth affords you the ability to obtain very precise directional information on players.
You can use this utility to get bi-directional locations relative to the parent location.

```JAVA
		// Get the exact cardinal direction the player is facing.
		DirectivePoint point = DirectivePoint.get(player);
		
		float pitch = point.getCenteredPitch();
		float yaw = point.getCenteredYaw();

		// Get the chunk thats positioned exactly one space in front of the players chunk.
		Chunk c = point.getChunk(player.getLocation(), 1);
		
		// Shift our direction to the left 90 degrees
		DirectivePoint left = DirectivePoint.getLeft(point);
		// Shift our direction to the right 90 degrees
		DirectivePoint right = DirectivePoint.getRight(point);
```