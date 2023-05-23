## Links

- [Tutorial Video](https://youtu.be/8qciEnDt-n8)
- [Source Code](https://github.com/zigurous/unity-donkey-kong-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [Is the source project free to use anywhere?](#is-the-source-project-free-to-use-anywhere)
- [The "grounded" boolean is not getting set to true](#the-grounded-boolean-is-not-getting-set-to-true)
- [The rotation arrow is not changing direction](#the-rotation-arrow-is-not-changing-direction)

---

### Is the source project free to use anywhere?

Yes, you are free to use the source project of any of my tutorials for any purpose. However, keep in mind there still may be copyright and/or trademark laws that apply to the original material since most of the games I create for my tutorials are not original works by me. I make my tutorials for educational purposes only, so I cannot be responsible for how you decide to use the materials.

---

### The "grounded" boolean is not getting set to true

There could be a couple causes to this problem because it is the most complex piece of code in the game. Double check your logic matches this: https://github.com/zigurous/unity-donkey-kong-tutorial/blob/main/Assets/Scripts/Player.cs#L45-L73.

In most cases, the problem is caused by a mismatch in the layer names on the game objects. The code is specifically checking for objects whose layer is set to "Ground" and "Ladder". Verify your platform and ladder prefabs have their layers set to match the respective name in the code.

If you are still having problems, make sure your objects (Mario, platforms, ladders, etc) have a collider component and the size of the collider roughly matches the object's size. Additionally, Mario should have a `Rigidbody2D` component otherwise collisions won't occur between him and the other objects.

---

### The rotation arrow is not changing direction

There is one detail that I forgot to mention in the tutorial video regarding the rotation tool in Unity. There is a button toggle that can be switched between "Local" and "Global", located towards the top-left of the Unity editor. This is a way to visualize the rotation of an object in local coordinate space or in world coordinate space, respectively. We want the toggle to be set to "Local" to help us visualize the rotation of the platforms.