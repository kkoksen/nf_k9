# Installing nf_k9

> In development. Not on sale yet, and features may change before release.

## Before you start

- A FiveM server (FXServer) for GTA V
- [ox_lib](https://github.com/overextended/ox_lib)
- [ox_target](https://github.com/overextended/ox_target)
- [ox_inventory](https://github.com/overextended/ox_inventory)
- A dog ped model (the vanilla shepherd or rottweiler works)
- Optional: Qbox or ND Core for job permissions

Start every required resource **before** `nf_k9` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf_k9` folder into your server's `resources` folder. Do not rename it.
3. Add the items from `install/items.lua` and copy the images from `install/images/`.
4. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf_k9
   ```
5. Grant access: `add_ace group.police nf_k9.use allow`.
6. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf_k9` and the requirements are running.

[Back to the overview](../README.md)
