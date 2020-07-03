Brief overview of some of the important scripts, for any developers looking to extend the project.

Note that this project being a prototype is reflected in the code quality!

## VR Interactions

This project is built with VRTK, you can see the documentation for it [here](https://vrtoolkit.readme.io/docs).

Some of VRTK has been changed, along with new functionality.

Scripts of interest might be: `PlayAreaLimitedTeleport`, `HapticOnObjectTouch`, `DisableTeleportOnTouch`, `DisableTeleportOnValidPointer`, `SteamControllerColour`, `ScrollWithTouchpad`, `SnapToFloor`, `TrackedObject`, `VR_SceneChanger`, `VR_SittingDetection`, RotateBasedOnStartingSide

## POV Switching

`PerspectiveChanger` is used to do the POV switch.  
`PerspectiveChangeTrackingAdjust` will adjust the POV switch in the sender room if the chair tracking is not wanted.

## Social media feeds

The message flow is done with `ScreenMessageFeedView` (which has ended up being quite big!) using `ScreenMessage`.

Related parts that deal with it are: `ScrollRectDetector` and `SenderRoomInteraction`.

`TextEnterer` for the typing of the messages by the receiver and sender.

## Scenario

See `MessageFeedEditor` for the UI for editing the message feeds.

See `ScenarioSpreadsheetLoader` for loading a scenario from Excel.

See `SocialMediaScenarioEditor` for importing of a spreadsheet and saving it to the project.

## Localisation

We are using the [Lean Localisation](http://carloswilkes.com/Documentation/LeanLocalization) for localisation.

This is extended by making the languages be picked up at runtime with `LocalisationManager` and `LanguagePickerUI` to pick the language.
