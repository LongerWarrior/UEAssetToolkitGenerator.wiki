There are quite a number of quirks with using the Asset Generator tool, and while there are too many to list, I'll try and explain the biggest ones here.

# Generator Paths
When you select the path to your JSON files, make sure that you select the directory above the `/Game/` one - it should be the same directory as the `Result Dir` in your CAS config. When you first open the Asset Generator widget, you should see only `Game` and you have to click the dropdown to see the rest of the assets. **In the context of the engine folder hierarchy, `Game == Content`.**

# Generation Order
It is tempting to just go in and try doing every asset type all at once. But since crashes are extremely common, doing this is less efficient and harder to debug exact assets that may be causing a problem. 

The way that the generator works, is that when it parses through an asset and finds a reference to another asset, in order to populate that reference, it must generate that asset too. If that second asset has its own references, it needs to generate those, etc, down the tree. For example, a blueprint may reference a material, which references 3 textures. So for that one blueprint, the generator needs to generate 3 more assets first. If the referenced asset already exists, it can immediately assign the reference and move on. This means that if you are generating blueprints first and it crashes, it is much harder to find out the exact asset that caused the crash, as it may very well be an asset it is referencing.


Therefore, you can see that there is an ideal "order" in which you should generate assets in:
1. Cooked assets (all the types you don't intend on generating, but need to be referenced in other assets e.g. sound wave and particle)
2. Texture (of any type)
3. Material
4. Material function/instance/parameter collection
5. Fonts
6. UserDefinedStruct/Enum
7. Data Table/String Table
8. Static mesh
9. Skeleton
10. Skeletal mesh
11. Animation sequence
12. Animation montage
13. Animation Blueprint
14. Sound cues (must be in-editor)
15. WidgetBlueprint
16. Blueprint
17. Simple Asset

The reason I (personally) put simple asset last, is that data assets (that are simple assets) are very common in projects and their whole purpose is to provide references to hundreds or thousands of other assets, which makes tracing a crash hard. And the rest of simple asset types don't tend to ever cause any crashes since they are in their own "areas" e.g. sound mix/sound class that don't reference more complex asset types. So by the time you generate simple assets most of these will have been generated from being referenced from something else anyway.