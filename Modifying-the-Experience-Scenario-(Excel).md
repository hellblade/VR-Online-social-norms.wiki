Scenarios can be defined with an Excel spreadsheet without having to do anything in Unity (or even have it installed!).

You can have multiple spreadsheets and when the tutorial scene is loaded you may select which scenario to use, in the bottom left corner:

![Scenario picker](images/modify/scenario-picker.png)

## File Location

The spreadsheets can be found:

In the Unity project at `Assets/StreamingAssets/Scenarios`. Any spreadsheets located here will be copied over when a build is done.

In a standalone build at `VR Digital Social Norms_Data/StreamingAssets/Scenarios`.

You can modify an existing file or create a copy - all xlsx files will be picked up from this location.

## General overview and tips

There are separate tabs for the various message feeds. The program picks these up by name - so changing the name will not load it correctly.

Each sheet has some instructions/tips at the start.  The program skips rows with a background colour when loading a spreadsheet.

Images can be placed in the spreadsheet and scaled down - Excel doesn't seem to behave nicely for scrolling when rows are very large.  Images should be sized to be entirely in one cell for best results for the program to pick it up.

**Note**: Make sure `File > Options > Advanced > Do not compress images in file` is set so that you do not lose image quality. (Should be set already if you copy an existing spreadsheet).

![DO not compress option](images/modify/do-not-compress.png)

Excel treats cells starting with an `@`  as a function, so it may complain when you use it. You can put an `'`  in front and it'll get past it. The program will also strip this out.

## Videos

The one playing on the receiver's TV can be changed in the `ReceiverVideo` tab.

The videos playing on the senders screen can be changed in the spreadsheet, under the tab `Sender Videos`. 

For the rapid prototyping, we have support for using YouTube videos so you can just update the URLs.
You can also use local files - place the video file into either the `StreamingAssets` or `StreamingAssets/Scenarios` folder. You can then just give the filename in the spreadsheet.
You can use folders too if wanted and you'd have to include the folder name in the spreadsheet. E.g. for a video located in `StreamingAssets/Videos/MyVideo.mp4`, in the spreedsheet use `Videos/MyVideo.mp4`.


### Sender Videos

The streamed video is the one in the background (default is a gaming video) and the YouTube video is the one that shows in the YouTube window.

The start time can be set to skip any intros on the videos for example.

You can enter in the recommended video details that are shown too.

## Remaining tabs

All the tabs other than `Sender Videos` are all directly used in the flow of the experience. The instructions in these tabs will cover what each tab is for and should hopefully be straight forward.

## Special processing

The application does format the message strings where supported:

- **Hash tags**: Words in the messages beginning with a `#` will be coloured blue
- **Mentions**: Words in the messages beginning with a `@` will be coloured in blue
- **Emoji**: Words beginning and ending with `:` will be treated as an emoji (see supported emoji below).
- **Rich text**: In most places, rich text (bold, italics, etc) is supported. See the [Unity Documentation on rich text tags](https://docs.unity3d.com/Manual/StyledText.html)

## Supported Emoji

The currently supported emoji are:

`:star:`
`:medal1:`
`:bolt:`
`:medalstar:`
`:party:`
`:raisehands:`
`:megaphone:`
`:joy:`
`:run:`
`:smile:`
`:grin:`
`:soccerball:`
`:thumbsup:`
`:cup:`
`:shoe:`
`:clap:`
`:glasses:`