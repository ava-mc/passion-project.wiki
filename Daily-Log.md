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