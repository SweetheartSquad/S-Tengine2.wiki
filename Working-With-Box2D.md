Let's go through a simple example on how to create and use a Box2D Sprite/MeshEntity.

### Creating the Box2D Sprite/MeshEntity
In order to create a Box2D Entity(`Box2DSprite`/`Box2DMeshEntity` - Both of which derive from `NodeBox2DBody`) a `Box2DWorld` is required. This class is a simple wrapper for `b2World`. When a `NodeBox2DBody` is created it takes a `Box2DWorld` instance. A b2Body is automatically created for the node using the `Box2DWorld` instance. When the body is created the `NodeBox2DBody` is now affected by the `b2World` of the `Box2DWorld` instance. This means that forces such as gravity will be applied to the `NodeBox2DBody`.  **The `Box2DWorld` instance must be updated each frame**

### Creating A Fixture for the Box2D Sprite/MeshEntity
In order for a Box2D body to collide in the world it must have a fixture. A fixture is essentially the body's collider. Fixtures are commonly rectangular or circular, however they can also be any non-concave polygon. These custom polygons are defined using a set of `b2Vec2` objects. Both Box2DSprite and Box2DMeshEntity have a create fixture function. This function creates a fixture for the body based on the vertices of the mesh. 


TODO:
Debug Drawer,
Different Collider Types,
Filters,
Contact Listeners,
Code Examples for Everything,