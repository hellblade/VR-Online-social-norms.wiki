
**NOTE:**  this way of modification is more advanced and error prone. The Excel spreadsheet is the easiest way. This can also be imported.

# Importing from a spreadsheet

You can import a spreadsheet into the Unity project format by going from the top menu: `Import > Online Scenario`

![Import menu](images/modify-unity/import.png)

This gets imported into `Assets/Data/SocialMediaFeed/_Imported` in a sub-folder with the same name as the spreadsheet. This will take a while to import.

The benefits of having it in the Unity format are:

- Faster load compared reading in the Excel format
- Gets included in the build so cannot be removed
- Can track changes easier with source control and easier for multiple people to edit at once

# Creating the objects manually

The current scenario is located in `Assets/Data/SocialMediaFeed`. It is called MainScenario.
You can inspect it to see how it hangs together.

**Note that at the moment there is no Undo support**

## Profiles

### Creating

Profiles can be created by Right Clicking in the project window (or using the `Assets` menu item) and going `Create > Online Profile`.

![Create Profile](images/modify-unity/create_online_profile.png)

### Editing

When you select a profile item in the Projects window, it can be edited in the Inspector.

![Edit profile](images/modify-unity/edit_online_profile.png)

The username and tag are just text fields.
The picture is a 2D image - this is done by including an image file in the project (recommended size is 64x64, or a multiple of it) and it needs the import settings to have the Texture Type set to be Sprite.
E.g.

![Texture settings](images/modify-unity/online_profile_picture.png)

## Message Feed

### Creating

Message Feeds can be created by Right Clicking in the project window (or using the `Assets` menu item) and going `Create > Message Feed`.

![](images/modify-unity/create_message_feed.png)

### Editing

When you select a message feed item in the Projects window, it can be edited in the Inspector.

![Edit message feed](images/modify-unity/edit_message_feed.png)

A message feed is just an ordered list of messages. You can collapse/expand the messages to make it easier to edit.

Each message needs the text of the message (first item) and a profile. You can select a profile either with the dropdown list.

There are helper buttons for inserting messages and deleting messages.

All fields and their purpose:

|Field Name| Use|
|----------|----------|
|Message|The actual message text. This does not process the text like with the Excel loading. So rich text tags are needed to colour the text or add in emoji sprites|
| Retweeted by| Used in the sender room to define who retweeted it on Twitter.|
| Image| The image to be displayed as part of message. Cannot be set if there is an Animated Image|
|Animated image| The animated image to be displayed as part of the message. Cannot be set if there is an Image|
| Send Profile| The profile that sent the message|
| Highlight| Highlights the message when shown|
| Flash| Flashes the message when shown|
| Pause Here | Pauses the message feed once this message is shown. The remaining messages will not show until the ScreenMessageFeedView is continued |
| Sender submessage| Incorrectly named at the moment. Means to show the message the receiver sent as a sub-message|
| Hate speech submessage | Shows the first hate speech message as a submessage (for the friend linking it to the receiver)|
| Skip | Skips the message being shown on the main feed. Used in the sender room to only have some messages show on Twitter but all on 4chan (so `skip` skips it from showing on Twitter)|
| Start of submessages | Used for the sender scene. If set, this means that the messages after this one are meant to be submessages on 4chan. (i.e. this message and the ones above are not shown on 4chan)|

## Animated Images

You can import animated GIFs by going: `Assets > Created > Animated Image`.

![Assets > Created > Animated Image](images/modify-unity/animated-image-create.png)

You can then click the Load Gif button which will import all the frames out of the image.
![Load Gif button](images/modify-unity/animated-image-load.png)

## Social Media Scenario

### Creating

Social Media Scenarios can be created by Right Clicking in the project window (or using the `Assets` menu item) and going `Create > Social Media Scenario`.

![](images/modify-unity/create_social_media_scenario.png)

### Editing

When you select a scenario item in the Projects window, it can be edited in the Inspector.

![Edit scenario](images/modify-unity/edit_social_media_scenario.png)

|Field|Use|
|---|---|
|Hatespeech Message Feed| The message feed used for the hatespeech showing on the receiver's phone. The friend links to this message.|
|Sender twitter feed| The message feed used for the sender's Twitter. Includes messages that 4chan has written and the message getting the sender to join in. |
| Pile On Message Feed| The message feed of all the pile on messages. These get shown in random order |
|Twitter With Friends | The message feed that the phone in the receivers room shows initially. |
| First Scene SMS Feed | The notification messages that show up in the first receiver scene (scene 1)|
| Third Scene SMS Feed | The notification messages that show up in the second receiver scene (scene 3)|
| Four Chan | The messages that show up on the sender's 4chan window |
| Receiver Profile | The profile of the receiver |
| Sender Profile | The profile of the sender |
| Sender Message | The message that the sender types out and sends|
| Receiver message| The message the receiver writes back to the hate speech |
| Recommend Videos | The recommended videos that show on the sender's YouTube window |
| Sender Streaming URL | The link to the YouTube video to display on the sender's right side monitor in the background. |
|Sender Streaming Skip Time| The number of seconds in for where to start playing the video |
|Sender YouTube URL | The link to the YouTube video to display on the sender's right side monitor in the YouTube window. |
| Sender YouTube Video Title | The text to be used as the title of the YouTube video |

## Setting the scenario

Each scene has a `ScenarioPicker` object at the top, which contains a `Social Media Scenario Picker` script.

![](images/modify-unity/scenario_picker.png)
![](images/modify-unity/scenario_picker_inspector.png)

`Scenarios In Project`: The list of project scenes to include. Does not update automatically anymore as it stopped working...

`Can Change Scenario`: If true, at runtime the UI that lets you choose which scenario to be used will be shown.

`Fallback Scenario`: The default scenario to use.

This script will be set to not be destroyed on load, with any subsequent ones being deleted - so in a build only the one in the nature scene will be used.
When running from the editor it needs it there to use the fallback scenario.

## Building the changes

You can build the project once you have made changes in Unity by going to `File > Build Settings` and clicking build
