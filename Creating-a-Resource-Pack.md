# Creating an RPHud-Compatible Pack #
To make your pack RPHud-compatible, you must have a file called `main.rphud` in the folder `assets/rphud/main.rphud`. When you reload the resource pack, RPHud will search for the `main.rphud` file and run the code contained therein.

# Testing Your Pack #
After you've created a pack, you can test it easily by just equipping it in-game with RPHud installed. However, for the purpose of debugging your pack more effectively, I suggest the following:

* In your launcher, modify your profile so the launcher is kept visible while the game runs. If your pack fails to load, it does so silently in-game; you need to check the launcher log for more meaningful information.
* Once you've equipped your pack, you can press `F3`+`T` while in-game to reload your resources.

It's important to note that RPHud runs your code every game tick while the pack is equipped. If your pack crashes during a game tick, RPHud flags it as a crash and stops trying to run your code until the next resource reload.