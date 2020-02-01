# GDMod And Security

Obviously, using a mod loader like this has risks. If a mod contains code that can harm your computer, you won't suspect the trustworthy game from a trustworthy developer of being the source of the harm. That is why there will be some security included inside GDMod. As I, arthuro555, am the creator of this project, and you trusted me enough to install this software, then I am trusted. That is why I am the only one who has access to the source of trust. The source of trust is a private signature, and the public key paired with it will be hardcoded in the game. Of course anyone who forks this can replace the source of trust so only trust the original repository. Those will be the things it will be used for

1. Mod verification
If a mod is not verified, it will make a second prompt (after prompting to confirm the installation) in the loader asking if you are sure you want to install a non verified mod.
To let a mod be verified, it should be sent before each release to me so I can check the source and verify that it won't cause harm.
I may give a key permitting to sign his code without going through me for big projects, but it can always be revoked.

2. Modder Verification
The mod loader will display a little warbing if the mod comes from a non certified mod developer. Mods require and author file (json encoded data of the author in a .gdauthor file). Even if the mod isn't verified, the loader will only display a little warning but won't prompt the user to confirm the installation a second time.
To become a verified developer you need to meet following requirements:
- Having at least one verified serious mod
- Have a GitHub account
- Have a little chat with me so I can verify your gdauthor file :)

But either way, **never start a modded game as administrator**. Mods should never need administrator/root privileges.
