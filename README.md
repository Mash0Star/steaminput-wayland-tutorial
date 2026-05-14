# steaminput-wayland-tutorial
A tutorial for Proton forks (example: PROTON-GE,PROTON-CachyOS) when using PROTON_ENABLE_WAYLAND=1.


# Step 0: Steam Preperations
Enable Steam Beta and enable Steam to run through Runtime 3, and make sure to add ``-steamos3`` at the end.
# Step 1A: Changing the ``proton`` file in PROTON-GE
Change ``self.env["PROTON_NO_STEAMINPUT"] = "1"`` to ``self.env["PROTON_NO_STEAMINPUT"] = "0"`` delete ``# make sure the non functional virtual pad is not picked up
            if "SDL_GAMECONTROLLER_ALLOW_STEAM_VIRTUAL_GAMEPAD" in self.env:
                del self.env["SDL_GAMECONTROLLER_ALLOW_STEAM_VIRTUAL_GAMEPAD"]
            # Make sure SDL will still work with the controllers, steam sets this for some dumb reason
            if "SDL_GAMECONTROLLER_IGNORE_DEVICES" in self.env:
                del self.env["SDL_GAMECONTROLLER_IGNORE_DEVICES"]``
# Step 1B: Changing the ``proton`` file in PROTON-CachyOS
Replace any mention of ``self.env["PROTON_NO_STEAMINPUT"] = "1"`` with ``self.env["PROTON_NO_STEAMINPUT"] = "0"`` and save.
# Step 2: Game Launch Options
Then finally, for the game set this as the launch options: ``PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1 %command%`` and change it to the version of PROTON you edited and have fun! ^w^
