Angela Rodriguez

# Main contributions

**ForagAR (mobile AR)**
- Found the mushroom model collection and grouped the models by visual similarity
- Tabbed information section (Description, Habitat, Uses, Look-Alikes) and the button that minimizes the library panel
- Information text for the puffball
- Blog posts 1 and 5

**DisabilitySim (VR)**
- Furnished the room
- Colour blindness condition (condition data, effect script and shader)
- Tutorial board with the welcome text and controls
- Meta Quest build profile

I also reviewed and merged pull requests in both projects.

# Reflection

Our two projects sit at different points on the reality-virtuality spectrum, and that changed what the interface had to do. AR supplements the real world, so in ForagAR the camera view is the content and we only add to it. VR replaces what you see, so in DisabilitySim everything the user sees is our responsibility.

## ForagAR: UI vs real-world ratio

Every part of the screen the UI covers is a part of the real world the user cannot see. Our library panel took up a lot of that space, so I made it slide down until only a handle is left. I moved the panel instead of deactivating it, so the user comes back to the same mushroom and tab. I also split the information into tabs, because one long text would have needed a bigger panel or a lot of scrolling.

The Look-Alikes tab matters most to me, because confusing two mushrooms can be dangerous. It is also the biggest weakness: two of our seven mushrooms only show "No look-alikes added for (name) yet", which a beginner could read as "nothing looks like this one". In a real product I would show a clear warning, and let users place the look-alikes side by side in 3D. That comparison is what AR can offer over a book.

Testing on a real phone showed us that the app needs more mushrooms before it is ready for production. That made sense, since our goal was to illustrate the concept.

## DisabilitySim: changing how the user sees

Visual snow and central vision loss add something on top of the view, so a transparent object in front of the camera can work. Colour blindness changes the colours that are already there: the new red value depends on the old red, green and blue together. An overlay cannot do that, so I used a full-screen pass in URP, where a shader multiplies each rendered pixel by a 3x3 matrix from a published model. The alternative was to change the shader of every material in the room. With one pass, the effect also covers objects added later, like the pebbles.

The headset shows each eye a slightly different image, which creates the feeling of depth. With single-pass (multi-view) rendering, both images are drawn together and stored as two layers of one texture. A custom shader like mine has to read the layer of the eye it is drawing. Otherwise both eyes could get the same image and the depth would be lost.

Lag is also more than frustrating. In AR, it can make virtual objects seem to slide over the real surface. In VR, the view falls behind the user's head, which breaks presence and can cause simulator sickness. The lessons told us to aim for at least 72 FPS and to be careful with post-processing, which is what my effect is. I still think it was the right choice, because the effect needs the finished image. To lower the cost, I would remove an extra colour texture that my shader never uses and measure the difference with a profiler.

Project size needed attention too, since large files had already caused problems in ForagAR. The furniture pack had over 300 items, so I used Claude to delete what we did not use. Checking every item by hand would have taught me nothing about XR.

I also learned how risky merge conflicts in Unity scene files are. My colour blindness component disappeared when a conflict was resolved, because another branch had used the same internal ID. I merged that pull request myself without noticing, so I would now test the scene after each merge.

## What a simulation can and cannot show

The course defined VR by the feeling of being present in the virtual environment. This is why the room has furniture, a book and objects to sort: a filter on an empty room only shows an effect, while failing at a normal task shows a consequence. But our user can switch the condition off after a minute, and people who live with it cannot. I therefore see our app as a way to start a conversation, not as proof of what a disability feels like.

That is also what happened at the expo, and sorting the pebbles is what really got people invested. When Kriszti first suggested it, I was like "sure", but I ended up playing with them myself. It showed me that people understand a condition better by doing a task with it than by only looking around.