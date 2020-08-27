Welcome to the DirectInputClient wiki!

# DirectInputClient
 Press buttons on screen that send keystrokes from an iPad Playground to Windows DirectX Games.
 
 Requires DirectInputServer https://github.com/freecodecampster/DirectInputServer
 
 The code examples below may be out of sync with the latest source code. Check the source code for up to date examples.
 
 How it works
 ![How it works](https://github.com/freecodecampster/DirectInputServer/blob/master/images/DI.jpeg)
 
 Playground Screenshot v3
![Playground Screenshot](https://github.com/freecodecampster/DirectInputClient/blob/master/Playgroundv3.jpeg)

 
 The foremost window receives the commands.

## Requirements

iPad running iOS 13+ Playgrounds and Windows 10. The Python server runs on Windows 10. A pre-built executable is available. Make sure the latest versions of both DirectInputClient and DirectInputServer are used as how commands are processed is likely to have changed.

This playground can run on macOS and iPadOS.

## Usage

Copy the contents of DirectInputClient.swift into a Swift Playground Page on iPadOS. Choose the blank template not the Xcode template as you need to edit the manifest.plist to get the playground to extend beyond the screen's safe area - this plist file doesn't exist in Xcode templates. Also copy the contents of Scancodes.swift into a file of the same name located in the sources folder.

Specify the IP Address of the Server - run ipconfig at the command prompt on Windows to find the ipv4 address

// MARK: - Server Address

/// Address of Python Server that simulates key presses
let serverIPAddress = "192.168.0.16"

Next tell the playground what buttons need to be displayed and their properties that is name, key to press, image to display and so on. A Swift array is used for each vertical column or VStack of buttons.

If I wanted two buttons in the first column:

Swift Code:

```
let firstButtonsArray: [Buttons] = [
    Buttons(
        imageSystemName: "house.fill", 
        name: "Domestic", 
        background: Color.red, 
        messageText: "\(Scancode.F1.rawValue)", 
        toggleButton: false),
    Buttons(
        imageSystemName: "dollarsign.square.fill", 
        name: "Financial", 
        background: Color.init(UIColor.systemYellow), 
        messageText: "\(Scancode.F2.rawValue)", 
        toggleButton: false),
]
```
Each button can display an image as defined by https://developer.apple.com/design/human-interface-guidelines/sf-symbols/overview/

The messageText is a String that is sent to DirectInputServer which then processes the String and carries out the key commands. Look at DirectInputServer.swift for button examples.

```
// MARK: - Data Sources
// Sent string commands should be single space delimited
// "command1 command2 command3"
// A button which sends only one key command can have toggle behaviour useful for the SHIFT key for example
// "<TOGGLEON>command1" presses the key
// "<TOGGLEOFF>command1" releases the key
// "<STOP>" gracefully terminates the connection
```
In Swift Playgrounds run the playground, tap the buttons and have fun! When it is time to stop press the trash can icon in the top right to close the connection - otherwise your Python Server will just crash. No harm is done it just means you'll have to start the Python Server again if you wish to continue.

## Test Environment
iPad Pro 9.7 on iOS 14 beta running Swift Playgrounds and Windows 10 v2004.
Local Wireless Network.

## Results 
Very quick from button press to executing the key press in game. Playgrounds have a very small file size. Robust, reliable communication with Network API.
 


https://guides.github.com/features/mastering-markdown/