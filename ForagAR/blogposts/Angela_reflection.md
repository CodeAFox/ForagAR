Angela Rodriguez

# Main contributions

**ForagAR (mobile AR)**
- Found the mushroom model collection and grouped the models by visual similarity
- Tabbed information section (Description, Habitat, Uses, Look-Alikes) and the button that minimizes the library panel
- Information text for the puffball
- Blog posts 1 and 5, and edits to the other posts

**DisabilitySim (VR)**
- Furnished the room
- Colour blindness condition (condition data, effect script and shader)
- Tutorial board with the welcome text and controls
- Meta Quest build profile

I also reviewed and merged pull requests in both projects.

# Reflection

Our two projects sit at different points on the reality-virtuality spectrum and that changed what the interface had to do. AR supplements the real world, so in ForagAR the camera view is the content and we only add to it. VR replaces what you see, so in DisabilitySim everything the user sees is our responsibility.

## ForagAR: UI vs real-world ratio

We learned that every part of the screen the UI covers is a part of the real world the user cannot see. Our library panel took up a lot of that space, so I made it slide down until only a handle is left. I moved the panel instead of deactivating it, so the user comes back to the same mushroom and tab. For the same reason I split the information into tabs: one long text would have needed either a bigger panel or a lot of scrolling while holding up the phone.

The Look-Alikes tab matters most to me, because confusing two mushrooms can be dangerous. It is also where I see the biggest weakness. When a text is missing, my code shows "No look-alikes added for (name) yet", and two of our seven mushrooms still show this. A beginner could read that as "nothing looks like this one". In a real product I would show a clear warning instead, and link to the 3D models of the look-alikes so they could be placed side by side. That comparison is what AR can offer over a book.

Testing on a real phone showed us that the app needs more mushrooms and data before it is ready for production. That made sense, since our goal was to illustrate the concept, not our foraging knowledge.

## DisabilitySim: changing how the user sees

Colour blindness is different from our other conditions. Visual snow and central vision loss add something on top of the view, so a transparent object in front of the camera can work. Colour blindness changes the colours that are already there: the new red value depends on the old red, green and blue together. A transparent overlay cannot do that, so I used a full-screen pass in URP, where a shader reads each rendered pixel and multiplies it by a 3x3 matrix. The matrices come from a published model (Machado et al., 2009), because if we claim to show how someone sees, it should not be based on my guess.

VR added its own requirements. With single-pass (multi-view) rendering both eyes are drawn in one pass. Unity's built-in shaders support this, but a custom shader like mine has to handle it itself and sample the correct eye's image. Performance is the other issue. The lessons told us to aim for at least 72 FPS, which leaves about 14 ms per frame, and to be careful with post-processing, which is what my effect is. Looking back at my settings, I also request an extra colour texture that my shader never uses, which can cost performance for nothing. I would remove it and measure the difference with a profiler.

Project size also needed attention. The furniture came from an asset pack with over 300 items, and we already had problems with large files in ForagAR. I used Claude to go through the pack and delete what we did not use, because checking every item by hand would have taken a lot of time without teaching me anything about XR.

There are other things I would improve. The code supports four types of colour blindness and a severity value, but the menu only offers full deuteranopia.

I also learned how risky merge conflicts in Unity scene files are. My colour blindness component disappeared when a conflict with another branch was resolved, because both had used the same internal ID in the scene file. I merged that pull request myself without noticing. I would now test the scene after each merge, and use prefabs so that we do not all edit one scene.

## What a simulation can and cannot show

The course defined VR by the feeling of being present in the virtual environment. This is why the room has furniture, a book and objects to sort: a filter on an empty room only shows an effect, while failing at a normal task shows a consequence. But our user can switch the condition off after a minute. People who live with it have adapted to it and cannot turn it off. I therefore see our app as a way to start a conversation, not as proof of what a disability feels like.

At the expo, the simulator worked as a conversation starter, and many people told me it was interesting. Sorting the pebbles is what really got them invested. When Kriszti first suggested it, I was like "sure", but I ended up playing with them myself. It showed me that people understand a condition better by doing a task with it than by only looking around.
