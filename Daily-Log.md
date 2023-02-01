# Daily Log
## Day 1 - 9/1/23

OVERVIEW

Native:

- react native
    - ARKit & ARCore
    - ViroReact
        - based on 2 APIs (**ARKit for iOS** and **ARCore for Android)**
        - open source
- Swift (strictly iOS)
    - ARKit
- Unity + Vuforia

Web AR

- PWA?
    - 8thWall
    - A-frame
    - AR js
    - EasyAR (OpenVC)

Research

- Native vs Web
    - camera access
    - notifications
    - download threshold
    - memory usage
    - offline use (local storage/ memory)
- differences per AR framework
    - image tracking
    - marker issues
    - accuracy
    - memory usage

Planning:

Week 1: Exploring Native app development (React Native, Swift) + PWA development

Week 2: Start exploring (free) AR frameworks for first demos

Week 3: Exploring paying AR frameworks (with free trial period +- 14 days?)

week 4: Summary, final demos, overview of findings

Questions:

- What is expected? How much?
- Meeting once a week?
- Deliverables: small demos + ‘tech summary’
- Personal issues
- 

1. Learning React Native
- [https://reactnative.dev/](https://reactnative.dev/)
- prerequisites:
    - XCode (already installed)
    - Homebrew (already installed)
    - Expo
        - [https://docs.expo.dev/](https://docs.expo.dev/)
        - to build native JS/TS projects for all devices
        - [https://docs.expo.dev/get-started/installation/#requirements](https://docs.expo.dev/get-started/installation/#requirements)
            - needed to use Expo CLI:
                - Node js (LTS even number)
                - Git
                - Watchman (update brew first)
                    - what is watchman? ([https://developers.facebook.com/blog/post/2021/03/15/eli5-watchman-watching-changes-build-faster/](https://developers.facebook.com/blog/post/2021/03/15/eli5-watchman-watching-changes-build-faster/))
                        - for incremental build: keep track of which files have changed while working on app development, so that you don’t need to rebuild the whole project, when only certain things have been changed
                - yarn (why not npm?)
                    - install via npm ([https://classic.yarnpkg.com/en/docs/install#mac-stable](https://classic.yarnpkg.com/en/docs/install#mac-stable))
                - Visual Studio code (already installed)
                    - Extension for Expo
                        - Expo tools ([https://marketplace.visualstudio.com/items?itemName=byCedric.vscode-expo](https://marketplace.visualstudio.com/items?itemName=byCedric.vscode-expo))
- Expo Tutorial
    - [https://docs.expo.dev/tutorial/introduction/](https://docs.expo.dev/tutorial/introduction/)
    - creating universal apps
    - Need Expo Go app on physical device
    1. Initialise expo app
        - create-expo-app
    2. Install dependencies
        - npx expo install react-dom react-native-web @expo/webpack-config
        - 

- Getting started with React Native
    - [https://reactnative.dev/docs/getting-started](https://reactnative.dev/docs/getting-started)
    - Setting up your app
        - [https://reactnative.dev/docs/environment-setup](https://reactnative.dev/docs/environment-setup)
        - Expo or React Native CLI
            - npx create-expo-app
            - connect on your device with Expo go app if you’re on the same network

COACH MEETING - 9/1/23 13u

- It might be useful to first make a list of which features or properties you want to compare in this project. That way you have a clear view of where you want to go with this project.
    - You can look for inspiration in other comparative studies.
    - Vb [dev.to](http://dev.to/), medium
- React or vanilla JS can be okay for what you want to do. Start with frameworks you are familiar with first.
- Will there be any backend? Maybe just work with querystring, so that you can have some customisation in your link, without needing a real backend (vb name, message…)
- Not everything you want to compare, needs to be in your end product (vb notifications…)
- You could look into:
    - how long it took you to set up
    - how is the documentation
    - how big/helpful is the community
    - (actual features can easily be compared via documenation)
- You can turn Notion into a blog ([feather.so](http://feather.so/), simple.ink)
- It seems like a good idea to keep a daily blog (even just for yourself) and maybe make weekly summaries of what you learned and your findings. The final result will probably be a fully written article, you could post this on medium or [dev.to](http://dev.to/).
- Next meeting: Friday 15h30

LOOKING INTO SOFTWARE COMPARISON ARTICLES

[https://dev.to/software-comparisons](https://dev.to/software-comparisons)

- First impression: comparing 2 things at a time
- Idea:
    - I will probably have different comparison classes. → web vs native AR, comparisons within web AR, comparisons within native AR, general (pricing, documentation, level of difficulty …)
    - Need to take into account my own background: I start with knowledge of React, no knowledge of native, ….


## Day 2 - 10/1/23

### EXPLORING SOFTWARE COMPARISON ARTICLES

[https://dev.to/software-comparisons](https://dev.to/software-comparisons)

- First impression: comparing 2 things at a time
- Idea:
    - I will probably have different comparison classes. → web vs native AR, comparisons within web AR, comparisons within native AR, general (pricing, documentation, level of difficulty …)
    - Need to take into account my own background: I start with knowledge of React, no knowledge of native, ….
    

Examples:

1. [**web3.js vs ethers.js: a Comparison of Web3 Libraries**](https://dev.to/lparvinsmith/web3js-vs-ethersjs-a-comparison-of-web3-libraries-2ap5)
    
    This article compares 2 JS libraries with similar functionalities.
    
    - Quantitive comparison:
        - release date, github stats (stars, contibrutors), bundle size
    - API differences (methods, separation of roles)
    - comparing actual functions that should deliver the same result (amount of code?) (side-by-side examples)
    - support with other (open source) libraries/frameworks
        - idea: maybe look how easily integrated in React? React wrappers?
        
2. [**Python GUI, PyQt vs TKinter**](https://dev.to/amigosmaker/python-gui-pyqt-vs-tkinter-5hdd)
    
    Article about comparing Python GUIs.
    
    - Advantages vs differences
        - Learning resources
        - code flexibility
        - Ease to learn vs ease to master (learning curve)
        - dependencies
3. [**React vs Vue vs Angular vs Svelte**](https://dev.to/hb/react-vs-vue-vs-angular-vs-svelte-1fdm))
    
    Article comparing JS frontend frameworks.
    
    - popularity
        - google trends, NPM trends, and the Stackoverflow 2020 survey results
        - =/= larger community!
    - community/resources
        - spectrum chat
        - gitter chat
        - discord
        - stackoverflow
        - tutorials (paid/free), recentness of the tutorials
    - performance (how do you perform these tests?)
        - speed test
            - use a set task and compare the speed to execute
            - table with actions + speed
            - slowdown geometric mean?
        - startup test
        - memory test
        - 
    - learning curve
        - The way the author handled this factor seemed a bit subjective to me. The author kept estimating ‘probably a day to learn’, without any real ‘evidence’.
    - real-world examples
        - companies that use the framework
    - open-source?
    - release date
    - who it’s developed by
    
4. [**JSX.Element vs ReactElement vs ReactNode**](https://dev.to/fromaline/jsxelement-vs-reactelement-vs-reactnode-2mh2))
    
    

Ideas for comparison classes:

GENERAL

- How recently/frequently updated?
- Github stats (how big is the community?)
- Bundle size of packages
- Side-by-side comparison of similar functions/features
    - ease of implementation
    - clarity of code
    - length of code
    - syntax?
- Support/integration in other frameworks (mostly react/vanilla js?)
- Keeping track of advantages/disadvantages I encounter.
- Differences between the frameworks (without making a judgement about them already, just factual statements of differences)
- Availability/clarity of Learning resources/documentation
- Learning curve: Ease/Difficulty to learn
    - Learning dependencies
- Real world examples
- github
- open-source?
- popularity
    - google trends, NPM trends, and the Stackoverflow 2020 survey results
    - =/= larger community!
- community/resources
    - spectrum chat
    - gitter chat
    - discord
    - stackoverflow
    - tutorials (paid/free), recentness of the tutorials
- performance
    - speed
    - startup
    - memory
- Debugging?
- 

(my own thoughts:)

- Price
- Device range
- Time I spent on learning it?
- Pre-required knowledge → can it be implemented in any/many frameworks?
- personal opinion of preference?
- download necessities?

SPECIFIC FOR AR

- Accuracy of image tracking
- Limitations/conditions for tracking image look
- Device range
- How far can you go?
- Possibilities/qualities of animations?
- Internet speed dependency
- Possibility/memory usage of local storage/offline use
- what happens in darker rooms?
- link to camera quality?
- Permissions camera access

CHARACTERISTICS

- name
- summary of goal/purpose
- price
- use cases?
- community size
- amount of libraries/tools on top of this framework
- 

Note:

- Mention (my own) prerequisites/previous knowledge to have clear view for learning curve/ difficulty to implement in known frameworks…
- Sometimes it comes down to opinion, you could compare 2 things and note differences, without a ‘clear’ objective view of what is ‘better’.

### EXPLORING AR

1. [**XR, AR, VR, MR – what’s the difference?**](https://www.hyve.net/en/blog/all-about-virtual-reality/#:~:text=XR%20offers%20an%20experience%20for,overlaid%20on%20the%20real%20world)
    - XR
        - = extended reality, refers to all **combined real and virtual environments** and man-machine interactions
        - umbrella term for AR, VR, …
            - AR = augmented reality
                - virtual information and **objects are overlaid on the real world**
                - “This experience enriches the real world with digital details such as images, text and animations, which are accessed through AR glasses or via screens, tablets and smartphones. **Users are not isolated from the real world**, but can interact and see what is happening in front of them.”
                - example: pokémon go, face filters (snapchat, instagram)
            - VR = Virtual reality
            - MR = Mixed reality
        - Examples:
            - Ikea AR functionality
            - Rolex AR app
            
            → both are representative forms of XR
            
2. [**What is augmented reality (AR)?**](https://www.techtarget.com/whatis/definition/augmented-reality-AR)
    - integration of digital information with the user's environment in real time
    - information overlaid on top of real-world environment
    - via smartphone or glasses
    - term coined by Thomas Caudell in 1990
    - Requires hardware components:
        - processor
        - sensors:
            - camera, GPS (for user location), accelerometers, solid-state compasses (device orientation)
        - display
        - input device
    - Can need a lot of processing power depending on computationally intensive program (data processing can be offloaded to different machine)
    - tie data to augmented reality markers in the real world
    - “When a computing device's AR app or browser plugin receives digital information from a known marker, it begins to execute the marker's code and layer the correct image or images.”
    - AR vs VR
        - “The biggest difference between AR and VR is that augmented reality uses the existing real-world environment and puts virtual information on top of it, whereas VR completely immerses users in a virtually rendered environment. While VR puts the user in a new, simulated environment, AR places the user in a sort of mixed reality.”
    - Examples:
        - Retail apps: to show items in user’s environment
            - Target app
        - Tools and Measurement apps: use AR to measure different 3D points in the user's environment
            - Apple Measure app
        - Entertainment and games
            - Snapchat face filters
            - Pokémon go
        - Military
        - Architecture
        - Navigation
        - Archaeology
        - logistics training
            - Google glasses (glasses device for AR)
    - ARKit: Apple’s open source mobile AR development tool set
        - Improved Depth API
        - vb Target, Ikea
    - ARCore: Android equivalent
        - uses geospatial API with data from Google Earth 3D models, Street View image data from Google Maps
        - improved Depth API
3. [**What is augmented reality or AR?**](https://dynamics.microsoft.com/en-us/mixed-reality/guides/what-is-augmented-reality-ar/))
    - AR = enhanced, interactive version of a real-world environment achieved through digital visual elements, sounds, and other sensory stimuli via holographic technology
    - 3 features:
        - combination of digital and physical worlds
        - real-time interactions
        - accurate 3D identification of virtual and real objects
    - Types of virtual realities
        - AR = Augmented reality
            - overlay real-world views with digital elements
            - limited interaction
        - VR = Virtual reality
            - immersive experiences, isolating user from real world
            - via headset device
        - MR = Mixed reality
            - combining AR and VR elements
            - digital objects can interact with the real world
        - XR = Extended reality
            - covers all types of technologies that enhance our senses
            - includes AR, VR, MR
    - Types of AR:
        
        Determines how you can display images and information.
        
        - marker-based
            - uses image recognition to identify objects already programmes in your AR device or application
            - Placing objects in view as points of reference helps AR device determine position and orientation of the camera.
                - This is done by switching camera to greyscale and detecting a marker. This marker is then compared with all the other markers in its information bank. Once device finds a match, it uses that data to mathematically determine the pose and then can place the AR image in the right spot.
        - markerless
            - more complex
            - no point on which your device will focus
            - So, device must recognize items as they appear in view.
            - Via recognition algorithm, device looks for colors, patterns, features to determine object and will orient itself via time, accelerometer, GPS and compass information. Then use camera to overlay an image within real-world surroundings.
    - How does AR work?
        - AI : most AR solutions need AI to work
        - AR software: tools and apps used to access AR.
        - Processing: usually using devices internal operating system
        - Lenses: need lens or image platform to view content or images
        - Sensors: AR system needs data about environment to align real and digital world. Camera captures info and sends it through software for processing.

### CONSIDERING AR FRAMEWORKS

From my research before the winter break, I already had some AR frameworks I wanted to look into.

NATIVE:

- ViroReact → for React native (based on ARKit and ARCore)
- ARKit (iOS)
- ARCore (Android)
- Vuforia (Unity) (iOS + Android)

WEB

- A-frame
- 8th Wall
- AR.js
- Zappar

But, I also asked some people at In The Pocket, where I plan to do my internship next semester, for some recommendations of AR related frameworks that are used by them.

I got the following recommendations:

- Babylon.js (for web based solutions)
- WebXR (https://github.com/immersive-web/webxr)
- Vulkan
- Unity + C#
- 8th wall (web), with a warning for pricing for commercial use
- AR.js (open source) (web)
- Blippar (web)
- Zappar (web)
- Onirix (web)
- AR Foundation (native: iOS + android via Unity)
- ARKit (native iOS)
- ARCore (native Android)

FINAL SELECTION

#### Web

- 8th wall
- AR js
- Babylon.js + WebXR
- (Zappar)

#### Native

- ARCore (react native)
- ARKit (swift + react native)
- unity

DEMO GOAL

Receiver:

- scan QR code (with info of message content)
- Use physical card as image marker to show message
- Maybe have animated figure?

Sender:

- Create secret message
    - Add text/name
    - add image (maybe animated)
    - maybe choose from different possible marker images??
- Create QR code to send to someone

#### Some preliminary learning

Life long learning: REACT NATIVE

Since I will be looking into some native AR frameworks as well, (and leading up to my internship), I wanted to start learning React Native. I felt like this would be a good starting point to get into my first native coding project, since I have some experience with React already. 

I started exploring React Native (via Expo) yesterday, so I will start by continuing this first tutorial.

[https://docs.expo.dev/tutorial/introduction/](https://docs.expo.dev/tutorial/create-your-first-app/)

- add the right assets
- Installing dependencies (npx expo install react-dom react-native-web @expo/webpack-config)
- to run development mode: npx expo start
    - open app on phone via expo go app (scan QR code)
    - open on web
    - open on iOS simulator (XCode)
    
    ![image](https://user-images.githubusercontent.com/91590248/211615562-84a0cb34-6755-4d81-97a9-c3d1c4e73d06.png)
    

BABYLON JS

(SWIFT)

(UNITY)


## Day 3 - 11/1/23

#### Some preliminary learning

REACT NATIVE

[https://docs.expo.dev/tutorial/build-a-screen/](https://docs.expo.dev/tutorial/build-a-screen/)

- Built in components
    
    [[Core Components](https://reactnative.dev/docs/components-and-apis)](https://reactnative.dev/docs/components-and-apis)
    
    [https://reactnative.dev/docs/libraries#finding-libraries](https://reactnative.dev/docs/libraries#finding-libraries)
    

problem while working: create-expo-app creates a git repo in a new folder. But, since I already had a git repo to keep track of all my code for my passion project, I needed to add this subfolder as a submodule to my git repo.

- styling: in JS
    - via style prop (camelCasing)
    - [[Styling in React Native](https://reactnative.dev/docs/style)](https://reactnative.dev/docs/style)
    
    ![image](https://user-images.githubusercontent.com/91590248/211884051-13938887-4b43-42c3-a653-21b80cc704c7.png)

- add an image: use ‘require’ to add static image from assets
    
    ![image](https://user-images.githubusercontent.com/91590248/211884121-ab6744cb-86db-4f2c-bd79-a515540a4616.png)
    
- divide components into files
    - components folder
- Pressable component
    - touch event on phone
- different styling for different usage of same component
    - theme prop
    - icons from expo: @expo/vector-icons
    - use in-line styling → last defined styles are used

Adding functionalities

- pick picture from device
    - Expo SDK library expo-image-picker
- use the picked image
    - uri (Uniform Resource Identifier) of the image
    - use a state variable
    

Creating a modal

- presents content above the rest of your app
- transparent instead of transparent=’true’!!

Adding gestures

- react native gesture handler library
    - [https://docs.swmansion.com/react-native-gesture-handler/docs/](https://docs.swmansion.com/react-native-gesture-handler/docs/)

Take Screenshots

- react-native-view-shot and expo-media-library libraries
- user permissions
    - usePermissions hook → might be important for me with camera access!
        - permission status
        - requestPermission method
        - on first load: permission is null → trigger requestPermission if it is null
- `import { captureRef } from 'react-native-view-shot';`
    - takes screenshot of a View and returns uri of picture
    - put reference on the view you want to capture
    - returns promise with uri

Handle platform differences

- browser can’t take screenshot via react-native-view-shot library
- make exceptions to get same functionality on all platforms
- for web: dom-to-image library
- Platform module of React Native gives acces to info about platform on which app is running
    - use Platform.OS to check
- Problem: i needed to install some packages to use web option:
    - npx expo install react-native-web@~0.18.9 react-dom@18.1.0 @expo/webpack-config@^0.17.2
- Problem: seems like there are some problems with Modal on web
    
    

status bar, splash screen, app icon

- status bar
    - expo-status-bar library
    - <StatusBar> component
    - change style of StatusBar component (light)
- splash screen
    - loading screen
    - app.json file with path defined in splash.image property
    - white bar on android → set background color for splash screen
        - change this in app.json file
        
        ![image](https://user-images.githubusercontent.com/91590248/211884226-38a16440-29bc-4474-935c-07cb4ee22016.png)
        
    - prevent splash screen from disappearing very quickly → manually set this via expo-splash screen library (only use this for testing!)
        - import * as SplashScreen from 'expo-splash-screen';
        
        SplashScreen.preventAutoHideAsync();
        setTimeout(SplashScreen.hideAsync, 5000);
- App icon
    - same as splash image → path to icon.png in app.json (icon property)
    

Extra documentation: [https://docs.expo.dev/tutorial/follow-up/](https://docs.expo.dev/tutorial/follow-up/)

## Day 4 - 12/1/23

Plan for today: set up the ‘skeleton’ for my basic demo in React Native.

### Reminder of functionalities:

There are 2 parts of the app:

- Sender
    - Choose tracking image
    - Create visuals on top of tracking image
        - name
        - message
        - (animated) figures
    - test out the design (think about session storage, how to not loose what they are working on, when page is refreshed or something)
    - Create a QR code with the used data to send to someone
- Receiver
    - scan QR code with data
    - use camera

Random thought: since a web option is available with React Native, it might also work to look at the web AR in react native for the web app version?

[https://necolas.github.io/react-native-web/](https://necolas.github.io/react-native-web/)

### Wireframes

I wanted to start making up the basic version (without the AR logic yet) of my demo app. So, to do this a bit more organised, I started with making some basic wireframes.

<img width="936" alt="image" src="https://user-images.githubusercontent.com/91590248/212043832-80a51c77-bfe4-4c26-b09f-515568e6156e.png">

### Trying to make the basic demo app in React Native

- background image?
    - [https://reactnative.dev/docs/imagebackground](https://reactnative.dev/docs/imagebackground)
- Navigation between screens
    - [https://reactnative.dev/docs/navigation](https://reactnative.dev/docs/navigation)
    - via library
        - npm install @react-navigation/native @react-navigation/native-stack
    - [https://reactnavigation.org/docs/getting-started/](https://reactnavigation.org/docs/getting-started/)
        - install dependencies:
            - npx expo install react-native-screens react-native-safe-area-context
        - wrap in navigator container
            - don’t nest navigator containers, just use 1 at the root of your app
        - React native doesn’t have built in global history stack (↔ web urls)
        - native stack provides gestures from iOS and Android (↔ web)
        - Install native stack navigator library
            - npm install @react-navigation/native-stack
            - depends on react-native-screens
        - createNativeStackNavigator
            - returns object with 2 properties (which are components)
                - Screen
                - Navigator
                    - Navigator contains Screen elements as its children, to define configuration for routes
        - NavigationContainer
            - component that manages navigation tree
            - contains navigation state
            - render at root of app (App.js)
                - must wrap all navigators structure
        - Use parameters when going to a route
            - Can this be a good option to give the info through the steps?
- Horizontal scroll
    - [https://rossbulat.medium.com/react-native-carousels-with-horizontal-scroll-views-60b0587a670c](https://rossbulat.medium.com/react-native-carousels-with-horizontal-scroll-views-60b0587a670c)
        - ScrollView
            - horizontal=true

I'm struggling a bit to work quicker with React Native. Right now it's going very slowly.


## Day 5 - 13/1/23

### Coach meeting

- Make a blog with short weekly overviews and clear description of the goal. (Will check if github wiki is okay).
- Don’t try to do too much, 1 framework for native and 1 for web will probably be enough work already
- Focus on the final article and research aspect.
- Github Student Developer Pack for free heroku credits
- 

### Setting up weekly blogpost + project overview

### Working on React Native demo app

- Image selection for tracking image
- text input for message
- tracking the message and image via  params that are passed through the navigation
- creating a QR code
    - [https://aboutreact.com/generation-of-qr-code-in-react-native](https://aboutreact.com/generation-of-qr-code-in-react-native/#:~:text=Generation%20of%20QR%20Code%20in%20React%20Native%20is%20very%20easy,for%20a%20two%2Ddimensional%20barcode)
        - `react-native-svg`
         and `react-native-qrcode-svg`
         package
            - !! some dependencies issues!! use this instead:
                - `npm i -S react-native-svg react-native-qrcode-svg`
        - QRCode component
        - [https://www.npmjs.com/package/query-string](https://www.npmjs.com/package/query-string)
            - to put params in querystring form
            - what about urls in apps?
                - [https://developer.android.com/studio/write/app-link-indexing](https://developer.android.com/studio/write/app-link-indexing)
                - [https://docs.expo.dev/guides/linking/](https://docs.expo.dev/guides/linking/)
                    - npm i expo-linking
- Saving result to pdf
    - [https://pspdfkit.com/guides/react-native/pdf-generation/from-html/?utm_source=google&utm_medium=paid_search&utm_campaign=hybrid&utm_content=react-native-html-to-pdf&utm_term=react native html to pdf&gclid=Cj0KCQiAn4SeBhCwARIsANeF9DInAdHi1ZywYg9zePJ_JHGNv6m-jlsm-upN9kTmnJUf2G27SA3jqv8aAq4vEALw_wcB](https://pspdfkit.com/guides/react-native/pdf-generation/from-html/?utm_source=google&utm_medium=paid_search&utm_campaign=hybrid&utm_content=react-native-html-to-pdf&utm_term=react%20native%20html%20to%20pdf&gclid=Cj0KCQiAn4SeBhCwARIsANeF9DInAdHi1ZywYg9zePJ_JHGNv6m-jlsm-upN9kTmnJUf2G27SA3jqv8aAq4vEALw_wcB)
    - [https://docs.expo.dev/versions/latest/sdk/print/](https://docs.expo.dev/versions/latest/sdk/print/)
        - seems difficult
    - idea: create a View component with the right images (qr code + tracking image) and take a screenshot and convert this to pdf?
    - 

Some findings:

- Extra steps are needed for scanning QR code:
    - you need a URL that is linked to your app, but this only works when you already have the app installed.


## Day 6 - 14/1/23

### Still working on React Native demo version of my app

Goals today:

- pdf download
- camera permissions
- QR code scanning

#### pdf

I think the best way will by using the expo print package and using html to pdf. But, with added images for the card.

- [https://docs.expo.dev/versions/latest/sdk/print/](https://docs.expo.dev/versions/latest/sdk/print/)
- [https://stackoverflow.com/questions/68081396/how-to-add-image-to-pdf-file-and-print-in-react-native-expo](https://stackoverflow.com/questions/68081396/how-to-add-image-to-pdf-file-and-print-in-react-native-expo)
    - you need to make a string with your html
    - for iOS you need to convert the images in your html to base64, can’t handle local assets
- need to take a screenshot of the QR code to put into the html file for the pdf
    - [https://docs.expo.dev/tutorial/screenshot/](https://docs.expo.dev/tutorial/screenshot/)
        - [https://stackoverflow.com/questions/54088873/convert-captured-image-to-base64-in-react-nativeexpo](https://stackoverflow.com/questions/54088873/convert-captured-image-to-base64-in-react-nativeexpo)
    - solution: put it directly in base64 form
- user permissions?
    - Right now there seems to be no problem downloading a pdf file, but don’t I need to ask for permissions?
    - [https://docs.expo.dev/versions/latest/sdk/media-library/](https://docs.expo.dev/versions/latest/sdk/media-library/)

General notes:

It seems like a lot of the time iOS needs some custom development.

#### Making a QR code scanner in react native

- [https://www.npmjs.com/package/react-native-qrcode-scanner](https://www.npmjs.com/package/react-native-qrcode-scanner)
- [https://www.toptal.com/react-native/react-native-camera-tutorial](https://www.toptal.com/react-native/react-native-camera-tutorial)
    - RNCamera (React Native Camera)
- [https://snack.expo.dev/@eseg/simple-qr-code-scanner](https://snack.expo.dev/@eseg/simple-qr-code-scanner)
- [https://javascript.plainenglish.io/qr-code-and-barcode-reader-app-using-react-native-expo-856ce6ce1df4](https://javascript.plainenglish.io/qr-code-and-barcode-reader-app-using-react-native-expo-856ce6ce1df4)

#### Camera permissions

- [https://blog.logrocket.com/react-native-permissions/](https://blog.logrocket.com/react-native-permissions/)
- [https://www.npmjs.com/package/react-native-permissions](https://www.npmjs.com/package/react-native-permissions)
- [https://docs.expo.dev/versions/latest/sdk/camera/](https://docs.expo.dev/versions/latest/sdk/camera/)
    - this seems like the best option for me
    - When testing it out, I noticed that the camera permissions are remembered when you give permission once.
    
    ![image](https://user-images.githubusercontent.com/91590248/212479288-bff380ed-89f3-4e2c-aeb0-82aad4ea237d.png)
    
    - there is a built in barcode method!
        
        ![image](https://user-images.githubusercontent.com/91590248/212479306-1bbaeb9a-4ffe-4901-bad8-9bb9ac1ddf65.png)
        
        ![image](https://user-images.githubusercontent.com/91590248/212479313-8a391ddc-ec00-4b7a-9c71-42a41545b028.png)
        
        ![image](https://user-images.githubusercontent.com/91590248/212479328-cd9e0f95-b4f4-44a4-91d4-6c8398ed7752.png) 
       
- [https://medium.com/@daboigbae/learn-react-native-camera-permissions-tutorial-735d37c75b65?source=topics_v2---------9-84--------------------da98073a_fdd3_4649_a141_9896d9ddafac-------17](https://medium.com/@daboigbae/learn-react-native-camera-permissions-tutorial-735d37c75b65?source=topics_v2---------9-84--------------------da98073a_fdd3_4649_a141_9896d9ddafac-------17)
    - using react-native-permissions library
        - https://github.com/zoontek/react-native-permissions
- [https://dev.to/gautham495/asking-for-permissions-in-react-native-c87](https://dev.to/gautham495/asking-for-permissions-in-react-native-c87)
- [https://www.freecodecamp.org/news/how-to-create-a-camera-app-with-expo-and-react-native/](https://www.freecodecamp.org/news/how-to-create-a-camera-app-with-expo-and-react-native/)

- Problem:
    - when navigating back after using camera, camera turns black
    - possible solution:
        
        [https://github.com/expo/expo/issues/5952](https://github.com/expo/expo/issues/5952)
        
        - [https://reactnavigation.org/docs/1.x/with-navigation-focus/](https://reactnavigation.org/docs/1.x/with-navigation-focus/)
    - Actual solution: using the isFocused property from react-navigation
        - [https://reactnavigation.org/docs/use-is-focused/](https://reactnavigation.org/docs/use-is-focused/)
            
            ![image](https://user-images.githubusercontent.com/91590248/212479359-d0132b00-8f86-4525-b3bb-9027cd8b8105.png)
            
            ![image](https://user-images.githubusercontent.com/91590248/212479375-9cc26c8e-9c4a-42bb-b0fa-0d4bad40ce40.png)
            
            ![image](https://user-images.githubusercontent.com/91590248/212479390-25dab075-e195-48bd-9235-1f92fc3f8648.png)

#### What I achieved today:
- I managed to add a pdf with the resulting QR code and chosen image, so that you can print the card. (It works without permissions, are they still needed to save the pdfs? I think there might be some stored permissions from another expo project, so I should revisit this maybe.)
- I used camera permissions to access the camera.
- I was able to scan the created QR code via the Camera object (expo camera library) and show the chosen message and image.

Full demo:

[sender-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481003-5f9be2be-43d0-4c15-981e-7f9830ff58b9.mp4)

[receiver-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481232-7e77179d-4b34-45c3-909a-4c94a9c4efe3.mp4)

#### Some first findings:
- Camera permissions are fairly easy to get in React Native via the expo-camera library.

    https://docs.expo.dev/versions/latest/sdk/camera/
- The permissions are stored, so if you have given it once, it automatically remembers this.

#### Next steps:
- Actually start implementing the AR functionality in my react native demo.
  - Will it rely on the same camera functionality? Do you need separate permissions for the camera usage?


## Day 9 - 17/1/23

### Coach meeting

- Project overview is good. Maybe just a bit more explanation about marker-based AR. Also for your final article, so that people who don’t know anything about it can still understand.
    - If you find a good resource or blog, you can also just link to it, instead of writing it all out yourself.
- Maybe put your repository on public, if you don’t mind your wiki being public.
- For the problem with React Native routing to specific page with querystring: see it as a ‘nice-to-have’, if you have time left.
- Maybe first make the web react demo skeleton, so that the ‘boring part’ is done and you can then just focus on AR itself for the rest of your time.
- Don’t try to plan on using too many AR frameworks. See how much time you have.
- If you can, add some choice for the AR design, not just text.
    - Good that you thought about it already. Just see what is possible when you are trying it out.
- Next meeting: Friday. Next week: Wednesday online. Still need to check for final week with the Integration Juries of the first years.
- I seem to be on track.

### Life long learning: Next JS

I want to explore Next js for the web version of my app. Since I have some experience with Nuxt for Vue, it should be quite similar to work with and should normally make things like routing a lot easier.

[https://nextjs.org/learn/foundations/about-nextjs?utm_source=next-site&utm_medium=homepage-cta&utm_campaign=next-website](https://nextjs.org/learn/foundations/about-nextjs?utm_source=next-site&utm_medium=homepage-cta&utm_campaign=next-website) 

- [https://nextjs.org/learn/basics/create-nextjs-app](https://nextjs.org/learn/basics/create-nextjs-app)
    - Some properties
        - Framework to build React applications.
        - page-based intuitive routing
        - pre-rendering (SSR, SSG)
        - Discord community
    - Setup
        - Need Node.js 10.13 or later
        - create-next-app
- [https://www.freecodecamp.org/news/nextjs-tutorial/](https://www.freecodecamp.org/news/nextjs-tutorial/)
    - create-next-app app-name
    - Sets up a new project with this structure:
    
    ![image](https://user-images.githubusercontent.com/91590248/212946467-752e790a-af23-4383-a145-b220bba3a73e.png)
    
    - Pages and styles folder
        
        ![image](https://user-images.githubusercontent.com/91590248/212946537-4eb17323-9aa4-4ee7-8294-ff2d60bd9870.png)
        
    - Pages and routing
        - just make new file in pages folder
        - no need for react router library anymore
        - dynamic pages
            - wrap file name in brackets
            - Example: for filename [slug].js
            
            ![image](https://user-images.githubusercontent.com/91590248/212946584-a6c31719-80ab-4b75-ad4a-b3a9128539bc.png)
            
            - useRouter hook to access info about app location or history
                - e.g. get query parameters
        - Link component form ‘next/link’
            - just use ‘href’ property to link to pages
                
                ![image](https://user-images.githubusercontent.com/91590248/212946686-429e984e-a3e8-4f20-9d7b-368b75827ca9.png)
                
            - you can add query by passing object to href prop
                
                ![image](https://user-images.githubusercontent.com/91590248/212946739-7a0da269-8098-46b7-87f4-10db5bad3a32.png)
                
            - Push to routes via .push method of useRouter hook
        - SEO
            - use Head component from next/head
            - to add meta data
        - API
            - api folder for backend
            - e.g. for data fetching

Starting to create the demo skeleton in Next js

- babel error
    - Without changing anything in the default created next project, I get the following error about babel:
        
        ![image](https://user-images.githubusercontent.com/91590248/212946816-48363970-99a7-440e-9a98-79fd81e7cf9e.png)
        
    - Solution:
        - [https://stackoverflow.com/questions/68163385/parsing-error-cannot-find-module-next-babel](https://stackoverflow.com/questions/68163385/parsing-error-cannot-find-module-next-babel)
            
            ![image](https://user-images.githubusercontent.com/91590248/212946889-be9b0e85-b9cf-4556-bce6-7a3e25a30dee.png)
            
        - `["next/babel","next/core-web-vitals"]`
        - This has removed the error
- Adding same page structure as React Native version
    
    ![image](https://user-images.githubusercontent.com/91590248/212946976-81f40a09-0b37-4432-980f-13638cb5819b.png)
    
- working with css modules
    - for local styling in clear file structure
- Horizontal scroll for image picker:
    - [https://www.npmjs.com/package/react-horizontal-scrolling-menu](https://www.npmjs.com/package/react-horizontal-scrolling-menu)
    - npm i react-horizontal-scrolling-menu
- use MUI icons
    - [https://mui.com/material-ui/material-icons/?query=arrow](https://mui.com/material-ui/material-icons/?query=arrow)
    
    ```
    npm install @emotion/react
    npm install @emotion/styled
    ```
    
- To pass image through routing parameter: use public folder for image assets and just use the path to the image
    - be careful with router!! you need to wait until router object is ready, before you can access the query that you passed through.
    - there seems to be some problem with the loading time of the query parameters
    - maybe it’s better to work with global states, and then in the end
- Creating  QR code
    - [https://www.npmjs.com/package/react-qr-code](https://www.npmjs.com/package/react-qr-code)
    - [https://www.npmjs.com/package/next-qrcode](https://www.npmjs.com/package/next-qrcode)
    - Need to get the current url
        - doesn’t work via window.location
        - [https://stackoverflow.com/questions/58022046/get-url-pathname-in-nextjs](https://stackoverflow.com/questions/58022046/get-url-pathname-in-nextjs)
            - get path via useRoute hook
    - hydration problem:
        - what is rendered on the server and the client does not match:
            - [https://stackoverflow.com/questions/55271855/react-material-ui-ssr-warning-prop-d-did-not-match-server-m-0-0-h-24-v-2](https://stackoverflow.com/questions/55271855/react-material-ui-ssr-warning-prop-d-did-not-match-server-m-0-0-h-24-v-2)
            - I’m guessing this is because I get the url on the client side to pass to the QRCode, so this will differ on the initial server side render
        - solution:
            - add a useEffect (on mount) that changes a state ‘loaded’ to true, when the page is first rendered (adding empty array as dependency in useEffect)
            - use conditional rendering of the QR code based on whether the page has loaded for the first time
            - This solved the hydration issues
- pdf download
    - [https://medium.com/knowsi/exporting-pdfs-with-next-js-714735f0a473](https://medium.com/knowsi/exporting-pdfs-with-next-js-714735f0a473)
    - [https://udithajanadara.medium.com/export-react-component-as-a-pdf-5afba8ba02ee](https://udithajanadara.medium.com/export-react-component-as-a-pdf-5afba8ba02ee)
    - How should I ask for permission of the user to download a file?
        - [https://www.appsloveworld.com/reactjs/100/53/how-to-ask-for-permission-to-download-files-on-nextjs](https://www.appsloveworld.com/reactjs/100/53/how-to-ask-for-permission-to-download-files-on-nextjs)



### Some first findings about web vs native:

- Sharing info via page routing parameters is a bit more convoluted in Next Js vs React Native (because of the server side rendering that needs to wait for the client side to be loaded, before being able to access the query).
- For web, we will be able to easily create a QR code that goes immediately to our web app on the right page and reads the info hidden in the querystring. (So, technically, a custom QR scanner in our app is not necessary if the user already has a built in QR scanner app. However, for a complete user flow, we will still add our own QR code scanner function on the receiver part of our app for the web version.).
- In React Native, ‘require(path)’ for an image source, was easily translated and transferred via the query params. For Next JS, this did not easily transfer via querystring, so instead, I opted to use my public folder to store my assets, to have static defined paths to my images, and just send the path string via the query to share the info between the pages.


## Day 10 - 18/1/23

### Pdf generation/download in React

- [https://blog.logrocket.com/generating-pdfs-react/](https://blog.logrocket.com/generating-pdfs-react/)
    - tells us how to create a pdf with pdf-react library
    - To download:
        - [https://stackoverflow.com/questions/51623836/how-do-i-download-a-pdf-file-onclick-with-react-pdf](https://stackoverflow.com/questions/51623836/how-do-i-download-a-pdf-file-onclick-with-react-pdf)
        - [https://react-pdf.org/advanced#on-the-fly-rendering](https://react-pdf.org/advanced#on-the-fly-rendering)
            - there’s a built in pdf download link
    - browser support:
        - [https://www.npmjs.com/package/react-pdf](https://www.npmjs.com/package/react-pdf)
        - Need v5 for older browsers
        - v4 for internet explorer 11
    - problem:
        - put Qrcode in the pdf
            - need to convert to image (base64?)
            - [https://stackoverflow.com/questions/56612023/react-create-a-qr-code-component-transform-it-into-a-base64-image](https://stackoverflow.com/questions/56612023/react-create-a-qr-code-component-transform-it-into-a-base64-image)
            - [https://www.npmjs.com/package/qrcode-base64](https://www.npmjs.com/package/qrcode-base64)
        - package to create base64 version of QR code
            - [https://www.npmjs.com/package/qrcode-base64](https://www.npmjs.com/package/qrcode-base64)
            - problem: it says type ‘gif’
        - Final solution:
            - [https://www.npmjs.com/package/qrcode](https://www.npmjs.com/package/qrcode)
            - qrcode package
            - can convert url to base64 png version of QR code
                - `QRCode.toDataURL('the url that needs to be converted to QR', { errorCorrectionLevel: 'H' }, function (err, url) {
                  console.log(url)
                })`
                - I can use this base64 result in both the pdf version and in my app itself.
                - 
- What about download permissions?
    - Seems like I do not need to use any permissions to download a file in the browser
    - The permissions are handled by the browser
        
        Example in safari:
        
        ![image](https://user-images.githubusercontent.com/91590248/213206675-2c97230e-1a44-4f71-bc42-82fe4bcef949.png)
        
        - If permission in browser is given once, it is remembered.
    - 

### Camera permissions/QR code scanner

- [https://stackoverflow.com/questions/67062336/react-not-native-ask-camera-permission](https://stackoverflow.com/questions/67062336/react-not-native-ask-camera-permission)
    - probably via navigator.getUserMedia
- Qr code reader package
    - [https://www.npmjs.com/package/react-qr-reader](https://www.npmjs.com/package/react-qr-reader)
    - need extra package:
        - npm i webrtc-adapter
            - problem: this is still not working
- [https://www.npmjs.com/package/react-camera-pro](https://www.npmjs.com/package/react-camera-pro)
    - works with IOS, Android and webcam
    - browser compatibility:
        - [https://caniuse.com/stream](https://caniuse.com/stream)
    - problem:
        - need extra package styled-components
        - doesn’t detect camera device
- [https://www.npmjs.com/package/react-qr-scanner](https://www.npmjs.com/package/react-qr-scanner)
    - with camera: only works via [[localhost](http://localhost/)](http://localhost) or https!
    - works, but still a problem:
        - If your refresh the Receiver page (where the QR code scanner is used), we get this error. But only if you refresh, not if you go through the link in the main menu…
        - Uncaught ReferenceError: document is not defined
            - [https://stackdiary.com/guides/referenceerror-document-is-not-defined/#:~:text=The "ReferenceError%3A document is not,such as in a Node](https://stackdiary.com/guides/referenceerror-document-is-not-defined/#:~:text=The%20%22ReferenceError%3A%20document%20is%20not,such%20as%20in%20a%20Node).
                - it’s probably again a hydration issue. The camera uses the document property, but this is a client side property, so you can’t access this when it is first rendered on the server.

### Trying to deploy the basic web demo

- I will try with vercel, since next js makes this very easy. (Vercel automatically uses the ‘next build’ process when it detects a next js project)
- Question:
    - I can link a github repo, but what should be deployed is in a subfolder of this repo… Can I do this?
    - [https://vercel.com/blog/advanced-project-settings](https://vercel.com/blog/advanced-project-settings)
    - It was actually very easy to do this, I just had to select a subfolder in the vercel set-up
    - Only thing I needed to look at was my npm install command:
        - I needed to override this with ‘npm install —legacy-peer-deps’ to not have any dependency tree issues with my packages
- The result:
    - [https://passion-project-dusky.vercel.app/](https://passion-project-dusky.vercel.app/)
    - Chrome:
        - browser automatically asks for camera permission
        - If I refresh, it doesn’t need to ask again
    - Firefox
        - asks automatically:
            - gives option to choose to remember this choice or not
            - If you don’t remember, it still remembers for a while, so on instant refresh, you don’t need to ask permission again
            
            ![image](https://user-images.githubusercontent.com/91590248/213206839-64ea4f06-cca0-47ad-a7c3-607130c3b6f5.png)
            
        
         - testing in incognito mode:
        
        ![image](https://user-images.githubusercontent.com/91590248/213206932-118f41d9-210c-4319-b7ee-ec1ca9eaf39d.png)
        
        - If you close your window and open in a new tab, it asks for permission again
        - In normal and incognito:
            - if you close window and open again, it asks again for permission
        - Maybe I need to add a message when permission is denied
        - If you open in 2 tabs at the same time, you need to give permission twice.
    - Safari
        - Asks for permission automatically
        
        ![image](https://user-images.githubusercontent.com/91590248/213207037-a945673c-a2f8-4d3a-a970-ac5e6ee497de.png)
        
        - Ask immediately again on instant refresh

### Testing deployed site on mobile devices

- My Android phone
    - The built in facebook browser: asks for permission to use camera, but can’t display the actual camera footage
    - Chrome:
        - asks for permission
            - remembers on refresh
        - can show camera, but shows front viewing camera
            - [https://www.npmjs.com/package/react-qr-scanner](https://www.npmjs.com/package/react-qr-scanner)
            
            ![image](https://user-images.githubusercontent.com/91590248/213207152-02611682-9aaa-45b1-88bd-5bf895f0dc65.png)
            
        - doesn’t show certain text:
            - I think this is because of the fact that my phone is in dark mode and I need to explicitly say what colour my text should be.
                - SOLVED: this was exactly the problem
- iOS
    - chrome asks for permission automatically
    - but every refresh it asks again
    - same issue with front facing camera
    
- [https://stackoverflow.com/questions/67739444/facingmode-property-not-working-in-react-qr-scanner-in-react-js](https://stackoverflow.com/questions/67739444/facingmode-property-not-working-in-react-qr-scanner-in-react-js)
    - apparently react-qr-scanner has a bug to use the rear camera
    - i need to use the package modern-react-qr-scanner instead
- The rear camera issue is now fixed, but there is again an issue with SSR:
    - https://github.com/react-qr-reader/react-qr-reader/issues/91
    - the package uses a ‘blob’, which is a web-only feature, so during the server side rendering, when the package is loaded, it gives an error
    - The solution that is given:
        - exclude the component from SSR
        - [https://blog.bitsrc.io/using-non-ssr-friendly-components-with-next-js-916f38e8992c](https://blog.bitsrc.io/using-non-ssr-friendly-components-with-next-js-916f38e8992c)
        - idea: separate the QR scanner in a separate component & make sure component is not included in SSR
            - This seems to work
            
            ![image](https://user-images.githubusercontent.com/91590248/213207274-0fb7c47f-e519-4a24-a8cc-e20b96188103.png)
            
            ![image](https://user-images.githubusercontent.com/91590248/213207351-4bbe45f1-6d89-4f18-803e-f3c6ceaf3182.png)
            

### Some native vs web findings:

- Qr code generation/download seems to happen faster for native app
- No download permissions/file access needed to download final pdf
- On web: the camera permission depend on your browser AND OS
    - chrome: will remember once you allow, even after refresh, but not when you close the window
    - Firefox: gives the option to remember the permission, otherwise it will remember on refresh, not on window close
    - Safari: asks again on every refresh
    - chrome on iOS: asks on every refresh
    - chrome on Android: same as on desktop
- Chrome pdf download on iOS
    - since each pdf gets the same name right now, it overwrites the downloaded file. So maybe, it’s better to add some sort of time stamp to it, so that you could create more than 1 card and download them all.


### Marker-based vs Marker-less AR

- [https://www.aircards.co/blog/markerless-vs-marker-based-ar-with-examples](https://www.aircards.co/blog/markerless-vs-marker-based-ar-with-examples)
    - Augment Reality needs a trigger. There are options for this trigger:
        - Marker-based
            - Uses designated marker to activate AR experience (e.g. QR code, logo, image)
            - Shapes need to be distinctive/recognisable for the camera to identify it in the environment.
            - AR experience is tied to the marker: displays on top of it and moves along with it.
        - Markerless
            - doesn’t use a marker
            - scans the real environment and places digital elements on recognisable feature
                - e.g. flat surface
            - not tied to a marker, but placement is based on geometry of objects.
            - e.g. pokémon go, product placement apps
        - Location-based
            - = GPS-based = Geo-based
            - depends on your physical location
            - used in travel/tourist industries
            - e.g. directional guidance, art installations in a city




## Day 11 - 19/1/23

### First AR experiments (webAR)

1. MindAR

[https://github.com/hiukim/mind-ar-js](https://github.com/hiukim/mind-ar-js)

MindAR: 

- Mentioned on AR js github as a new Open source AR library for the web, specifically for image tracking and face tracking.

| Features | MindAR |
| --- | --- |
| Open source | yes |
| Price | Free |
| First release | 4/10/2021 |
| Last release | 16/12/2022 |
| Github stars | 1.4k |
| Documentation | https://hiukim.github.io/mind-ar-js-doc/ |
| | The documentation doesn’t seem all that big yet, but since this open source project is done by people who really seem to believe in making AR accessible for free on the web, the documentation that is there is very well structured and clear to read.|
| |Not a lot of examples as of now.|
| |Udemy course available: https://www.udemy.com/course/introduction-to-web-ar-development/?referralCode=D2565F4CA6D767F30D61 (€34,99)|
| |No code option for building Face Filters (MindAR Studio : https://studio.mindar.org/)|
| |Platform for creating and publishing Image Tracking AR. (Pictarize: https://pictarize.com/)|
| |Info about picking good tracking images (https://www.mindar.org/how-to-choose-a-good-target-image-for-tracking-in-ar-part-1/)|
| |Tool for compiling your image before hand, to reduce loading time:|
| | https://hiukim.github.io/mind-ar-js-doc/tools/compile/ |
| Community | - fairly limited |
| |- Stackoverflow: https://stackoverflow.com/questions/tagged/mindar?tab=Newest |
|  |    - 6 questions, 2/6 answered|
|  |    - max votes: 1|
|  |   - max views: 518 |
| Dependency on other frameworks | AFRAME |
| Integration in other softwares | three.js, AFRAME, plain html, React: https://github.com/hiukim/mind-ar-js-react |
| AR features | - Image Tracking|
| |- Face Tracking|
| Package size | Image Tracking and Face tracking are independently built, to minimise package size. Three js and AFRAME support are also built independently. |
| Download options | HTML script, npm (depends on three js or AFRAME choice) |
| Language | Javascript |
| Underlying performance | Webgl (GPU) |
| Ease of use | - no code options |
| |- choice between AFRAME or three js|
| |- Pure html is possible|
| |- Based on AFRAME, but no knowledge of AFRAME needed to use it.|
| |React: does not work |
| Target Images | - Pre compile your images to reduce loading time|
|     |- Extract features|
|   | - possible to use multiple target images |
| Pre-required knowledge | Very limited, in some cases some basic html knowledge is enough. Aframe knowledge is not necessary. |

NOTE: The Pictarize platform gives a very easy way to achieve a no code result of image tracking! 

- I tried this out, but it doesn’t seem to show the content on my chosen tracking image yet. Might just need to find a better way of placing the content?
- You can use it for free, but with a water mark and the link you get for your example is not permanent.

Simple code example in plain html:

```markdown
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1" />
<script src="[https://aframe.io/releases/1.3.0/aframe.min.js](https://aframe.io/releases/1.3.0/aframe.min.js)"></script>
<script src="[https://cdn.jsdelivr.net/npm/mind-ar@1.2.0/dist/mindar-image-aframe.prod.js](https://cdn.jsdelivr.net/npm/mind-ar@1.2.0/dist/mindar-image-aframe.prod.js)"></script>
</head>
<body>
<a-scene mindar-image="imageTargetSrc: [https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/card.mind;"](https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/card.mind;%22) color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
<a-assets>
<img id="card" src="[https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/card.png](https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/card.png)" />
<a-asset-item id="avatarModel" src="[https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/softmind/scene.gltf](https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/softmind/scene.gltf)"></a-asset-item>
</a-assets>
 <a-camera position="0 0 0" look-controls="enabled: false"></a-camera>
  <a-entity mindar-image-target="targetIndex: 0">
    <a-plane src="#card" position="0 0 0" height="0.552" width="1" rotation="0 0 0"></a-plane>
    <a-gltf-model rotation="0 0 0 " position="0 0 0.1" scale="0.005 0.005 0.005" src="#avatarModel" animation="property: position; to: 0 0.1 0.1; dur: 1000; easing: easeInOutQuad; loop: true; dir: alternate">
  </a-entity>
</a-scene>
</body>
</html>
```

IDEA: create multiple target images, with bad to good features for image tracking. See how well the image tracking goes in the different frameworks.

Different print quality?

Idea: Clickable download/screenshot button on the AR image.

#### Creating/testing Tracking images

I wanted to see how the choice of tracking image will affect the quality of the image tracking. So, using the image compiler from mindAR ([[compiler](https://github.com/ava-mc/passion-project/wiki/Daily-Log/%5B%3Chttps://hiukim.github.io/mind-ar-js-doc/tools/compile/%3E%5D(%3Chttps://hiukim.github.io/mind-ar-js-doc/tools/compile/%3E))]([https://hiukim.github.io/mind-ar-js-doc/tools/compile/](https://hiukim.github.io/mind-ar-js-doc/tools/compile/))), I wanted to see how the features would be analysed from different versions of an image:

<img width="485" alt="image" src="https://user-images.githubusercontent.com/91590248/213514126-c2ccc9a1-d289-4dea-8d84-ba48abf0b5f2.png">
<img width="485" alt="image" src="https://user-images.githubusercontent.com/91590248/213514173-72762c37-6ec8-40d1-b1ee-6f4aa0f5e018.png">


Seems like the color doesn’t really matter all that much. But, the border around the image makes a big difference. Without it, it doesn’t have any bounding markers.


#### First experiment: MindAR with AFRAME

- Download npm packages
    
    ```markdown
    npm i mind-ar --save
    npm i aframe --save
    ```
    
- Step 1: Static example for react
    - https://github.com/hiukim/mind-ar-js-react
        - Error: ‘self is not defined’
            
            <img width="337" alt="image" src="https://user-images.githubusercontent.com/91590248/213514447-a76f1e9e-aeb4-4e6c-bd00-c40afb0202f4.png">
            
            - Looking for solution:
                - [https://github.com/Splidejs/splide/issues/252](https://github.com/Splidejs/splide/issues/252)
                    - Seems like the issue is that ‘self’ is not available to node, but there is a node-self package
                - [https://www.npmjs.com/package/node-self?activeTab=readme](https://www.npmjs.com/package/node-self?activeTab=readme)
                    - npm i node-self
            - New error:
                - document is not defined.
                - Does this mean it is a hydration issue again?
                    - Let’s try the dynamic loading again
            - The dynamic loading seems to work, now there’s a new issue:
                - 
                
                <img width="430" alt="image" src="https://user-images.githubusercontent.com/91590248/213514546-965f8fb7-b9dd-4683-a28e-60f6ec677503.png">
                
            - The example does not seem up to date with the current version of the library
                - I can’t seem to solve the issue myself and the documentation/community is lacking as of now.
                - Maybe I will try a pure html example lateron.
        - Final try: unistall npm mind-ar package and install the version that was used in the example. (version 1.0.0)
            - It gives the same issue, so this is no help
        - I really tried to look into the structure of the elements that are given, but it seems that there are a lot of behind the scenes issues, that I have no control over. So, for now, I will not look into this library any further.
        
        1. AR.js
        
        Since this is one of the free frameworks I wanted to try, I will start with this one, as I won’t have to worry about any trial period running out of time.
        
        [https://github.com/AR-js-org/AR.js](https://github.com/AR-js-org/AR.js)
        
        AR js: 
        
        - lightweight library for AR on the web
        - Image tracking, Location based AR & Marker tracking
        - 
        
        | Features | AR js |
        | --- | --- |
        | Open source | yes |
        | Price | Free |
        | First release |  |
        | Last release | 29/12/2022 |
        | Github stars | 4.3k on their new github project (https://github.com/AR-js-org/AR.js), 15.7k on their old github project (https://github.com/jeromeetienne/AR.js) |
        | Documentation | - Official documentation: https://ar-js-org.github.io/AR.js-Docs/ |
        ||-github: https://github.com/AR-js-org/AR.js  |
        | Community | - Stackoverflow (https://stackoverflow.com/search?q=AR.js) |
        | |    - 500 questions |
        | |    - max 78 votes |
        | |    - max 39k views |
        |  |- Codesandbox examples (speific react-three-arjs) https://codesandbox.io/examples/package/@artcom/react-three-arjs |
        | Dependency on other frameworks | AFRAME, three js |
        | Integration in other softwares | pure html, React, Vue, Next|
        | |React: wrapper for react, based on react-three-fiber: https://github.com/artcom/react-three-arjs |
        | AR features | - Image Tracking
        | | - Face Tracking |
        | | - Location based|
        | | - Marker tracking |
        | Package size | Different build per option (three js or AFRAME + time of AR tracking) |
        | Download options | npm, cdn |
        | Language | Javascript |
        | Underlying performance | webgl, webrtc |
        | Ease of use |  |
        | Target images | https://github.com/Carnaux/NFT-Marker-Creator/wiki/Creating-good-markers |
        |  | - visual complexity: more features to recognise, gives better result|
        |  | - resolution|
        |  | - physical marker: distance to camera, well-printed colours on paper that opaque, on screens you need to consider the luminosity, resolution of the camera, luminosity of the environment |
        | Pre-required knowledge | Aframe, three js |
        
  
        
        REQUIREMENTS/RESTRICTIONS OF AR.JS ([https://ar-js-org.github.io/AR.js-Docs/](https://ar-js-org.github.io/AR.js-Docs/))
        
        Some requirements and known restrictions are listed below:
        
        - It works on every phone with [webgl](http://caniuse.com/#feat=webgl) and [webrtc](http://caniuse.com/#feat=stream).
        - Marker based tracking is very lightweight, while Image Tracking is more CPU consuming
        - Location-based AR will not work correctly on Firefox, due to the inability to obtain absolute device orientation (compass bearing)
        - On device with multi-cameras, Chrome may have problems on detecting the right one. Please use Firefox if you find that AR.js opens on the wrong camera. There is an open issue for this.
        - To work with Location Based feature, your phone needs to have GPS sensors
        - Please, read carefully any suggestions that AR.js pops-up -as alerts- for Location Based on iOS, as iOS requires user actions to activate geoposition Access to the phone camera or to camera GPS sensors, due to major browsers restrictions, can be done only under https websites.
        
        Experiment with AR.js
        
        - npm install
            
            ```markdown
            npm install @ar-js-org/ar.js
            ```
            
        - wrapper for react:
            - https://github.com/artcom/react-three-arjs
                - `npm i @artcom/react-three-arjs`
                
                (dependency warnings again)
                
                - problem: module not found
                    - Extra packages needed:
                        - [https://codesandbox.io/s/jolly-hodgkin-ssu33?file=/package.json:407-412](https://codesandbox.io/s/jolly-hodgkin-ssu33?file=/package.json:407-412)
                        - @ar-js-org/ar.js
                        - @react-three/fiber
                        - core-js
                        - three
                - Again same error as before: needs to access client only properties → use dynamic wrapper
                - New error:
                    
                    <img width="586" alt="image" src="https://user-images.githubusercontent.com/91590248/213515303-d93d9d42-0e04-4993-8dca-75e30d9e4443.png">
                    
                    → again seems to be an error behind the scenes in the library
                    
                    - Maybe a camera_para.dat file missing, as mentioned on the github
                    - I downloaded the files from the sandbox example
                        - No error anymore, but it doesn’t show anything at the moment…
                - UPDATE: the codesandbox worked on my phone, scanning the screen, but not with my laptop using webcam to scan image on my phone.
                    - So, maybe the problem was with using my phone to show the tracking image.
                    - I will test by deploying to vercel, whether it works with my phone.
                - Problem with z-index of video:
                    - the video with the camera element, doesn’t show on my screen, since there is an automated z-index of -2, which puts the video view behind my body, which has a background color

FIRST BREAKTHROUGH!!

- the react AR js example works on my Android phone on a hosted version on vercel!
    - [https://passion-project-y4sr.vercel.app/](https://passion-project-y4sr.vercel.app/)
- This uses the built in example with the Hiro Marker

<img width="441" alt="image" src="https://user-images.githubusercontent.com/91590248/213515420-08335bef-edcc-4fc1-8542-fe5b0342dd26.png">

NEXT: 

- test with printed out version
- test my own tracking image → how to create the pattern?

Making my own image markers for AR.js?:

- [https://carnaux.github.io/NFT-Marker-Creator/#/](https://carnaux.github.io/NFT-Marker-Creator/#/)
    - results in fset, iset files → fit for Aframe in web, not for my react library wrapper
- [https://jeromeetienne.github.io/AR.js/three.js/examples/marker-training/examples/generator.html](https://jeromeetienne.github.io/AR.js/three.js/examples/marker-training/examples/generator.html)
    - → needs a thick border around it
    - Attempt1:
        - FAILED
            
            <img width="239" alt="image" src="https://user-images.githubusercontent.com/91590248/213515515-d4275ea4-c517-4153-802f-dc1736d2476c.png">
            
    - Attempt2:

<img width="239" alt="image" src="https://user-images.githubusercontent.com/91590248/213515560-0d7b055a-e625-4bf6-ae12-3bc2303c96ce.png">

    - Attempt 3:

<img width="239" alt="image" src="https://user-images.githubusercontent.com/91590248/213515606-b6862eac-7624-46e4-8977-fad1329e99c7.png">


None of these worked, with just replacing the .patt file. So, maybe something else is also needed? Or are the images just not good enough?


MARKER BASED vs NFT (Natural Feature tracking)

- I notice when trying to create my own markers, that there is a difference between marker based and NFT image tracking
    - Marker based is much more restricted
        - you need a very thick border, very limited
    - Nft should allow any type of picture
        - but I haven’t found a way to include it via the react-three-arjs library

CONCLUSION OF TODAY:

This hasn’t been the most encouraging day to say the least. I have not really achieved anything I imagined.

- The first library (mindAR) I tried, did not have any working result in the end.
- Ar js, via the react-three-arjs library was finally working, after a lot of trial and error. But only with the example given.
- I tried making my own markers (.patt files) to replace in the react-three-arjs example, but none of them worked. I also realised here that there is a difference between marker based and nft image tracking. And so far I only had an example for marker based, which is much more limiting in its images that you can choose. For example, needs a big border…
- There were a lot of errors behind the scenes in the libraries itself.
- Doesn’t work with my webcam + marker on phone.
- Works on phone with marker on laptop.
- React support seems very limited.

PLAN:

- Try out the libraries directly in React, without the marker.
- Try out plain html examples, without react.
- Look into A-frame, as all of the examples so far rely on it.




## Day 12 - 20/1/23

Let’s start fresh today.

What I want to do today:

- Try an example with Aframe in React
- Try the examples of yesterday in plain html
- Try to use the nft instead of the marker images

### Trying out the nft image tracking in React

Yesterday, I tried out the AR js library in my React project. This didn’t go as planned, and I only found an example with a marker images, which is very limited in its design options (thick border, …).

So, I want to see if it is possible to go the NFT (Natural Feature Tracking) route. ([https://ar-js-org.github.io/AR.js-Docs/image-tracking/](https://ar-js-org.github.io/AR.js-Docs/image-tracking/)) ([https://github.com/Carnaux/NFT-Marker-Creator/wiki/Creating-good-markers](https://github.com/Carnaux/NFT-Marker-Creator/wiki/Creating-good-markers))

To try this, I will see if I can use the AR.js with Aframe in React.

1. Creating an nft image
    - [https://carnaux.github.io/NFT-Marker-Creator/#/](https://carnaux.github.io/NFT-Marker-Creator/#/)
2. Test 1 of nft in react:
    - Packages
        - @ar-js-org/ar.js
        - aframe
3. Error
    - ‘Assertion failed: console.assert’
    - [https://stackoverflow.com/questions/74465462/ar-js-es6-ar-js-org-ar-js-npm-gives-assertion-failed-console-assert-error](https://stackoverflow.com/questions/74465462/ar-js-es6-ar-js-org-ar-js-npm-gives-assertion-failed-console-assert-error)
4. I have tried many ways to use this example https://github.com/FollowTheDarkside/arjs-image-tracking-sample, but nothing worked for me.

### Going back to the hiro marker example with react-three-arjs

- The built in Hiro example works. However, the image tracking is very inconsistent. And it seems that if they lost the images, you need to ‘retrigger’ finding it again, by for example placing something in from of your camera and then removing it again to see the marker image. So, it feels like it needs an extra push to register the marker again.
- The example with the given Hiro marker worked, but I still haven’t gotten my own custom marker to work with the example.
    
    <img width="428" alt="image" src="https://user-images.githubusercontent.com/91590248/213775670-8df69227-4e5d-4932-bbd7-e57297fd8c8c.png">
    
- Simply replacing the patternUrl with my own url is not enough
- I found this example within an example of react wrapper for aframe
    
    [https://codesandbox.io/s/react-ar-js-forked-q5xd3x?file=/src/App.js:336-487](https://codesandbox.io/s/react-ar-js-forked-q5xd3x?file=/src/App.js:336-487)
    
    ```markdown
    <a-marker-camera
    preset="custom"
    type="pattern"
    url="patterns/mypattern.patt"
    ></a-marker-camera>
    ```
    
    - Replacing ARMarker with this, gives an error:
        
       <img width="330" alt="image" src="https://user-images.githubusercontent.com/91590248/213775777-c160572b-f282-47af-b97b-79650c4135c3.png">
        
    - let’s try the suggested solution by ‘extending’ components
        - [https://docs.pmnd.rs/react-three-fiber/api/objects#using-3rd-party-objects-declaratively](https://docs.pmnd.rs/react-three-fiber/api/objects#using-3rd-party-objects-declaratively)

Note: I found it very annoying that I could only test with my phone if I deploy my code, since the webrtc needs https to run. So, I tried a way to run my [[localhost](http://localhost/)](http://localhost) on https, so I can access it via my IP address on my phone via https.

I followed the steps from [[this medium article](https://medium.com/@greg.farrow1/nextjs-https-for-a-local-dev-server-98bb441eabd7)](https://medium.com/@greg.farrow1/nextjs-https-for-a-local-dev-server-98bb441eabd7) and it worked!

### Aframe basics

- Since so many open source AR libraries seem to based on Aframe, I feel like I need to get more familiar with some of the basics first before I can move further in this project.

Coach meeting

- Maybe try basic vanilla js examples
- Try AR.js without the wrapper
- Maybe Aframe instead AR.JS
- pure html
    - A-frame
- mindar in html
- AR js html
- Aframe (custom markers)
- Aframe vs AR js
- look for basic ar.js tutorial on youtube

### Starting over with MindAR in pure html

[https://hiukim.github.io/mind-ar-js-doc/quick-start/overview](https://hiukim.github.io/mind-ar-js-doc/quick-start/overview)

1. The basic html example works!
2. Using a different gltf model works as well!
3. Trying to pick the model via the query string!
    - First problem: I want to select the model tag via ‘getElementById’, but it isn’t loaded yet when ‘getElementById’ gets called, so we get null.
        - Fix: DOMContentLoaded event on window!
            - [https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event](https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event)
    - Final:
        - Preload all your model assets via the <a-asset> tag from the mindAR library
        - Pick the used model src (linked to one of the assets via id) based on the query string
        
        <img width="656" alt="image" src="https://user-images.githubusercontent.com/91590248/213775832-d87f5c5a-8a4b-4b5b-af82-e0dfef01935c.png">
        
    - Deployment test:
        - I tried deploying the result on filezilla, but when I went to this site, I got the weird error ‘failed to launch’, saying my device isn’t compatible, and to use chrome for Android, but that is exactly what I was using to check it.
            - In the console I read : ‘getGamepad will now require Secure Context’
        - Solution:
            - apparently it automatically went to http instead of https, over https it works fine!
    
    CONCLUSION: FIRST WORKING EXAMPLE!!!!
    




## Day 13 - 21/1/23

### More customisation for pure html MindAR example

1. Using own tracking images
    - The documentation of mindAR provides info about pre-compiling your tracking images, to diminish loading time.
    - https://hiukim.github.io/mind-ar-js-doc/quick-start/compile
    - They even have their own tool to do this: https://hiukim.github.io/mind-ar-js-doc/tools/compile/
        - I tried out 2 images:
            
           
<img width="516" alt="image" src="https://user-images.githubusercontent.com/91590248/213866251-5726cf41-7d61-4251-9207-b35529189a3e.png">

        
        The accuracy for both is quite good.
        
        - Color vs black/white doesn’t matter
        - shape doesn’t matter
        
        - Easy change to custom tracking image:
        
        ```markdown
        <a-scene mindar-image="imageTargetSrc: assets/custom/lego.mind" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
        ```
        
        Only thing I needed to change was the imageTargetSrc to the path to my own compiled images.
        
    - Selecting the tracking images via the query
        - Works again! Very similar to how we did the 3D model selection via query.
    - Tracking multiple images at once? ([https://hiukim.github.io/mind-ar-js-doc/examples/multi-tracks](https://hiukim.github.io/mind-ar-js-doc/examples/multi-tracks)) ([https://hiukim.github.io/mind-ar-js-doc/examples/multi-targets](https://hiukim.github.io/mind-ar-js-doc/examples/multi-targets))
        - I think the previous image selection can be done as well by using the targetIndex. If you compile multiple images at once, it should all be in the same file?
            - This works!
                - If you compile multiple images at once via the image compiler of MindAR, you can witch between which target image is chosen, by using the TargetIndex property.
                    
                    ```html
                    <a-entity id="target" mindar-image-target="targetIndex: 0">
                            <a-plane src="#card" position="0 0 0" height="0.552" width="1" rotation="0 0 0"></a-plane>
                            <a-gltf-model id="avatarModel" rotation="0 0 0 " position="0 0 0.1" scale="0.005 0.005 0.005" src="#avatarModel" animation="property: position; to: 0 0.1 0.1; dur: 1000; easing: easeInOutQuad; loop: true; dir: alternate">
                          </a-entity>
                    ```
                    
        - Also possible to use multiple images at once and show all effects at the same time: via the ‘MaxTrack’ property
            
            ```markdown
            <a-scene mindar-image="imageTargetSrc: [https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/band-example/band.mind](https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/band-example/band.mind); maxTrack: 2" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
            ```
            
2. Adding own text message overlay in 3D.
    - Since I allow for customisation by the user of which text message is shown on the mystery mail, I want to see if there is an easy way to add a textual element, based on your input.
    - I can’t find an example of some sort of text tag on their documentation site directly, but I know it should be possible, since they use it in their no-code pictarize example.
    - Found an example:
        - [https://hiukim.github.io/mind-ar-js-doc/samples/advanced.html](https://hiukim.github.io/mind-ar-js-doc/samples/advanced.html)
        - They use an <a-text> tag
        
        ```markdown
        <a-text value="Portfolio" color="black" align="center" width="2" position="0 0.4 0" text=""></a-text>
        ```
        
        - value is just the text you want to display?
        - I think this is an A-frame element, so let’s look for some more info there.
            - [https://github.com/aframevr/aframe/blob/master/docs/primitives/a-text.md](https://github.com/aframevr/aframe/blob/master/docs/primitives/a-text.md)
                - simple <a-text> tag works!
                - Can we add a background?
                    - On the previous source, I found an example that uses an <a-entity> to set a text linked to a geometry (the colored plane background) and make sure the geometry will fit the text size, so a long text will give a bigger geometry, so that the background fits the plane.
                    
                    ```
                    <a-entity
                           id="text"
                      geometry="primitive: plane; height: auto; width: auto"
                      material="color: blue"
                      position="0.4 .4 0.4"
                      text="width: 1; value: Choose your message; wrapCount: 20; align: center"></a-entity>
                    ```
                    
            - [https://www.npmjs.com/package/aframe-text-geometry-component](https://www.npmjs.com/package/aframe-text-geometry-component)
                - doesn’t work. Might be working with an older version of aframe

3. Adding some UI

- Tracking image preview to guide the user
    - You can customise the UI of the scanning phase
        - [https://hiukim.github.io/mind-ar-js-doc/samples/advanced.html](https://hiukim.github.io/mind-ar-js-doc/samples/advanced.html)
        - [https://hiukim.github.io/mind-ar-js-doc/examples/custom-ui](https://hiukim.github.io/mind-ar-js-doc/examples/custom-ui)
    - How?
        - You basically define an element with id and use that id to reference to in your <a-scene> scanningUI property.
            
            ```html
            <img id="example-image" class="hidden" src="https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.0/examples/image-tracking/assets/card-example/card.png" />
            
                <a-scene id="tracking-image" mindar-image="imageTargetSrc: assets/custom/multi.mind; uiScanning: #example-image" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
            ```
            
        - NOTE: You do need to add a class ‘hidden’ with display set to none, but then mindAR knows what to do with the scanning UI (hides it when he recognises the tracking image and puts your 3D assets on top of it)
            
            ```html
            <style>
                    #example-image {
                        width: 70vw;
                        height: auto;
                        opacity: .5;
                        position: absolute;
                        left: 50vw;
                        top: 50vh;
                        transform: translate(-50%, -50%);
                  }
                  #example-image.hidden {
                    display: none;
                  }
                </style>
            ```
            
1. Adjusting the overlay images
    - I made sure the image that gets overlayed in AR is the image you had chosen as tracking image and keeps its own ratio.
        
        ```
        //using multitracking to select the target through the index
                        const $target = document.getElementById('target'); 
                        $target.setAttribute('mindar-image-target', `targetIndex: ${trackingImage}`);
        
                        const $exampleImage =  document.getElementById('example-image'); 
                        $exampleImage.setAttribute('src', `assets/img/${trackingImages[trackingImage]}.png`);
        
                        const $image = document.getElementById(`image-${trackingImage}`);
                        const ratio = $image.height/$image.width;
                        const $overlayImage =  document.getElementById('overlay-image'); 
                        $overlayImage.setAttribute('src', `#image-${trackingImage}`);
                        $overlayImage.setAttribute('height', `${ratio}`);
        ```
        
    - (Note: I needed to fix some image loading issues, by adding an extra window load event)
2. Result

[https://ava-mc.be/mindar-example/?model=1&image=0&message=this+is+my+message](https://ava-mc.be/mindar-example/?model=1&image=0&message=this+is+my+message)


[mindar-example.mp4](https://user-images.githubusercontent.com/91590248/213866297-952866bc-ee40-499c-a81b-7fd36a35b5a8.mp4)





Things to keep an eye out for

- Which type of images work best?
- How much battery is used.


### Trying mindAR in react again

Since I have a working html example again, it should be possible to put this in react. So, let’s try this again. 

1. create-react-app
    - To try this step-by-step again, I will start by putting my working example in a new create-react-app project, to not have any issues with SSR yet.
    - [https://www.npmjs.com/package/mind-ar](https://www.npmjs.com/package/mind-ar)
        - npm install mind-ar
            - [https://hiukim.github.io/mind-ar-js-doc/installation-v1-1-x](https://hiukim.github.io/mind-ar-js-doc/installation-v1-1-x)
        - trying the first example again
            - I get a lot of warnings, but no errors
            - The camera is strangely cut-off
            - no AR effect happens when scanning the image, but also no errors
        - Test: installing the same version of a-frame as my working example (1.3.0)
            - Result: no difference
        - I really can’t seem to figure it out.
        - There is an example of mindAR in View, maybe I can find some help there.
2. Starting over:
    - Found a working sandbox example!
        - [https://codesandbox.io/s/mind-ar-react-tt9wgq?file=/src/App.js](https://codesandbox.io/s/mind-ar-react-tt9wgq?file=/src/App.js)
        - Download folder and just try to make it work on my computer.
            - It does, so why? Why didn’t my example work…
            - copying the files to my own project, breaks it again?
            - Is it because of the package versions?
                - I broke my project trying to go back to older packages
                - Just changing version of aframe and mind-ar was not enough, so it must be something else. Maybe react version or node version?

SOME FINDINGS SO FAR:

- mindAR is a great library for simple plain html apps
- including it in react is really not easy. There is 1 example of it on the documentation site of mindAR, but this is outdated and does not work with the current version of react/aframe/mindAR.
-




## Day 15 - 23/1/23

### Trying mindAR in old version of React

The only working example I found on codesandbox ([https://codesandbox.io/s/mind-ar-react-tt9wgq](https://codesandbox.io/s/mind-ar-react-tt9wgq)) was made with older versions of the packages. And before I just start working from the existing example in the set up project, I want to try a last time to set up my own react project, with an old react version, and then incorporate the mindAR example I found.

[https://stackoverflow.com/questions/46566830/how-to-use-create-react-app-with-an-older-react-version](https://stackoverflow.com/questions/46566830/how-to-use-create-react-app-with-an-older-react-version) 

I found what might have been the issue with the earlier project I tried to set up myself with older version of react and the other packages. (react-dom instead of react-dom/client)

- No errors so far for the normal react project with older version of react
- Now I want to use the older versions of aframe and mindAR to test the example from before.
    - aframe@1.2.0
    - mindar@1.0.0
        - No errors, but doesn’t show the AR effect yet. Some issue with THREE js:
            - THREE.WebGLRenderer: EXT_texture_filter_anisotropic extension not supported.
            - But this error only shows on mobile.
        - Try again with exactly the same dependencies as in the package.json file of the example
            - No difference
        - Final try: copying package.json and package-lock.json file directly from the codesandbox example
            - Still no AR
        - Adding the yarn.lock file as well (even though I use npm?) and reinstalling node_modules
            - Still nothing!
- Trying to customise the exact code-sandbox example
    - It works, but I do not know why
    - What is the difference?
    - Time to test out the working html example I had before!
    - IT WORKS!
        - I added the querystring logic to pick your message, model and target image, via react-router-dom
        - I added my assets in the public folder
        - I made a component where I could customise the model, text and target image of my AR message, by just passing it through the properties of my AR component.
        - Made sure the ratio of the overlay image is adjusted, based on the image you choose.

### Starting over with AR.js

Just like I did with mindAR, I would like to start over with a simple AR.js example in plain html. So, let’s go back to the documentation of AR.js.

[https://ar-js-org.github.io/AR.js-Docs/image-tracking/](https://ar-js-org.github.io/AR.js-Docs/image-tracking/) 

- NFT = natural feature tracking, gives option to uses full images instead of (Hiro) markers/bar-codes.
- [https://carnaux.github.io/NFT-Marker-Creator/#/](https://carnaux.github.io/NFT-Marker-Creator/#/)
    - link to create NFT markers from your own images
    - restrictions: image needs to be square
    - generates .fset, .fset3, .iset files
- Basic html example from documentation does not work
    - device:error WebXR session support error: Cannot read properties of null (reading 'hasLoaded')
- Codebox examples do also not work for me.

### Trying marker based with AR.js

[https://ar-js-org.github.io/AR.js-Docs/marker-based/](https://ar-js-org.github.io/AR.js-Docs/marker-based/)

The nft image tracking does not seem to work for me, but since I had 1 working example with the hiro marker, I will see if this is still an option in plain html.

- The marker example does work ([https://github.com/AR-js-org/AR.js#-marker-based-example](https://github.com/AR-js-org/AR.js#-marker-based-example)) with the preset hiro marker and my own gltf model.
- Does it work this time with my own marker?
    - Let’s try with my own custom markers. I used the AR.js [marker generator](https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/generator.html) for this, from the documentation. 
    
    <img width="672" alt="image" src="https://user-images.githubusercontent.com/91590248/214064021-58972f62-5eb5-46a4-9dd3-d73b1d68e1b0.png">
    
    - I made multiple markers to test out. These ones did not work:

<img width="716" alt="image" src="https://user-images.githubusercontent.com/91590248/214064206-cb0e217a-338d-4775-8a1f-c689810652d4.png">


These ones worked:

<img width="772" alt="image" src="https://user-images.githubusercontent.com/91590248/214064251-b546fc54-a0ca-4a1f-9bab-d3ca7ae61762.png">

It seems the thickness of the border plays the biggest role in whether the marker is recognised or not. It’s about .5 thickness ratio.

<img width="705" alt="image" src="https://user-images.githubusercontent.com/91590248/214064310-98b532f2-7a6f-4469-8155-31031c95c948.png">

But, the contrast also seems to matter. These markers did not work, despite the .5 border ratio:

<img width="643" alt="image" src="https://user-images.githubusercontent.com/91590248/214064441-7caf81fb-88b8-4c93-9a91-a1770e72d6c8.png">


NOTE: I did notice a small syntax difference in AR.js vs mindAR: the default rotation settings differ with 90 degrees. I had to rotate my model and text 90 degrees to get the parallel front-view that was default in mindAR.



## Day 16 - 24/1/23

### Trying the marker tracking with AR.js in react

As I got the plain html version to work with the marker tracking, I want to try again to get it to work in react (and Next.js).

1. Separate create-react-app test
    
    First I will try to get the AR.js example I made in html into a new, separate create-react-app file and then I will try to implement it in my existing Next.js app.
    
    - Trying by myself
        - Import npm package
            - `npm install @ar-js-org/ar.js`
        - Also need aframe package
            
            ```markdown
            npm install aframe
            ```
            
        - Using the html example from before.
            - Error:
                
                <img width="1150" alt="image" src="https://user-images.githubusercontent.com/91590248/214324007-ff5e7a1d-18f6-4f13-8faf-28017fc13f7a.png">
                
                - I tried using different versions of packages, based on the small sample of examples I found, but the problem seems to be with the package itself, as the error occurs, even before using any of the components yet in my app. It gives an error just at the import statement itself…
    
    - Looking for some AR.js examples
        - I needed to click through an issue mentioned on the AR.js github Readme and there click through again to find this github with some react examples with AR.js ( https://github.com/kalwalt/react-AR-experiments/)
            - [https://github.com/kalwalt/react-AR-experiments/blob/master/react-arjs-example/src/ARjsComp.js](https://github.com/kalwalt/react-AR-experiments/blob/master/react-arjs-example/src/ARjsComp.js)
                - they use an extra package ‘aframe-react’ to wrap the aframe components in.
                - [https://www.npmjs.com/package/aframe-react](https://www.npmjs.com/package/aframe-react)
                - Trying to use their version of arjs:
                    - "arjs": "[https://github.com/AR-js-org/AR.js.git#595a5c1c7020d3dd46f7082f63b5b7cca6d376e3](https://github.com/AR-js-org/AR.js.git#595a5c1c7020d3dd46f7082f63b5b7cca6d376e3)"
                    - Still an error:
                        
                        <img width="409" alt="image" src="https://user-images.githubusercontent.com/91590248/214324155-e0c3044a-a7f5-4764-a1d6-e465e8fd1e88.png">
                        
            - NOTE: you need to put all your assets in your public folder
    
2. Going back to the react wrapper I found previously

Since working out my html AR.js example, I noticed that the custom markers need to be constructed in the right way in order for them to work. So, I thought it would be a good idea to go back to one of the first examples I tried with the react wrapper package for Ar.js (https://github.com/artcom/react-three-arjs), with a custom marker that I knew worked with my plain html example.

And… It worked!

But now, I need to see if I can still easily add the custom text and models, like from my example.

- Adding gltf models
    - I tried to add gltf models from the aframe package, but since the wrapper is based on three js, I get the following error:
        
        <img width="671" alt="image" src="https://user-images.githubusercontent.com/91590248/214324274-7317d81a-49fa-4a70-8cc3-242d98981eba.png">
        
        - Since I am now using a react wrapper for ar.js that works with the THREE js version of ar.js, I need to find the alternative in THREE js:
            - How can I add a gltf model via three js?
                - I looked into loading a model via react-three-fiber, as this library is based on it. I found this link: [https://docs.pmnd.rs/react-three-fiber/tutorials/loading-models](https://docs.pmnd.rs/react-three-fiber/tutorials/loading-models)
                    - This seems to work:
                        
                        ```markdown
                        const gltf = useLoader(GLTFLoader, "assets/models/Buggy0.gltf");
                        ...
                        <primitive object={gltf.scene}  />
                        ```
                        
                    - Now I just need to scale and position it a bit
                        
                        ```
                        <primitive
                                  object={gltf.scene}
                                  rotation={[-90, 0, 0]}
                                  position={[-0.2, 0, 0.1]}
                                  scale={[0.005, 0.005, 0.005]}
                                />
                        ```
                        
                    - The animation is also not there yet
                        - https://github.com/pmndrs/react-three-fiber/issues/195
                            - This is when your animation is built into your model
                        - Can I make the animation myself in THREE js, like I had before in aframe? (animating the position
                            - [https://threejs.org/docs/#manual/en/introduction/Animation-system](https://threejs.org/docs/#manual/en/introduction/Animation-system)
                            - It should be possible, but requires some THREE js background
- Adding a text element
    - 3D text:
        - [https://www.tutorialspoint.com/creating-3d-text-using-react-three-fiber](https://www.tutorialspoint.com/creating-3d-text-using-react-three-fiber)
        - We need to extend:
            - [https://stackoverflow.com/questions/71105484/react-three-fiber-creating-3d-text](https://stackoverflow.com/questions/71105484/react-three-fiber-creating-3d-text)
            
            ```
            import { extend } from "@react-three/fiber";
            import { TextGeometry } from "three/examples/jsm/geometries/TextGeometry";
            ```
            
        - I need a font
            - [https://en.threejs-university.com/2021/08/04/creating-text-with-three-js-json-fonts/](https://en.threejs-university.com/2021/08/04/creating-text-with-three-js-json-fonts/)
            - [https://threejs.org/docs/#examples/en/geometries/TextGeometry](https://threejs.org/docs/#examples/en/geometries/TextGeometry)
- Customising via query
    - I made sure that this version of the web-app with marker tracking via ar.js via the react-three-arjs wrapper is done. So, you can choose a tracking image, your message text and choose a 3D model.
    - The result can be found here:
        
        [https://passion-project-y4sr.vercel.app/](https://passion-project-y4sr.vercel.app/)
        

COACH MEETING 

- Don’t loose too much time with AR.js anymore.
- Blog is good. In the end, make a summary blogpost with all your conclusions, but you can reference to your more detailed blogposts, demos, more background.
- Don’t loose sight of your research question.
    - You can mention the change in marker vs nft
    - Try to do native option as soon as possible
- Make a planning for the coming days: you need to have enough time for your conclusion and presentation.
    - For presentation: go through your process step by step, mention most important findings, conclusions in short. (15min + 5min Q&A)
    - showcase video: Apparently there is also a showcase video. This is not a walkthrough, but more of a promo video.
- Most important thing in the end: a nice blog with a summary of my findings, maybe post on medium
- Focus on native vs web.
- Next meeting: Thursday
- Last meeting: very quick on Wednesday to go over presentation.


## Day 17 - 25/1/23

### Experimenting with native AR in React Native

There are 2 important SDK’s for AR in native context:

- ARKit for iOS
    - [https://developer.apple.com/augmented-reality/arkit/](https://developer.apple.com/augmented-reality/arkit/)
    - Documentation:
        - [https://developer.apple.com/documentation/arkit/](https://developer.apple.com/documentation/arkit/)
    - Problem: I don’t have an iOS device to test with, and a simulator does not have camera access.
    - Device limitations:
        - ARKit requires iOS 11.0 or later and an iOS device with an A9 or later processor
        - you need to configure iOS privacy controls so the user can permit camera access for your app.
        
<img width="632" alt="image" src="https://user-images.githubusercontent.com/91590248/214701468-2e756716-9246-4adf-ae3b-f2291a8d098c.png">

        
        - Consent & privacy:
            - ARKit automatically asks the user for permission for camera usage the first time your app runs an AR session.
            - You need to display a message of why you are using the camera.
            - For face tracking specifically: you need to specify what their face data will be used for.
            - 

- ARCore for Android
    - [https://developers.google.com/ar](https://developers.google.com/ar)
        - Devices:
            - [https://developers.google.com/ar/devices](https://developers.google.com/ar/devices)
                - the device must be running Android 7.0 or newer
                - They provide a list with all the supported devices. My own Android is not on the list. They do mention that simulators can run it, only with the rear camera.
                - It also even depends where you are from. For example, the Androids in China are different.
                
                
<img width="950" alt="image" src="https://user-images.githubusercontent.com/91590248/214701774-eaa14f1b-347c-4588-be02-733f8000c1a8.png">

                
                - Some services are available for iOS devices (Only Cloud anchors and Augmented Faces)
                    - The devices need to be ARKit compatible with iOS 11.0 or later
        - 

### Viro for React Native

I found this library to work with React Native. However, I am using Expo to build my React Native project, and apparently there are some limitations:

- [https://stackoverflow.com/questions/67476226/is-there-a-ar-library-that-is-available-to-use-with-expo-and-react-native](https://stackoverflow.com/questions/67476226/is-there-a-ar-library-that-is-available-to-use-with-expo-and-react-native)

Something weird: when looking at article that reference to Viro React, the links do not work anymore. The main website of viromedia, is not being used anymore…

START FROM SCRATCH

- [https://arvrjourney.com/augmented-reality-with-react-native-15219f36e3f2](https://arvrjourney.com/augmented-reality-with-react-native-15219f36e3f2)
    1. Need the following:
        - Home Brew
        - Node
        - Watchman
        - React Native CLI
        - Viro React CLI
    2. Create Viro project
        - react-viro init myFirstARApp → Name of app needs to be alphanumeric apparently
    3. Issues:
        - Viro Media App:
            - When trying out one of the built in project of the Viro Media app, I get the message that my device isn’t compatible, so I will not be able to use it to test out the AR. I will need a simulator for Android
        - I don’t get a ngrok url, that is needed tot test my app.
            - https://github.com/viromedia/viro/issues/432
                - They suggest just closing session and trying again: this does not work
                - They suggest to check the ngrok status → it stays on ‘reconnecting - x509: certificate signed by unknown authority’
                    - [https://aps.autodesk.com/blog/how-fix-ngrok-reconnecting-x509-certificate-signed-unknown-authority](https://aps.autodesk.com/blog/how-fix-ngrok-reconnecting-x509-certificate-signed-unknown-authority)
                - It changed to ‘ reconnecting - resolved [[tunnel.us.ngrok.com](http://tunnel.us.ngrok.com/)](http://tunnel.us.ngrok.com/) has no records’
                    - https://github.com/inconshreveable/ngrok/issues/611
                        - They think it might be linked to region: -region=eu
                - It seems that there is a firewall blocking ngrok

First I will make sure I can at least test it:

### Setting up a Virtual Android Device

[https://reactnative.dev/docs/0.68/environment-setup](https://reactnative.dev/docs/0.68/environment-setup) 

1. Install Android Studio
    
    Already a problem: The Android Virtual Device is unavailable
    
    
<img width="693" alt="image" src="https://user-images.githubusercontent.com/91590248/214701883-c80991ca-ae3c-4098-bece-acf99c5caf50.png">
    
    Trying this solution: [https://github.com/flutter/flutter/issues/118502#issuecomment-1383215722](https://github.com/flutter/flutter/issues/118502#issuecomment-1383215722) 
    
    - Still unavailable
    
    [https://www.reddit.com/r/AndroidStudio/comments/108axki/in_android_studio_setup_wizard_it_says_android/](https://www.reddit.com/r/AndroidStudio/comments/108axki/in_android_studio_setup_wizard_it_says_android/) 
    
    - Trying to just continue and see if I can install it later
        
        !
<img width="693" alt="image" src="https://user-images.githubusercontent.com/91590248/214701938-048a6fff-6281-483e-97fa-c9f3631f9703.png">

        
    - Seems like the Android Emulator is installed, so let’s see if I can continue
2. Install the right SDK Tools and Platforms
3. Open your android folder in your React Native folder
4. Create a new Android Device
    - Pick a phone that should support ARCore
5. Try to run the viro app I created on the Digital Android Device
    - Immediately get an error:
        
        
<img width="677" alt="image" src="https://user-images.githubusercontent.com/91590248/214702028-3d58b870-3707-4daa-b56b-0204606f254a.png">
        

- trying again: First start the app in my terminal and then run it again in the Android Studio

### Starting from scratch with ViroReact

Some weird things I already notice: the documentation page that articles often link to, is no longer in use. 

- [https://alexandermgabriel.medium.com/developing-with-the-mysterious-viroreact-b977de3b5451](https://alexandermgabriel.medium.com/developing-with-the-mysterious-viroreact-b977de3b5451)
    - Someone else described the process of using ViroReact and it does not seem that promising
- https://github.com/ViroCommunity/viro
    - On the Github of Viro, we find some more info. Hopefully, I can easily set up their starting project.
    - There is a starter kit project.
    - Finally found the new documentation!
        - [https://viro-community.readme.io/docs/overview](https://viro-community.readme.io/docs/overview)
        - Quick Start guide for Mac:
            - [https://viro-community.readme.io/docs/quick-start-maclinux](https://viro-community.readme.io/docs/quick-start-maclinux)
            - 

### Trying the Quick Start Guide

I finally found the quickstart guide I was looking for. Let’s try it out!

[https://viro-community.readme.io/docs/quick-start-maclinux](https://viro-community.readme.io/docs/quick-start-maclinux)

1. Homebrew, Node, Watchman
2. React native cli, react viro cli
3. The same step as before, asking to use the Viro Media App, but I don’t have that type of device. So, I want to use my Digital Android Device.
    - I get an error again:
        
        ‘Could not compile settings file '/Users/avamc/OneDrive - Hogeschool West-Vlaanderen/personal-passion-project/ViroSample/android/settings.gradle’
        
        [https://stackoverflow.com/questions/58293436/could-not-compile-settings-gradle-react-native](https://stackoverflow.com/questions/58293436/could-not-compile-settings-gradle-react-native)
        
        - They say it might be because of multiple versions of JDK (Java Development Kit)
        - But I checked and there is only 1 version: jdk-13.jdk

UPDATE: [https://viro-community.readme.io/docs/set-up-android-studio-with-viroreact](https://viro-community.readme.io/docs/set-up-android-studio-with-viroreact) 

According to the documentation, it is not currently possible to use an Android Emulator with Viro React

### Testing Digital Android Device with my previous expo react native example

Let’s see if there is still an issue here.

- It seems to be working. I needed to open Android Studio manually for it to work. It downloaded the Expo Go app on the virtual device. But it is running very slowly. My computer can’t really handle it…

### Trying again with a supported Android Device

The Digital Android Device route seemed to be too heavy for my computer. Luckily, I was able to borrow a phone from a friend, that is on the list of ARCore supported devices (OnePlus 6T). 

But the device has not been used in a while, so I will need to wait until the battery has loaded enough.

### Viro React with a supported device

Let’s try to continue with the Viro React Example now that I have an Android Device that should support ARCore.

- Download the Viro Media App
- Now I do get a ngrok link, but I get an error on my Android device when trying to open it in the Viro Media App
    - I am guessing it has to do with the restrictions of eduroam
        - I tried with my hotspot, still the same issue
    - Error in log references to this issue:
        - [https://github.com/facebook/react-native/issues/4968](https://github.com/facebook/react-native/issues/4968)
        - It suggests this:
            
            To resolve try the following:
            
            1. Clear watchman watches: `watchman watch-del-all`.
            2. Delete the `node_modules` folder: `rm -rf node_modules && npm install`.
            3. Reset Metro Bundler cache: `rm -rf /tmp/metro-bundler-cache-*` or `npm start -- --reset-cache`.
            4. Remove haste cache: `rm -rf /tmp/haste-map-react-native-packager-*`.
        - couldn’t remove the cache…
        - Looking up the issue specifically with this package: ‘react/jsx-runtime’
            - [https://stackoverflow.com/questions/70485451/unable-to-resolve-module-react-jsx-runtime](https://stackoverflow.com/questions/70485451/unable-to-resolve-module-react-jsx-runtime)
            - They suggest updating React version to the latest version
            - This seemed to have solved the issue!

### Customizing the Viro React Starter kit project

Now that we finally get a working example with Viro React, let’s try to create our own AR functionalities with it!

[https://viro-community.readme.io/docs/tutorial-ar](https://viro-community.readme.io/docs/tutorial-ar) 

[https://viro-community.readme.io/docs/image-recognition](https://viro-community.readme.io/docs/image-recognition) 

- According to them, you can use any png or jpg for your image recognition
- [https://viro-community.readme.io/docs/viroartrackingtargets](https://viro-community.readme.io/docs/viroartrackingtargets)
- What I noticed when looking at the App.js file: they are using the class component structure… This is not what I am used to. Will I be able to easily modify it? Maybe it is a better idea to start with a project from myself and then add Viro to it afterwards, so I can use the function component structure
- 

### Trying to incorporate Viro in an existing React Native (Expo) project

I found an interesting link: maybe expo is still an option:

[https://viro-community.readme.io/docs/integrating-with-expo](https://viro-community.readme.io/docs/integrating-with-expo) 

1. Copy my react native demo app
2. Install viro package
    
    npm install --save @viro-community/react-viro 
    
    → needed —legacy-peer-deps again
    
3. Add plugins section to app.json:
    
    "plugins": ["@viro-community/react-viro"] 
    
    Specifically for AR on Android:
    
    ```json
    "plugins": [
          [
            "@viro-community/react-viro",
            {
              "androidXrMode": "AR"
            }
          ]
        ]
    ```
    
4. Configure Android AppManifest.xml
    - Pre-build the android folder
    - Change the manifest file
5. To test: need Android studio to connect with a hardware device to automatically run my expo app on android
    - [https://developer.android.com/studio/run/device#developer-device-options](https://developer.android.com/studio/run/device#developer-device-options)
6. Try to run android build → gradle error
    - Do I still need some more settings?
        - [https://github.com/ViroCommunity/viro/blob/main/readmes/INSTALL_ANDROID.md#for-vr](https://github.com/ViroCommunity/viro/blob/main/readmes/INSTALL_ANDROID.md#for-vr)
        - After checking, everything should be okay
    - Looking up the error:
        - [https://stackoverflow.com/questions/58952564/error-unable-to-determine-the-current-character-it-is-not-a-string-number-ar](https://stackoverflow.com/questions/58952564/error-unable-to-determine-the-current-character-it-is-not-a-string-number-ar)
        - Trying to delete node_modules and npm install again
        - It’s taking a while, but it seems to be doing something at least…
            - Nope still an error:
                - but a different one at least
                - 

### Trying again

- I see now that I apparently read over an important step on an expo link:
    - [https://docs.expo.dev/workflow/customizing/](https://docs.expo.dev/workflow/customizing/)
    - We need to use development builds
        - npm install -g eas-cli
        - npx expo install expo-dev-client
        - Create and install EAS builds
            - eas build
                - Need Expo account
                - Select a platform: I will choose Android
                - I’m waiting in the ‘Free Tier Queue’, which takes longer than the premium one…
                - build failed…
                - It happened at the install dependencies point
                
               
<img width="572" alt="image" src="https://user-images.githubusercontent.com/91590248/214702153-78c47dd4-d3db-4444-a1eb-f65bcb74f966.png">


                
                - My guess: the dependencies of the packages → can I do the build with the ‘—legacy-peer-deps’
                    - https://github.com/expo/eas-cli/issues/1545
                    - Same people with this issue. I’m trying this suggestion:
                        - You can add `.npmrc`with `legacy-peer-deps=true`
                        - It already brings the build process further than it was before.
                        - It is taking a really long time
                        - A really long time….
                        - Is that a good sign?
                - Need to build again in the .apk format!!!!
                    - So, let’s wait for this again…
                    - It finally built, and I could finally install it on Android. But, there is an error:
                        - [https://stackoverflow.com/questions/50530889/gradle-sync-failed-cause-compilesdkversion-is-not-specified](https://stackoverflow.com/questions/50530889/gradle-sync-failed-cause-compilesdkversion-is-not-specified)

### Revisiting the ViroSample project

I got stuck trying to get ViroReact working in my existing expo project. So, I decided to go back to the ViroSample project and see where I would end up.

The project is written in a class component structure. However, to kind of circumvent this, I made my own AR component, and rendered that one inside their main component. 

The image tracking is starting to work. And I even noticed that the images you can use as targets, can be just from a png or jpg, which gives the added option of having the user upload their own target image for tracking purposes. No pre-compiling is needed.

GLTF is not possible, converting to GLB for 3D models, works.

A positive note: when image is partly out of frame, the things you put on the image are still being shown, the tracking continues.

Configuring the text, was too difficult for what it was.

I added some customisation for my message in the Viro project. It took a while, but this was partly because of the class component structure I was not used to, the ViroSceneNAvigator object which was new to me, and just some React Native specifics, that differed a bit from Expo.

### The result of today:

[Viro-React-Experiment.mp4](https://user-images.githubusercontent.com/91590248/214702690-0f2e56b4-3a33-43a5-8188-b0be74ded9d9.mp4)

When I compare it to my previous webAR results, I do find that the tracking goes more smoothly and I noticed that the AR effects 'stay in place' even when the tracking image is only partly in view, or not in view of the camera at all. If the image is not in view yet, but the AR effects would in reality still be visible, due to their size, you would still see this. This provides a more immersive feeling of the AR.


[comparison-arjs-markers.mp4](https://user-images.githubusercontent.com/91590248/214705277-77c5f420-5ea2-4b90-bf94-ccca5ea41b14.mp4)

If you look at the tracking here, it is rather instant as well, put the AR effect disappear once the markers are half out of view.

[comparison-mindAR.mp4](https://user-images.githubusercontent.com/91590248/214705492-6e8a59b0-d4ab-4233-9fcb-5ce7f1afd348.mp4)

Looking back at mindAR, I feel like the tracking is still happening when the image is partly in view, but due to the lagging, it does not look smooth. All effects are also lost when the image is completely out of view.




### Experience of today: native AR

Today was a frustrating day to say the least. And I want to say the following about my first experience with native AR

- Developer experience:
    
    The overall experience as a developer working on a native AR application is a lot more restrictive. One of the biggest things I noticed, was the limitations for testing. Native AR is very dependent on your type of device, and sadly, the Android device I own for example, is not fit for ARCore. I tried setting up an Android Emulator. This in itself was a rather complicated task. Furthermore, the Viro React project I wanted to run, could not even work with an Emulator, which was mentioned in their documentation.
    
    iOS emulator does not allow for camera usage, so iOS testing without a device is also out of the question for me.
    
    Eventually, I managed to get my hands on an Android Device that does support ARCore. 
    
- Viro React specifics
    - Once I finally had a supported Android Device, I was able to run the starting Viro React project via their Viro Media App. This has a built in VR and AR project. However, when I wanted to start customising it, the project structure is very overwhelming and it was written in the class component structure of React, which I am not experienced with.
    - I found in the documentation that it should be possible to add Viro React to an existing Expo project. I am still in the process of figuring it out, but in general, it required a lot of extra steps. It also requires you to make development builds, outside of the expo set-up. This takes a long time to just be able to test it out on your device.
    - Finally got some results starting from the Initial project from viro react
        
        What I noticed is that for the first time, no pre-processing of the image targets is needed. You can just use a png or jpg to use as image tracker.
        
    - Tracking continues out of frame!
        - This is nice when you are still in close proximity to your image, but can behave weirdly, continuing to show the assets, even though the target image is nowhere to be seen anymore.
    - 
        
        

Category: Development process

- test-ability → for native very difficult
- for web: very easy


## Day 18 - 26/1/23

## Trying to get Viro React working in a new expo project

There is immediately a dependency tree conflict when installing Viro React in a new expo project.

- I will use an older version of react-native, to match the version in viro-react.
- I also needed to put a lower version of react
- Now the viro react package can install without dependency issues
- Now I do get a warning of expo that it might not work anymore, and indeed, the app is not viewable anymore in my Expo Go app.
- So, let’s go back
- Install viro with —legacy-peer-deps
- Now let’s try to go to a development build of expo again, like mentioned in the docs of viro
    - via eas
    - Download the .apk file on android phone to see if it works.
    - Same error as yesterday: ‘couldn’t find DSO to load: [libhermes.so](http://libhermes.so/)’
    - Tried adding hermes as engine:
        - [https://github.com/expo/expo/issues/18275](https://github.com/expo/expo/issues/18275)
        - [https://docs.expo.dev/guides/using-hermes/](https://docs.expo.dev/guides/using-hermes/)
        - Let’s try ‘eas update’ after adding
        - Let’s try building again?
        - Still doesn’t work and I am too unexperienced with app development to figure it out
    

### Overview of Viro React

Wrote this out on the Project Overview page.

- Less options for type of 3D model (only .obj & .glb)

### Some native AR research

I just wanted to see if I could find some explanations of why it might be a better AR performance on native:

[https://www.agora.io/en/blog/comparing-web-ar-vs-native-ar/](https://www.agora.io/en/blog/comparing-web-ar-vs-native-ar/) 

→ why it is probably smoother: native has access an ‘AR camera’ → it handles the augmentation on the Operating System level, while web renders it on top of OS, so you have some computational lag

→ for apps you can beforehand limit who can install it → if device isn’t compatible, you can make sure they can’t download it, while with web you need to ‘disappoint’ them

→ native is optimised with the OS

basic testing app was +- 200MB to download…

[https://www.framepush.com/2021/09/native-ar-versus-web-ar-which-is-for-me/](https://www.framepush.com/2021/09/native-ar-versus-web-ar-which-is-for-me/)

- native runs on CPU
- has access to all GPU
- specific hardware functionalities from specific platforms

[https://www.softwaretestinghelp.com/webar-vs-native-ar/](https://www.softwaretestinghelp.com/webar-vs-native-ar/)

- Game engines (like Unity and Unreal) play big part in native AR
- Unity: C#
- 

### Trying Unity tutorial?

Since I have some time and space left, I want to try out an example in Unity. Since in most articles about AR development, it is mentioned that it started with the 3D game engines, like for example Unity. There seem to be 2 big players, Vuforia and AR Foundation. 

- [https://www.codingninjas.com/codestudio/library/arcore-vs-arkit-vs-vuforia-vs-ar-foundation#:~:text=When it comes to Vuforia,necessary tools for industrial needs](https://www.codingninjas.com/codestudio/library/arcore-vs-arkit-vs-vuforia-vs-ar-foundation#:~:text=When%20it%20comes%20to%20Vuforia,necessary%20tools%20for%20industrial%20needs).
    - Vuforia Engine = Software development Kit for making AR apps.
        - Even works on some phone that do not support ARCore or ARKit, when it is not supported, it uses its own platform → would my phone work?
        - core capabilities: object and image tracking
        - 
    - AR Foundation = cross platform framework to write AR functions once, and then construct them for iOS and Android with additional changes
        - More of an interface to use, no AR functionality within itself
    - 

Tutorial on youtube by Playful Technology

[https://www.youtube.com/watch?v=gpaq5bAjya8](https://www.youtube.com/watch?v=gpaq5bAjya8) 

- Tutorial for ARFoundation
- Self contained
- Not dependent on Vuforia (3rd party) anymore
- using native AR functionality provided by manufacturor
- The tutorial works with the 2022 version of unity, so I will install 2022 version of Unity
    - For Android: include Android build support
    - Downloading takes a while and a lot of storage
- Create a new AR core project
    - Can’t open it
    - Maybe it’s because of the Unity Hub version, there’s a new version available.
    - Let’s try again and hope it works…
    - Nope…
    
    
<img width="683" alt="image" src="https://user-images.githubusercontent.com/91590248/214914989-14b5f2aa-a9f8-4b6e-a5b9-fea792d31cac.png">

    
    - People with the same issue:
        - [https://forum.unity.com/threads/fail-to-open-project-from-unity-hub.812067/](https://forum.unity.com/threads/fail-to-open-project-from-unity-hub.812067/)
- I will just try again. I signed into Unity now, maybe that was the problem…
    - It’s doing something more already
    - It opens!
- Check and modify settings
    - Edit > Project Settings
        - XR-Plugin management
            - In our case: targetting Android build
- Apparently I made the new project with the 2020 version, where I could not select Android
    - Try to convert to 2022 version… Maybe that was the issue before… Hopefully not…
- It doesn’t work with converting, stays in 2020 version. So let’s try… again…

- Let’s try with the 2020 version… And add the Android Build options…
    - Let’s see where we get with this version
    - Project Settings:
        - Android: ArCore
        - Initialise on startup
    
   <img width="699" alt="image" src="https://user-images.githubusercontent.com/91590248/214915216-4ae00eee-8437-4472-92b9-276aff2d9092.png">
    
    - ARCore specific:
        - Require → when an app relies on AR, set it to required, if it is just an optional/additional part → optional
            
            <img width="639" alt="image" src="https://user-images.githubusercontent.com/91590248/214915486-4303d2c2-5735-47aa-847a-e52dc6a6eb54.png">
            

- Player settings:
    - company name
    - app name
    - icons
    - Graphics:
        - remove OpenGLS2 → not supported in the future
    - Minimum API Level 24
        - Needed for ARCore
    - Scripting backend: IL2CPP
    - 64 bit build:
        - ARMv7 and ARM64 (Required for Google Play)
- Check packages
    - Window > Package manager
- Unity crashed….
- Trying again
    - Update packages to most current version
- 

It seems like it will take longer than I thought, so I will leave it for tomorrow. 

### Small note

Every time I search something about AR, even in native context, the first thing I see is an advertised Link for 8th wall, so I do still want to try it out and see what all the fuss is about…

### Taking a quick look at 8th wall

- [https://www.8thwall.com/](https://www.8thwall.com/)
- Starting a free trial
    - I do need to add my card info…
- [https://www.8thwall.com/docs/](https://www.8thwall.com/docs/)
    
    “8th Wall enables developers to create, collaborate and publish WebAR experiences that run directly in a web browser.”
    
    - Javascript + WebGL
    - Simultaneous Localization and Mapping (SLAM) engine, hyper-optimized for real-time Web AR on browsers
    - World Tracking, Image Targets, and Face Effects
    - 8th Wall Cloud Editor
    - Built in hosting
    - Can be integrated in
        - Three js
        - Aframe
        - PlayCanvas
        - Babylon js
    - Requirements:
        - **WebGL** (canvas.getContext('webgl') || canvas.getContext('webgl2'))
        - **getUserMedia** (navigator.mediaDevices.getUserMedia)
        - **deviceorientation** (window.DeviceOrientationEvent - only needed if SLAM is enabled)
        - **Web-Assembly/WASM** (window.WebAssembly)
        - https → for camera access
    - 
    
    
         <img width="1071" alt="image" src="https://user-images.githubusercontent.com/91590248/214915602-eeac3a87-2802-4cca-a0db-99110f8c9852.png">

    

[https://www.8thwall.com/docs/web/#quick-start-guide](https://www.8thwall.com/docs/web/#quick-start-guide)

- Creating a work space
- Activate public profile
<img width="818" alt="image" src="https://user-images.githubusercontent.com/91590248/214915739-94d59276-17b4-40db-84f3-7f22bab8e68e.png">

- start a new project
    - Unlimited Demo projects possible
    - commercial: need commercial license
    - I will try the image target museum 8th wall template

<img width="997" alt="image" src="https://user-images.githubusercontent.com/91590248/214915894-7a2bc1eb-56e5-4e74-8491-7ea4fde26218.png">

        - clone the project
        - Runs in a built in editor on 8th wall site (Cloud Editor)
        - I have the feeling there is not enough storage on my laptop to run the example…
- Can I incorporate 8th wall in an existing project?
    - There is a React option: [https://www.8thwall.com/8thwall/react-app](https://www.8thwall.com/8thwall/react-app)
    - But I feel like everything is in their own contained platform
    - 
- Github page with examples:
    
    [https://github.com/8thwall/web](https://github.com/8thwall/web)
    
- Documentation:
    - very extensive
    - a lot of templates and examples
    - Own Cloud Editor
    - Their own youtube video tutorials
    - Very clear starting guide
    - 
- 

Idea → Add devices range category to my current tables


## Day 19 - 27/1/23

### Unity Tutorial

- Already in the setup:
    - Light
    - AR origin
        - To map real world objects and virtual objects in the scene together
        - other scripts:
            - Plane manager, anchor manager, Raycast manager, anchor creator
            - plane manager: detects horizontal or vertical surfaces → for marker less AR
            - Raycast: determine intersection of those planes at certain distance
            - Anchor: physical point in space tracked by app
    - AR session
        - script: manages overall lifecycle of AR application
            - Needs to be attached to every object in your AR app
            - 
- For our app, we don’t need the plane, raycast, anchor, so we remove them. Only AR Session script.
- Add new component:
    - AR Tracked image manager:
        - Needs library of images to track
        - Create in assets
            
            <img width="641" alt="image" src="https://user-images.githubusercontent.com/91590248/215142965-d366d1b1-83b7-41f5-b535-b1c9043b628d.png">
            
        - Add images to it (just jpg, png…)
        - You can specify the size to look for in the real world, will make detection a bit better
        - Drag image library to AR Image Tracker Manager
        - Can add multiple images
- Add script to add something when image is tracked
    - Add component (in AR Session Origin)
        - New script: PlaceTrackeImages
            - Open in Visual Code
            - Use AR Foundation engine and ARSubsystems engine
            - Global variables
                - reference to AR tracked image manager
                - List of Gameobjects
                    - Game object: bundled assets: model + maybe scripts that affect its behaviour
                    - can be 2D texture to a quad, can be animation, 3D model, animated model
                    - each element in array corresponds to one of the images in the reference library that is being tracked
                    - give them the same name as the image being tracked
                - Dictonary:
                    - keyed array
                    - of all of the prefabs created
            - Functions
                - Awake:
                    - happens once when code first starts running
                    - Difference with start?
                        - [https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html#:~:text=Start is called on the,not the script is enabled](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html#:~:text=Start%20is%20called%20on%20the,not%20the%20script%20is%20enabled).
                        - Like the [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) function, Start is called exactly once in the lifetime of the script. However, Awake is called when the script object is initialised, regardless of whether or not the script is enabled
                - OnEnable
                    - event listener for tracked image change event (on tracked image manager)
                        - when new image from references is detected in the scene
                        - or old one has left the scene
                        - or moved
                    - when event is enabled, we will attach our function that handles the change event (OnTrackedImageChanged)
                - Disables
                    - remove the event handler again
                - OntrackedImageChanged
                    - the event handler itself
                    - When new image is detected:
                        - loop through ‘added’ array from event arguments
                            - look for corresponding Game object and if it has not been created (instantiated) yet, attach it to the tracked image and add it to our array of instantiated objects
                    - When image is updated
                        - set the prefab to the right tracking state
                    - When item is removed, not able to be tracked anymore → left the scene completely
                        - destroy the prefab and remove it from our array
- Adding prefabs
    - 1 per tracked image
    - Assets > create > Prefab
        - Double click to edit
        - Add all kinds of content you want
            - 3D model:
                - 3D object
                    - set the size it should have in the real world
            - drag to array of prefabs
- Deploy to phone and test it
    - File > Build settings
    - Android
    - Add our scene
    - Switch platform
    - If connected with USB: build and run
- Error while building…
    - A failure occurred while executing com.android.build.gradle.internal.tasks.Workers$ActionFacade See the Console for details.
    
    <img width="706" alt="image" src="https://user-images.githubusercontent.com/91590248/215143228-83a76fed-ecc3-4fb0-95b3-9a66d4f1b729.png">
    
    - [https://forum.unity.com/threads/a-failure-occurred-while-executing-com-android-build-gradle-internal-tasks-workers-actionfacade.958112/](https://forum.unity.com/threads/a-failure-occurred-while-executing-com-android-build-gradle-internal-tasks-workers-actionfacade.958112/)
    - Let’s start with trying turning it on and off again

[https://stackoverflow.com/questions/69776130/how-to-fix-gradle-build-failed-on-unity](https://stackoverflow.com/questions/69776130/how-to-fix-gradle-build-failed-on-unity)

Could be that I do not have ‘gradle’ installed on my computer, whatever it is…

I’m wondering if that could have been the problem before with Viro React as well?

References from Playful Technology:

- [https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@5.0/manual/index.html](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@5.0/manual/index.html)
    - About ARFoundation
- [https://gist.github.com/alastaira/92d790ed09330ea7a45e7c3a2a4d26e1](https://gist.github.com/alastaira/92d790ed09330ea7a45e7c3a2a4d26e1)
    - github with the code of his project
- [https://sourceforge.net/software/product/AR-Foundation/#:~:text=Q%3A How much does AR,starts at %24399 per year](https://sourceforge.net/software/product/AR-Foundation/#:~:text=Q%3A%20How%20much%20does%20AR,starts%20at%20%24399%20per%20year).
- [https://developers.google.com/ar/develop/unity/android-11-build](https://developers.google.com/ar/develop/unity/android-11-build)

Trying again with another version of unity

### In the meantime: 8th wall

While I am having some troubles with building for Unity and waiting for another version to download, I will look back at 8th wall.

I noticed that chrome wouldn’t load the template in 8thWall’s Cloud Editor, so I tried it with Firefox and this works. I’ve had this issue before with in-browser web-editor elements in chrome not loading correctly (for example with expo). I’m not sure why.

Looking into some of the templates of 8th wall, you can choose A-frame or three.js, and some others as well.

Since I have made some experiments with the A-frame syntax and like the clarity of it, I will stick to this version. But it is nice to know I have some options.

There is a template specifically for React, but I want to have a bit more control. I would like to work on my own project, and have it on my github, instead of working inside their editor.

On their github, they try to explain how:

[https://github.com/8thwall/web](https://github.com/8thwall/web)

Another article (about babylon.js, but I’m guessing the principles will be the same)

[https://medium.com/8th-wall/babylon-js-8th-wall-integration-the-full-tutorial-7ed6a56fa168](https://medium.com/8th-wall/babylon-js-8th-wall-integration-the-full-tutorial-7ed6a56fa168)

It might be possible to add your own packages in the Cloud Editor:

[https://www.8thwall.com/blog/post/89540744369/introducing-8th-wall-modules](https://www.8thwall.com/blog/post/89540744369/introducing-8th-wall-modules) 

### Trying to solve Unity issues

[https://forum.unity.com/threads/could-not-find-upm-executable-at-path.974862/](https://forum.unity.com/threads/could-not-find-upm-executable-at-path.974862/)

- Trying a last time
- At least the new version opens again
- Now let’s see if it will finally build…
    - Still same error…
    - A failure occurred while executing com.android.build.gradle.internal.tasks.Workers$ActionFacade

[https://stackoverflow.com/questions/70917420/unity-error-on-m1-mac-failed-to-read-key-from-keystore-invalid-keystore-for](https://stackoverflow.com/questions/70917420/unity-error-on-m1-mac-failed-to-read-key-from-keystore-invalid-keystore-for)

Might be a problem with the debug keystore

It finally worked when creating my own keystore…

FINALLY

Conclusions:

- Tracking is rather good, no lagging. But, when image is done tracking, the 3D elements disappear as well.
- Let’s see if this is because of my script?
    - I tried 3 versions that could influence this according to me
        - Inside the ‘removed’ tracked images event
            1. Destroy the prefab

            
<img width="619" alt="image" src="https://user-images.githubusercontent.com/91590248/215139678-a0495584-7199-4798-8796-4f4e9e8f0e28.png">


            2. Do nothing
            3. Set prefab to inactive
      
             
<img width="619" alt="image" src="https://user-images.githubusercontent.com/91590248/215139319-ba35271f-7e46-4b92-bc9d-ab618e5bda9b.png">


    - All options had the same result: the 3D elements disappear completely when the image is not being tracked anymore.
- Option to specify real world dimensions
- 

Viro: also mention real world dimensions → might have made for better tracking


### Video of Unity experiment

[unity-ar-experiment.mp4](https://user-images.githubusercontent.com/91590248/215145276-9c3a782b-7f5d-49cb-9929-9299076ff765.mp4)



## Day 20 - 28/1/23

### 8th wall

Today, I want to try the following things with 8th wall:

- Basic image tracking set-up
- Use the React template in their Cloud Editor
- Use 8th wall in my own local example

1. Basic image tracking with 8th wall
- There are a lot of templates ready to use
- Cloud Editor makes project encompassed  whole.
- Updating a template:
    - just change body.html for the main content
- Starting tutorial from the documentation:
    - [https://www.youtube.com/watch?time_continue=3&v=-iAhNh_qD9I&embeds_euri=https%3A%2F%2Fwww.8thwall.com%2F&feature=emb_logo](https://www.youtube.com/watch?time_continue=3&v=-iAhNh_qD9I&embeds_euri=https%3A%2F%2Fwww.8thwall.com%2F&feature=emb_logo)
    - Logs from testing on mobile device are visible on console of Editor
    - Can preview 3D models in the editor and see scale
    - head.html, app.js, body.html → loaded in this order
    - hot reload connected devices
    - built in ‘git’ system → landing changes, see what has changed and add comment
    - When published: QR code → points to short link that stays the same, but the URL they redirect to can be modified at any point, so you can already share the QR code and make changes later
    - still access to landed code after free trial ended
    - slack community

Let’s try out a simple image tracking example

- Started from the ‘Endless image Targets template’ in A-frame
- Basic structure
    
    <img width="241" alt="image" src="https://user-images.githubusercontent.com/91590248/215275287-25f1f2f3-f9c8-4b26-94f1-5baa2f7ebfe7.png">
    
    - head.html → add necessary packages
    
    ```markdown
    <meta name="8thwall:renderer" content="aframe:1.1.0">
    <meta name="8thwall:package" content="@8thwall.xrextras">
    <meta name="8thwall:package" content="@8thwall.landing-page">
    ```
    
    - app.js
    
    → register A-frame components
    
    - body.html
    
    → actual content
    
- there’s an image target section, where you can add your own targets
    - Adding
    - Easy viewing for testing
    - Options for adding cans or cones as objects to track
    - Gives tips about which image targets work best
    
    <img width="695" alt="image" src="https://user-images.githubusercontent.com/91590248/215275317-2ccb8321-61cb-4f46-aed9-5f59833dbd21.png">
    

<img width="645" alt="image" src="https://user-images.githubusercontent.com/91590248/215275342-0504be60-c64a-4f58-b654-d97b46c65c45.png">

- Can’t really choose the dimension ratio
- You can test them on the spot to make changes if needed

<img width="707" alt="image" src="https://user-images.githubusercontent.com/91590248/215275358-9168bda8-76de-4219-b169-4e84cf6632f8.png">


[8thwall-target-testing.mp4](https://user-images.githubusercontent.com/91590248/215276072-655c37e2-d41a-4c55-b3a3-992943ff1473.mp4)



<img width="342" alt="image" src="https://user-images.githubusercontent.com/91590248/215275371-5c68f291-e20a-4c19-8a75-b6145a0c4a35.png">

There's an option to 'auto' use targets: then you don't need to write anything in your code. You can just use the name. If you need more than 5 targets at once: you will need to add them explicitly in your code. (https://www.8thwall.com/docs/web/#changing-active-image-targets):

<img width="700" alt="image" src="https://user-images.githubusercontent.com/91590248/215275556-47df0dc5-1ee3-49d3-bf8b-dc79c0bd321a.png">


- Let’s try a more basic example of image-tracking
    - Adding gltf models:
        - Easy preview!
        
       <img width="678" alt="image" src="https://user-images.githubusercontent.com/91590248/215275584-1cc8351e-d8fd-4e6e-899c-0df95c0404e3.png">
        
    - creates a bundle out of the models assets that belong together

- Test: When trying out the same tracking images I used with mindAR, I notice a difference with different Android phone. Surprisingly, the issues were with the newer phone.
    - The mindAr example is also more difficult on the newer android, however it still tracks in some instances, while the 8th wall example doesn’t for some reason. Seems to me a bit of an autofocus problem.
        
#### Comparison videos:
- Older Android:
  - can find question mark target in the mindAR example: [mindAR-can-find-target-phone-2.mp4](https://user-images.githubusercontent.com/91590248/215276336-7f6bbd0b-31b3-421e-b059-186b81157909.mp4)
  - can find question mark target in 8th wall example: [8thwall-can-find-target-phone-2.mp4](https://user-images.githubusercontent.com/91590248/215276306-5f68ec65-04e0-44ab-b082-b7b049869255.mp4)


- Newer Android:
  - can find question mark target in the mindAR example, but rather sketchy: [mindAR-sporadically-find-target.mp4](https://user-images.githubusercontent.com/91590248/215276410-37bd9d60-6208-427c-92a1-6712bdfad5ae.mp4)
  - can't find question mark target in 8th wall example: [8thwall-cant-find-target.mp4](https://user-images.githubusercontent.com/91590248/215276605-21f068ba-b8d7-4763-9700-34aa2ead3548.mp4)

- One annoying thing: There are a lot of artbitrary ESLint rules, so if you copy from another JS file, you will get a lot of warnings (e.g. no semi-colon)
- All about the image targets:
    - [https://www.8thwall.com/docs/web/#image-targets](https://www.8thwall.com/docs/web/#image-targets)
- Had some trouble with the customisation via query string:
    - Finally found this example: [https://www.8thwall.com/playground/url-params](https://www.8thwall.com/playground/url-params)
    - comes down to creating the elements, instead of accessing them afterwards…

### Result of 8th wall image tracking demo with customisation via querystring:

https://avamc.8thwall.app/image-tracking-basics/?message=this+will+be+your+message&model=3&image=0

Tracking image to test:

<img width="733" alt="image" src="https://user-images.githubusercontent.com/91590248/215275613-0ae4ebb7-77e9-4a86-876e-496d2317e4ac.png">


[8thwall-full-demo.mp4](https://user-images.githubusercontent.com/91590248/215275690-c1cf400e-8eb1-40eb-8e5c-0f021c9aa3d0.mp4)




### Some conclusions about 8th wall so far:

- Image tracking
    - Image tracking itself is rather accurate
    - There is a very easy image target adding UI in their cloud editor
    - jpg and png uploads
    - 8th wall processes them for you
    - Some limits to amount of tracking images
    - The ratio is fixed, so it will take part of an image. you can only choose portrait or landscape mode.
    - The images itself need to be of enough quality. For example, compared to mindAR, the question mark image worked less good. On another phone, it did not track at all.
    - tracking stops when image out of frame, objects disappear. No immersive effect, like with ViroReact.
    - 
- Prerequisite knowledge:
    - Very simple templates can be used without too much pre-required knowledge
    - You need some basic a-frame and/or three.js or babylon.js knowledge to really start creating your own thing

devices: does not seem to work on desktop

8th wall is a very self-contained framework

→ can be nice, but sometimes it took a while if you wanted more custom functionalities

- If you need very basic: a-frame knowledge very limited, for more custom features, you need to rely on more knowledge.
- Very extensive documentation, however, if you are stuck with a specific problem, you won’t find too much on the known public platforms, such as stackoverflow,…
- hosting via their own platform

Documentation

- Extensive documentation page
- youtube channel with a lot of tutorials
    - [https://www.youtube.com/@8thWall/videos](https://www.youtube.com/@8thWall/videos)
- A lot of starting templates to show the different possibilities
- Cloud Editor

Ease of use

- tutorials
- examples
- cloud editor
- Easy interface and structure, very customer minded

Price:

- Starts at 12$ a month
- 

8th wall pros: 

- Very extensive documentation and very customer focused framework
- pro/con: self-contained platform
- Cloud Editor has a lot of simplifying features, especially for adding image targets or previewing 3D models, with scale reference!.

8th wall cons:

- Very dependent on their system
- Price


### General thoughts/summary of ALL the frameworks I tested

#### ViroReact

PROS:

- Best image tracking, no lagging
- Immersive feeling: digital elements stay in environment, even when tracking image out of view.
- image targets can be regular jpg/pngs
- Free preview/testing app
- Easy starting project

CONS

- Very limited devices
- Hard to integrate in your own project
    - Build problems
    - No auto-linking for React Native
- Difficult testing process as developer
- Some outdated documentation links, contradictory info in referencing articles

#### mindAR

PROS:

- simplest structure in plain html
- easy and clear assisting scanning UI (preview image to track,…)
- free
- Almost no pre-required knowledge needed

CONS:

- precompiling of image targets
- most lagging, least performant image tracking
- Hard to integrate in other frameworks, such as react
- Limited documentation, very few examples
- Small community
    - Very bad google-ability of problems

#### AR.js

PROS

- free
- only one I successfully integrated in React project
- large open-source community

CONS:

- most limited image tracking
    - with half image tracking already stops
    - only markers worked for me → very strict image format
    - preprocessing of images needed
- Bad documentation, non-working example demos
    - Confusing
    - very limited

#### Unity AR Foundation

PROS

- Easy tutorials
- Large community
- Owned by Unity itself
- Google-ability of problems

CONS:

- limited devices
- C#
- Some build problems with Unity itself

#### 8th wall

PROS

- Self-contained customer-aimed platform
- Very extensive documentation
    - Lots of tutorials
    - templates
- Very limited laggin
- Easy to use editor
    - Image target processor
    - 3D model previewer

CONS

- Self-contained platform:
    - more steps required to add to own set-up
    - For more customisation, you need to understand more about their underlying structure and A-frame
- Price
- Target images more restricted than mindAR

### Trying to incorporate into Next.js

I believe the easiest way will be to use an i-frame to include another 8th wall based page in my existing project.

[https://www.8thwall.com/8thwall/inline-ar](https://www.8thwall.com/8thwall/inline-ar)

Local projects:

[https://github.com/8thwall/web/tree/master/serve](https://github.com/8thwall/web/tree/master/serve) 

Disappointment: [https://www.8thwall.com/docs/web/#start-a-new-project](https://www.8thwall.com/docs/web/#start-a-new-project)

1. **Select Hosting Type** (Pro/Enterprise plans only): Decide up front if the project will be hosted by 8th Wall and developed using the 8th Wall Cloud Editor, or if you'll be self-hosting. This setting cannot be changed later. Self-hosting is only avilable to paid Pro/Enterprise workspaces. Self-hosting is not available to workspaces on Starter or Plus plans, or workspaces on the Pro plan during the free trial period.

I can’t use self-hosting to try out my project locally.


## Day 22 - 30/1/23

Today I want to close off the research part and write the final article that I could possibly put on Medium.

Things I will try to do today:

- Write out the article
- Add links
- Write out some explanation on my github README to make the examples clear
- Add demo links with target image
- Add videos in structured way to blog


## Day 23 - 31/1/23

Planning for today:

- Finish Medium Article
- Prepare presentation
- Finish up deliverables
- Print out example cards
- Coach meeting
- Creating showcase video

Coach meeting

- Don’t undersell yourself in your Medium article.
- Good structure of the article, good to add some humour sometimes.
- Maybe add link to Devine site or your own portfolio.
- Presentation is well-structured and clear. Maybe leave out live demos. Add them as a link in the end during Q&A.
- Project has ended as a clear whole.

Video is finished:

[showcase video](https://user-images.githubusercontent.com/91590248/216096946-e73622c7-c446-4b63-98db-6268221bade7.mp4)

## Day 24 - 1/2/23

The final day. Today I will just finalise my files to hand in and prepare my presentation for tomorrow.
