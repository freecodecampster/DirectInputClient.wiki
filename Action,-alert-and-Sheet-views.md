Here is an example of how to use Action Sheets, Alerts, and Sheet views in SwiftUI.

```
import SwiftUI
import PlaygroundSupport

struct MyPlaygroundView: View {
    @State private var showingActionSheet = false
    @State private var showingAlert = false
    @State var showingSheet = false
    
    var body: some View {
        Group {
            
            Button(action: {
                self.showingActionSheet = true
            }) {
                Text("Show Action Sheet")
            }
            .actionSheet(isPresented: $showingActionSheet) {
                ActionSheet(title: Text("Hello, I'm an action sheet"), message: Text("I offer one choice"), buttons: [.default(Text("Dismiss Action Sheet"))])
            }
            
            Button(action: {
                self.showingAlert = true
            }) {
                Text("Show Alert")
            }
            .alert(isPresented:$showingAlert) {
                Alert(title: Text("Hello I'm an alert"), message: Text("Don't worry these buttons are just for show"), primaryButton: .destructive(Text("Delete")) {
                    print("Deleting...")
                    }, secondaryButton: .cancel())
            }
            
            Button(action: {
                self.showingSheet.toggle()
            }) {
                Text("Show Sheet")
            }.sheet(isPresented: $showingSheet) {
                DetailView()
            }
            
        }
    }
}

struct DetailView: View {
    @Environment(\.presentationMode) var presentation
    
    var body: some View {
        VStack {
            Spacer()
            Button(action: {
                print("globe")
            }) {
                Text("Globe icon")
                Image(systemName: "globe")
                    .font(.headline)
            }
            Spacer()
            Button("Dismiss") { self.presentation.wrappedValue.dismiss() }
            Spacer()
        }
    }
}

PlaygroundPage.current.setLiveView(MyPlaygroundView().edgesIgnoringSafeArea(.bottom).border(Color.gray))
// iOS Playground only not valid in Xcode Playgrounds
PlaygroundPage.current.wantsFullScreenLiveView = true
```