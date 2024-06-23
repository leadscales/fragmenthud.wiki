# Favorite Servers
FRAGMENTHUD supports adding quick links to your favorite community servers.

## Adding Favorite Servers
1. Go to `<TF2 ROOT>/tf/custom/fragmenthud/user/`
2. Copy and paste the file `servers.res.example` in the same directory, and rename it to `servers.res`.
3. Adjust the "command" and "tooltip" values to your needs.
    - The `command` value needs to follow this format: `engine connect <IP>:<PORT>`
        - Example: `engine connect 74.91.114.138:27015`
        - The `engine` part is *REALLY* important! It will not work otherwise. Do not forget it!
    - The `tooltip` value can be whatever you want. I'd suggest setting it to the name of the server, such as `Uncletopia Dallas 1`.
4. Run `frag_as_am` in console. If that doesn't work, restart TF2. If that still does not work, you messed up somewhere. Follow the steps over again.