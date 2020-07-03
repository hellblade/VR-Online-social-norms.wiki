The project contains textual items that are independent from the currently loaded scenario.
These include elements like buttons and the tutorial helpers.

These core elements can be localised.

## File Location

The localisation files can be found in:

In the Unity project at `Assets/StreamingAssets/Languages`. Any files located here will be copied over when a build is done.

In a build at `VR Digital Social Norms_Data/StreamingAssets/Languages`.
You can modify an existing one or create a copy.

**Important**: Make sure the files are saved with the UTF-8 encoding, otherwise some characters may not be loaded.

## File Structure

The file is a simple key value pair like format.

Each line is of the format:
`ApplicationIdentifier = Text`

The ApplicationIdentifier is used by the text elements in the application to pick up the right text and should not be changed.

See further down for a mapping list.

Tip:
If you want a line break in the translated text, you can use a `\n`.

Tip: Make sure there is a space before and after the `=` otherwise it won't pick up the translation!

## Font localisation

As different languages may use different characters and fonts do not always have support for every character, font setup may have to be done to support them.

This requires editing of the Unity project.

The current setup allows for at least:

- English
- Spanish
- French
- Hebrew
- Estonian
- Portuguese
- Danish

### Set fonts for language

The font objects used for each language can be defined in `Assets/Localisaton` in the `Language Fonts` object.

![Font object display](images/localisation/language-fonts.png)

You can add a new language set by increasing the Size. A new items will be added at the bottom (and will be a copy of the last one). You can set the language name (to match the `.txt` language filename) and the fonts that should be used for it.

The font objects themselves are located in `Assets/Fonts`.

### Adding/editing fonts

TrueType Fonts (.ttf files) and OpenType Fonts (.otf files) are supported and can be dropped in.

The project uses TextMeshPro elements in places to improve the visual quality of the text. These need font objects to be created (these are the signed-distance field (SDF) fonts).   They bake characters into an image.

To create a new TextMeshPro font for a new font:

1. Select the font in the assets window
2. Right click or use the menu. Go `Assets > Create > TextMeshPro > Font Asset`
    ![Create font](images/localisation/create-tmp-font.png)
3. There should now be a new SDF asset underneath the original font in Assets

If you wish to use an existing font with different characters, you can duplicate an existing one by selecting it and using `Control+D` or go to `Edit > Duplicate`

To change the font characters, click on the SDF font and in the inspector select "Update Atlas Texture".

![Update atlas texture button location](images/localisation/update-atlas.png)

You can enter the characters in a few different ways:

![Font Character Set options](images/localisation/font-chars.png)

The current way is a Unicode range, but you can select `Custom Characters` to type out all the characters yourself. Or you can read them in from a file.

Once the characters are set, click the `Generate Font Atlas` button. It'll report if any characters are missing from the font.

Click the `Save` button to save changes, otherwise the font asset will not be updated.

![Generate atlas](images/localisation/generate-atlas.png)

**Note**: If the font atlas population mode is set to `Dynamic`, it should be able to pick up characters that haven't been baked in. There just might be a slight initial performance cost. So don't sweat this step too much.

![Dynamic mode](images/localisation/dynamic-mode.png)

## ApplicationIdentifier mappings

This table describes where each of the translations get used:

| ApplicationIdentifier |Use location(s) |
| ------------- | ------------- |
| NextSceneButton  | The next scene button located at the top right of the tutorial scene |
| SwitchVRText| The button that lets you change the VR SDK being used|
| SDKDescription| The title when choosing a new VR SDK to be used|
| CancelButtonText| The text of buttons to cancel a change|
| PickUpPrompt| The tutorial prompt to pick up the bread|
| PickUpPhonePrompt| The tutorial prompt to pick up the phone |
| ScrollPrompt| The tutorial prompt to scroll the phone photos |
| TakeAPhoto| The tutorial prompt to take a photo|
| TeleportPrompt| The tutorial prompt to teleport|
| TutorialSignRightText| The text that appears on the right side of the green sign near the trees |
| TutorialSignLeftText| The text that appears on the left side of the green sign near the trees |
| TutorialPhoneHeading| The photos app heading text for the tutorial |
| TwitterPhoneHeader| The twitter app heading text |
| SentTime| Describes the sent time on the receiver's phone for twitter |
| ReplyingToText| The text saying the receiver is replying to the hate speech |
| ViewButtonText| The text of the button to view the hate speech message |
| ReplyButtonText| The text of the button to reply to the hate speech |
| SendButtonText| The text of the button to send the reply to the hate speech |
| FriendTweetsAndLikes| Describes the number of retweets and likes on twitter for the receiver's friends|
| TweetButtonText| The text of the button to send a tweet|
| AppName1| The name of the first application for notifications the receiver gets (Messages) |
| AppName2|The name of the first application for notifications the receiver gets (Messenger) |
| Tweets| The 1st tab on the sender's twitter feed|
| TweetsAndReplies|The 2nd tab on the sender's twitter feed |
| Media| The 3rd tab on the sender's twitter feed|
| Likes| The 4th tab on the sender's twitter feed|
| FollowingAndFollowers| Text for showing the number of followers and people the sender is following. `{FollowingCount}` is a placeholder for the number of people the sender  following. `{FollowersCount}` is a placeholder for the number of people following the sender|
| JoinedDate| The joined date for the sender on twitter|
| EditProfile| The text of the edit profile button on the sender's twitter|

## Localising more fields

We are using the [Lean Localisation](http://carloswilkes.com/Documentation/LeanLocalization) package for localisation.

If you add more fields that you want to be localisable, then all you need to do is:

Unity **Text** components: Add a Lean Localized Text script. Set the Translation Name (a new identifier) and Fallback Text.
Also add in a Lean Localized Text Font script with Translation Name being `NormalFont`.

![Unity View of setup](images/localisation/text_localisation.png)

**Text Mesh Pro** components: Add a Lean Localized Text Mesh Pro UGUI script. Set the Translation Name (a new identifier) and Fallback Text.
Also add in a Lean Localized Text Mesh Pro UGUI Font script with Translation Name being one of: `MediumSdfFont`, `NormalSdfFont` or `LightSdfFont`.

![Unity View of setup](images/localisation/textmeshpro_localisation.png)

You can then use the Translation Name in the localisation files, adding a new line in for it.
The Fallback Text is used if the loaded localisation file does not contain the new Translation Name.