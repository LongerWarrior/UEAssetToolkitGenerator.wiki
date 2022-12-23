Once you have finished generating your full asset template, you may have a few small tasks before you are ready to distribute it to your community. 

# Getting the right configs
Before you distribute, you should populate your project will the game's configs if you haven't already. This involves going to the `unpacked/<GameName>/Configs` folder and copy & pasting the `.ini` files into your project's configs. 

The configs usually contains information such as any core redirects (when a C++ class or object is renamed and old references must stay in-tact, the engine needs to know how to redirect this reference), axis mappings, action inputs, achievements, collision profiles, etc. This is all information that you and your community should have in order to stay as true to the original game project as possible, but also provides further in-editor context for what someone might be working on.

Sometimes you may find API keys/tokens/encryption keys inside of these config files. Please do the responsible thing (if you can) and contact the developers to make sure they are aware - sometimes it is ok for them to be there (e.g. connecting to EOS or the API that crash reports are sent to), but sometimes it is not. If you can't contact the developers, just delete them from your project's configs and don't say anything.

Some configs may cause your project to not load up, or cause errors in the viewport. You may have to delete some bits and bobs here and there, but try to keep as much as possible.

# Distribution
If you have imported the code for any free/paid marketplace plugins instead of sticking with the generated headers, you must be *very* careful with what you do. It is against UE EULA to distribute plugin code (especially paid ones!) outside of the marketplace/game release/other official means, so it is possible for plugin developers to ask you to take down your distribution. Most won't know/won't care, but it is a very serious consideration. 

The simplest way to distribute the assets is to zip up your content/configs folders, distribute via some cloud service, and explain to people that they need to unzip onto the template project. They should then be able to take any existing mods and drop them into the new project... BUT, it is almost certain that they will need references fixed/refreshing! It is not a trivial task to move assets from one project to another. Modders MUST know this!

# Known Problems
## Animation Sequence Crashes
When you generate your assets in-editor, you will be compiling all of the shaders as you go along. So, when someone takes your distributed assets and opens their project, they will have to wait for all of those shaders to compile when they first open. Depending on the size of the project, it could be 5k, 20k, 50k etc. shaders to compile.

On its own, this is not much of a problem, just a long initial wait. But, for whatever reason, animation sequences (yes, those fucking assets I hate so much) will always cause the editor to crash when someone tries to open an asset that references it, or throw errors when trying to cook. This problem does not occur on the machine of the person who generated them, but does occur for anyone else, which makes it highly frustrating to debug.

To fix this, there are 2 ways, only doing the second if the first on its own does not work:
1. Filter all of content by AnimationSequence. Use Ctrl + A to select all of them. You can do that by holding Ctrl and clicking each one, then right click and hit Save. The editor should go through and save every selected animation. Then your mods should package in the build without crashing the editor or throwing loads of errors.
2. Write a simple Python script [like this one](https://cdn.discordapp.com/attachments/1000156128061173830/1051637558586646618/image.png) that copies out all of the `ANIMSEQ_` cache files from your version of the `\AppData\Local\UnrealEngine\Common\DerivedDataCache` folder, making sure to also preserve the directory structure. Then, distribute this zip of this to your community, and tell them to copy it into their `DerivedDataCache` folder, making sure NOT to delete anything already there. If you have to use this method, make your users aware that the project's `Saved/Crashes` folder size will grow VERY fast as it logs all massive handled stack traces.

## Other Asset Crashes
If your users report other assets crashing from errors such as `Assertion failed: 15 >= 10` when opening them, it is almost certain that the issue stems from your animation sequences, so read back to the previous section.

Other editor crashes include:
- Crashes when trying to do networking in-editor - networking configs not being valid in the config files your copied in from the game. Just delete them.