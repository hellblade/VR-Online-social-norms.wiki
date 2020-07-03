This guide is to help you if you are wanting to take a look at the project or make changes to it. There are prebuilt downloads available if you are just looking to run it, on the [Releases](https://github.com/ServiceInnovationLab/VR-Empathy/releases) page.

It has only been tested on Windows.

## Software required

- Unity editor (This project was made with Unity 2019.1.2)
- Steam and SteamVR  (if using the HTC Vive VR Headset)
- A Git client with Large File Storage (LFS) support.  For example, [Github Desktop](https://desktop.github.com/) (more user friendly) or [normal Git](https://git-scm.com/downloads)

## Cloning the repository

Due to Git, large files and Unity processing, the project can take up over 20 GB of space. Therefore it may be better to store on a hard drive if you have limited SSD space.

See [Cloning a Repository](https://help.github.com/en/articles/cloning-a-repository).
Note that due to our LFS files not being stored on Github, the Download as ZIP option will not download all the files.

If cloning via the command line, `git lfs clone https://github.com/ServiceInnovationLab/VR-Empathy.git` may also be faster than using `git clone`

If you are using this project as a base and storing it on Github, it could be better to [fork the repository](https://help.github.com/en/articles/fork-a-repo).

## Opening in Unity

Once the project has been cloned, you can open Unity Hub and `Add` the project folder in order to open it.
It may take a few minutes to open - and potentially a lot longer for the first time it is opened as it will need to process all the assets.

The scenes are located in `Assets/Scenes`, with the `VR Nature Scene` being the intended starting scene.

## Building

You can build the project once you have made changes in Unity by going to `File > Build Settings`, clicking build then choosing a folder.
