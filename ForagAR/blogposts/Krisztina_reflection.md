Krisztina Csilla Illés
# Main contributions:
-	Imports of mushroom models
-	Floating panels above mushrooms
-	Implementing Visual Snow as a condition ( including concluding a minor “interview”)
-	Adding interactable “pebbles” so that users may test out different conditions in a fun way

## Reflection
XR applications enable us to design simulations and environments that allow people to try things out, learn and experience that they would otherwise not be able to. There are many solutions out there already; for living in a fantasy world, simulating driving to practice without the dangers and even simulating environments to train people for certain types of work. Our applications were created to help educate users both about the natural environment through our augmented reality application and about the conditions that may afflict others through the virtual reality project.

For both of our projects a lot went into research on the topics to ensure we get a relatively clear an accurate result.

For ForagAR, our phone AR application, most of this was done on the mushrooms themselves; whether they are good to eat or not, where they grow, common lookalikes, etc.

As for DisabilitySim, the focus was on the kinds of visual impairments out there and ensuring an “as close to reality as possible” experience for users.


When it comes to technical considerations, there are quite a few things I would have implemented differently in light of the technical limitations of XR applications.

ForagAR is a markerless AR application. This means that the application relies on the camera to find groups of feature points that appear to be on the same plane. This, however has quite a few limitations; surfaces that seemingly blend together even when viewed as humans might not be detected accurately, furthermore light levels can influence how well the camera can detect the points too; a room too dark can cause issues that we have ran into too.

The mushroom models that were imported for the application had quite a few issues. Their rotation and size were off more often than not and they had to be adjusted to ensure a more-or-less accurate size for them.

As mentioned previously, plane finding was an issue we fought with a bit when it came to this application; when the user would bend down in a dark room, the models seemingly disappeared below the ground making viewing them a bit difficult.

There are a few ways this could have been solved. 
One such way would be to disable occlusion culling, making it so that the mushrooms would not disappear behind the floor as they would no longer be affected by objects in front of them. This however isn’t necessarily a good idea. The point of the application is that the user should be able to see the models almost as if they are in real life, disabling occlusion culling would quite potentially break this immersion.
Another way would be to only allow users to place the models under the right conditions; with enough light. Logically speaking, since it is possible to render the objects in an AR with respect to not only the light level, but also the direction, it should stand to reason that calculating the light level and disabling the ability to place mushrooms down is within the realm of possibilities. The issue with this and why it needs a great deal of consideration, is because a lot of  forests are relatively dark and most mushrooms in the wild can only be found in forests, thus disabling this feature based on light levels might prove to be an inconvenience to users.
On another note, one more feature in the AR application that I worked quite a bit on was enabling the floating panels to appear above the mushrooms to display quick identification facts about the model selected. They follow the user around ensuring that the information is always in view while they are enabled.

The way this was implemented is simplistic and meant only as a preview of what is to come. If the project were to continue, based on past design discussions, the group would have liked to have a panel for each bigger “body part” of the mushroom (gills, cap, stem, etc.) with arrows pointing to each location. This would be preferrable, as even newcomers who do not know the appropriate terminology yet would be able to understand what the information is about. In addition to this, making the panels potentially interactable by making them either into something the user can check off or by making it so that they can “bin” the features essentially making the application into a game would help with information retention and immersion. 

The groups’s VR project was based on some visual conditions that affect the population and it was meant as a potential way of teaching others what they look like and spreading awareness. This one is especially true to the condition I worked on the most; visual snow, which is akin to TV static overlaid one’s vision. By itself it is not a dangerous condition, however it can be indicative of underlying issues and most individuals do not realise they have it as in less severe cases, it is not troublesome. To be as close to accuracy as could be, I have conducted an informal interview with someone suffering from a mildly more severe version of this condition than I.

As for technical implementations and considerations, when it comes to VR headsets, as a lot of individuals, even ones normally not affected by it, can suffer from motion sickness, it is important to ensure the application has as little lag as possible as that can disorient the user. In light of this, there is one thing, that while thankfully did not affect the application, should be done better; the way the condition was implemented was by putting a transparent panel covering the visual field of the user and overlaying a shader graph containing the animated texture. This is a good temporary solution, however rendering an unnecessary game object takes up computing power and instead, post processing should be used to lessen the load.

Furthermore, one interesting technical possibility for the future that I have gathered from the informal interview was that during migraines, the “static” is more visible on the periphery of vision. In the current implementation, the opacity gets stronger with the setting of the “migraine slider”, but it gets less transparent as a whole, not necessarily giving an authentic experience. The way this could be solved is through eye tracking. Given the right equipment, foveated rendering based on eye movement is a possibility. Thus it might also be possible to make the area rendered “less” have a stronger presence.


All in all, I would say I learnt a lot. There have been many uncertainties along the way and in retrospect I wish we had more time and guidance, however thanks to the resilience and knowledge of everyone combined, we managed to create two applications I am very proud of. Our technical knowledge grew and we have grown more aware of the possibilities that XR technologies can bring.
