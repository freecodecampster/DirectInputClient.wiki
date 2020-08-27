Welcome to the DirectInputClient wiki!

## Usage

The code provided is an example of how to use SwiftUI Buttons in a Playground to send textual commands to a Python server. You are expected to know enough Swift to edit it for your own purposes. There is an abundance of SwiftUI tutorials available on Apple Developer, and Youtube. SwiftUI is the easiest interface API I have come across I'd say it's even easier to implement than HTML and JavaScript.

A SwiftUI interface is composed of a hierarchy of views. You might have a TabView at the very top. Then each tab view contains another view and so on.

You can download a release and open it in a Playground or build up a Playground from the source files. 

## Basics

Specify the IP Address of the Server - run ipconfig at the command prompt on Windows to find the ipv4 address

// MARK: - Server Address

/// Address of Python Server that simulates key presses
let serverIPAddress = "192.168.0.16"

Next tell the playground what buttons need to be displayed and their properties that is name, key to press, image to display and so on. A Swift array is used for each stack buttons.

If I wanted two buttons in the first stack:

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

You can then pass this array to CreateButtonsFromArray which create a SwiftUI button for each array item. Embed these in a stack or other suitable view.

The messageText is a String that is sent to DirectInputServer which then processes the String and carries out the key commands. Look at DirectInputServer.swift for button examples.


Swift Code:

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