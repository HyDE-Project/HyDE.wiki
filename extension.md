---
title: Extended
description: Extending HyDE capa
---

HyDE is a lightweight, modular dotfiles repository. This guide explains how to extend HyDE to support additional tools.

> [!NOTE]
> For theming and styling, HyDE uses wallbash scripts. Navigate to [wallbash](wallbash.md) for more information.

## SwayOSD

SwayOSD is already supported by HyDE. You just need to manually add the daemon for it to work.

<details>
    <summary>Configuration for SwayOSD</summary>

    ```sh
    exec-once = swayosd-server # enable swayosd service
    exec-once = $(pkexec swayosd-libinput-backend) # swayosd service for keyboard input (requires to be run in a subshell)
    ```

</details>
