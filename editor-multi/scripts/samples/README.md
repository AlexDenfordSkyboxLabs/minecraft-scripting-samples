# Bedrock Editor Samples

This folder contains a set of sample Bedrock Editor extensions that you can use for reference or to get started with your own extensions.

We recommend that you familiarize yourself with the
- [Editor Extension Starter Kit](https://github.com/Mojang/minecraft-editor-extension-starter-kit#readme) and
- [Editor Extension Getting Started Guide](https://github.com/Mojang/minecraft-editor-extension-starter-kit/tree/main/gettingStarted#readme)

before you start working with these samples.
<br>
<br>
## Test them out

We've included an [Editor Sample Extension Package](./editor-samples.mceditoraddon) extension package with the sample files compiled and ready to go so you can test them out in the Editor right away.

Just download the [Editor Sample Extension Package](./editor-samples.mceditoraddon) file and double-click it to install it in the Editor.
When you create a new test world, just browse into the `Resource Packs` and `Behavior Packs` section of the world settings and add the sample packs to your world - you should see them appear in the tool rail when you start the edit session.

> Note: If you install the extension addons by double-clicking, make sure you select `Minecraft Bedrock Preview` as the default app to open the file with.
If you don't, then the samples won't be visible to the `Minecraft Bedrock Preview` version of the game and you won't be able to see them.

<br>
<br>

## Samples

<!-- SAMPLE_TABLE -->

## How to use these samples

Use the [Editor Extension Starter Kit](https://github.com/Mojang/minecraft-editor-extension-starter-kit) to create a new extension project.
- Copy the sample TypeScript file into the `<my new extension>/src` folder
- Update the `<my new extension>/src/index.ts` file to register the extension
- Copy any image files from the sample into the `<my new extension>/assets/resource/textures/` folder (create it if you have to)
- Copy any `en_US.lang` files into the `<my new extension>/assets/texts/` folder (create it if you have to)

### Building
- Follow the Extension Starter Kit instructions to deploy the assets (prepare the resource pack)
- Follow the Extension Starter Kit instructions to build and deploy the extension
- Start the Minecraft Bedrock Preview app, and add your new Behavior & Resource packs to your world
- Start the Editor - you should see the new extension in the tool rail (or check the Log Window for any debug/error messages)

> Alternatively - just use the [Editor Extension Starter Kit](https://github.com/Mojang/minecraft-editor-extension-starter-kit#readme) and choose which sample extension you want to deploy from the installer menu.
