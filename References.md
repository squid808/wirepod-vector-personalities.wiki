# Current References
I had a really hard time piecing all of the vector information together, and rather thank keeping a ton of tabs open, I've decided to aggregate the context here in case someone else is in the same spot as me.

## [wire-pod (Github project)](https://github.com/kercre123/wire-pod)
- **What is it?** In short, wire-pod is the software that can drive a Vector unit without needing to connect to DDL. 
- **Why is it helpful?** If you're running wire-pod at home, being able to reference the source code can be helpful in troubleshooting. For me, I was able to see that they were making direct API calls for things like setting volume to a bot, and not using a Python SDK.
- **Notable links**
  - [Issue 265 - [HELP] custom intent - custom python script](https://github.com/kercre123/wire-pod/issues/265) - Info on setting up custom python scripts
  - [Issue 318 - custom intent with python SDK not working [BUG]](https://github.com/kercre123/wire-pod/issues/318) - Examples from other folks of getting custom intents working
  - code for the Web UI
    - [settings.html](https://github.com/kercre123/wire-pod/blob/main/chipper/webroot/sdkapp/settings.html) - shows the way volume is enumerated in the UI, for example
    - [shipped intents](https://github.com/kercre123/wire-pod/blob/main/chipper/intent-data/en-US.json) - the list of existing intents that comes with wire-pod, a good reference
    - [httprequest.js](https://github.com/kercre123/wire-pod/blob/main/chipper/webroot/sdkapp/js/httprequest.js) - the code for how the web requests are made from the wire-pod UI
  - [wire-prod-pod](https://github.com/kercre123/wire-prod-pod) - a separate and deprecated repo. Helpful to show how custom intents can use program aruments for python.
  - [reddit thread on custom intents](https://www.reddit.com/r/AnkiVector/comments/13ph2fs/custom_intents_voice_command_running_custom_py/) - another place where folks talk about the proper way to use custom intents
  - [Mirrored content](https://github-wiki-see.page/m/kercre123/wire-pod/wiki/Custom-Intents) - just in case the original goes down

## [Wirepod Vector Python SDK (Github project)](https://github.com/kercre123/wirepod-vector-python-sdk)
- **What is it?** This is the most up to date fork of the Python SDK that I can find, and is related to Wirepod.
- **Why is it helpful?** This is what you should use, as of the last update, to work with Wirepod and Python.

## [Vector SDK Alpha (website)](https://keriganc.com/sdkdocs/index.html)
- **What is it?** The primary reference guide for the Wirepod Vector Python SDK. Linked from the Github repo.
- **Why is it helpful?** Has some good [troubleshooting information](https://keriganc.com/sdkdocs/troubleshooting.html)
- **Notable links**
  - [API Reference](https://keriganc.com/sdkdocs/api.html) - an easy to read list of most API components
  - [Examples & Tutorials](https://github.com/kercre123/wirepod-vector-python-sdk/tree/master/examples/tutorials) - working examples for the python SDK. A great place to start. 

## [TechShop 82](https://techshop82.com/)
- **What is it?** A website of a dedicated Vector developer and fan, home of the T95 home wirepod pre-built. 
- **Why is it helpful?** Includes lots of information about running and maintaining a T95 wirepod server. Including youtube videos.

# Indirectly Helpful (But Still Useful!)
## [randym32's Vector info](https://randym32.github.io/Anki.Vector.Documentation/index.html)
- **What is it?** A lot of really interesting information about the Vector and how it works.
- **Why is it helpful?** It's a neat reference to learn more about the way that the Vector was made, to help inspire future work efforts.
- **Notable links**
  - [randym32's robot.py (Github gist)](https://gist.github.com/randym32/16bde0ce2dda841336e3f9a250cca009) - An older python script that helps show an example of connecting to the python SDK

## [Vector Python SDK](https://github.com/cyb3rdog/vector-python-sdk/)
- **What is it?** 
- **Why is it helpful?** Contains specifically the setup info, with examples.
- **Notable links**
  - [Anki's Vector Python SDK](https://github.com/anki/vector-python-sdk/tree/master?tab=readme-ov-file) - the original Anki SDK. To be considered defunct, I think.

## [Project Victor (website)](https://www.project-victor.org/)
- **What is it?** A project with high dreams of completely open-sourcing the Vector. 
- **Why is it helpful?** They have links to the Vector bible, as well as a wiki with a ton of information
- **Notable links**
  - [GooeyPancake (Github)](https://github.com/GooeyPancake/victor) - Various information on work they did for working on Vectors
  - [Vector Bible](https://github.com/GooeyPancake/victor/blob/master/documentation/Vector-TRM.pdf) - A mirror of the Vector Bible
  - [Wiki](https://github.com/GooeyPancake/victor/wiki) - more information about the work to open source Vector

## [Digital Dream Labs Sucks (Facebook group)](https://www.facebook.com/groups/464017201887991)
- **What is it?** A public Facebook group where folks vent and chat.
- **Why is it helpful?** They also share details and questions about custom development.

## [DDL Support - Clearing a Vector](https://support.digitaldreamlabs.com/article/384-performing-a-clear-user-data-reset)
- **What is it?** A link on how to reset a Vector
- **Why is it helpful?** This was necessary as a step in setting up the Vector with the SDK.