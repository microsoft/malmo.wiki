*Page to capture various aspects of Malmo that we discover/encounter during exploration!*

# Running "headless"
Problem: To be able to run Malmo on a server without X window.

Method 1: (On Linux machines)
> - Install `xinit` (a tool for manually running an X display server)
- Start `xinit` (e.g., in a separate shell, or detach the process: `nohup xinit & disown`)
- Export the display variable and start the Minecraft client: `DISPLAY=:0.0 launchClient.sh`
- You may have to install `gdm`

Method 2: (On Linux - separate screen window) 
> - make sure `/etc/X11/Xwrapper.config` is set to `allowed_users=anybody`
- `nohup xinit -- :<FREE_DISPLAY_NUMBER> &`
- `DISPLAY=:<FREE_DISPLAY_NUMBER>.0 ./launchClient.sh`

Source: [Issue 291](https://github.com/Microsoft/malmo/issues/291)

# Tuning the training speed
Problem: To be able to train faster

Solution: Please follow [this link](https://github.com/tambetm/gym-minecraft/wiki/Tuning)
(ps: I will add more details, if any)


# Building for Windows 32-Bit
Problem: To be able to build Malmo for a 32-Bit Windows machine.

Solution: Please follow the instructions [here](https://github.com/okkhoy/malmo/wiki/Building-for-Windows-32-bit)
