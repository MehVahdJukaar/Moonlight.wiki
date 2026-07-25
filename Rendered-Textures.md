# Rendered Textures

Render an item, a block or anything else into a texture you can then draw as a flat image.

The game can only draw a block model in 3D. If you want a flat picture of one, on a label, a map, a
sign, a GUI, there's no vanilla way to get it. This renders into an offscreen framebuffer once and
hands you back a texture you use like any other.

<!-- IMAGE: something using a rendered texture, e.g. an item drawn flat on a label or a sign -->

## Getting Started

```java
FrameBufferBackedDynamicTexture texture =
        RenderedTexturesManager.requestFlatItemTexture(Items.DIAMOND_BLOCK, 32, t -> {});

if (texture.isInitialized()) {
    VertexConsumer vc = buffer.getBuffer(RenderType.entityCutout(texture.getTextureLocation()));
    // draw it like any other texture
}
```

The request is asynchronous, the texture fills in when it's rendered, so check `isInitialized()`
before using it. Textures are cached by id, so requesting the same one every frame is fine.

For anything more complex, request by your own id and draw into it yourself:

```java
var texture = RenderedTexturesManager.requestTexture(MyMod.res("my_texture"), 64, t -> {
    // draw into the texture here, see RenderedTexturesManager.drawTexture
}, true);
```

Use `TickableFrameBufferBackedDynamicTexture` if the content has to update over time.

Example: [RenderedTextureExample](https://github.com/MehVahdJukaar/Moonlight/blob/1.21/common/src/example/java/RenderedTextureExample.java)
