## Getting the Playground live view to go beyond the safe area
In Finder go to the playground file and right-click show package contents.

Navigate to the playground page where you want the live view to run. It is buried a few levels deep. For a playground named "My Playground" here is the path.

Blank.playgroundbook/Contents/Chapters/Chapter1.playgroundchapter/Pages/My Playground.playgroundpage/Manifest.plist

With Xcode you can edit the Manifest.plist. Add a key to the root named "LiveViewEdgeToEdge" of type Boolean and set its value to 1(YES).

As an alternative you can download the playground I have uploaded which has the Manifest.plist already edited.

![Liveview Screenshot](https://github.com/freecodecampster/DirectInputClient/blob/master/liveview.jpeg)