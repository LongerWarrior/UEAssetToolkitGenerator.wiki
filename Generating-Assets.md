There are quite a number of quirks with using the Asset Generator tool, and while there are too many to list, I'll try and explain the biggest ones here.

# Generator Paths
When you select the path to your JSON files, make sure that you select the directory above the `/Game/` one - it should be the same directory as the `Result Dir` in your CAS config. When you first open the Asset Generator widget, you should see only `Game` and you have to click the dropdown to see the rest of the assets. **In the context of the engine folder hierarchy, `Game == Content`.**

# Generation Order
It is tempting to just go in and try doing every asset type all at once. But since crashes are extremely common, doing this is less efficient and harder to debug exact assets that may be causing a problem. 

The way that the generator works, is that when it parses through an asset and finds a reference to another asset, in order to populate that reference, it must generate that asset too. If that second asset has its own references, it needs to generate those, etc, down the tree. For example, a blueprint may reference a material, which references 3 textures. So for that one blueprint, the generator needs to generate 3 more assets first. If the referenced asset already exists, it can immediately assign the reference and move on. This means that if you are generating blueprints first and it crashes, it is much harder to find out the exact asset that caused the crash, as it may very well be an asset it is referencing.

Therefore, you can see that there is an ideal "order" in which you should generate assets in (this list is not absolute and it is very likely that it will be different for every game):
1. Cooked assets (all the types you don't intend on generating, but need to be referenced in other assets e.g. sound wave and particle)
2. Texture (of any type)
3. Material
4. Material function/instance/parameter collection
5. Fonts
6. CurveBase
7. UserDefinedStruct/Enum
8. Data Table/String Table
9. Static mesh
10. Skeleton
11. Skeletal mesh
12. Animation sequence
13. Animation montage
14. Blendspace Base
15. Animation Blueprint
16. Sound cues (must be in-editor)
17. WidgetBlueprint
18. Blueprint
19. Simple Asset

The reason I (personally) put simple asset last, is that data assets (that are simple assets) are very common in projects and their whole purpose is to provide references to hundreds or thousands of other assets, which makes tracing a crash hard. And the rest of simple asset types don't tend to ever cause any crashes since they are in their own "areas" e.g. sound mix/sound class that don't reference more complex asset types. So by the time you generate simple assets most of these will have been generated from being referenced from something else anyway.

# Using the "Refresh Assets" checkbox
Generally, you want to run with this OFF most of the time. This is because (especially for large projects) you don't want to have to regenerate every sub-asset even if you are only generating, say, blueprints. It wastes a lot of time. So I only have it on when I am trying to fix a bug in CAS or Asset Generator and need to properly regenerate a specific asset.

# Generating using editor or CLI
Since there is a commandlet you can generate some asset types much faster than in the editor, and also tends to avoid having to compile many shaders for certain types. However, I tend to avoid using the commandlet most of the time because it's near impossible to debug/find the cause of crashes/unhandled exceptions. So, I only tend to actually generate the following types using CLI (sometimes) - of course feel free to try more, but this is what I've found from the number of projects I've generated:
1. Texture (any type)
2. Material (NOT material instance/function/parameter collection)
3. Simple Asset (ONLY if it is when everything else has been generated and I'm running through anything else that might have been missed)

# Generating Animation Sequences
Currently, there is no fully automated way of generating animation sequences, since there is still a constistant crashing bug with the asset generator for these. So if you have like, over 1k animation sequences, you can't really import all of them properly without dying inside (as much). So there are 3 options you can do to "skirt" around it, each with their own issues:
- Copy them in all as cooked assets, do generations and hope to dear god that they dont crash your editor (but they probably will when you try to generate/open something that references them)
- Make dummy without properties and generate them, then everything should generate but when you generate/open something that references them, your entire screen will be flooded with a bunch of warnings/errors saying no animation data and will only close themselves after about a minute
- Make dummy without properties and generate everything, then at the end replace the empty ones with the cooked ones and hope that things referencing them don't crash the editor
So good luck with them if your project has a lot!

# Things to do Last
Once you have finished generating everything, there are 2 asset types that will still technically be "wrong":
- Sound class
- Submix
This is because, if you open one up, the graph will not show the full hierarchy, but instead only each node on its own. For this to be a full reconstruction, we need these graphs to be correct.

So, simply regenerate those two asset types in-editor (refresh must be on) and, without closing UE, select them all -> right click -> Save. Then when you close and reopen UE their hierarchies should be retained.