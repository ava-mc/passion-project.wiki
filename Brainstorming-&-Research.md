# Brainstorming & Research
## 21/11/22
### Mystery posters app
#### Ideas

- App that scans mystery posters and shows (3D?) AR image on/out of poster (mystery posters that show surprise if you scan them)
    - react native
    - [https://medium.com/simform-engineering/what-is-augmented-reality-how-to-implement-ar-using-react-native-2340bdba9a8d](https://medium.com/simform-engineering/what-is-augmented-reality-how-to-implement-ar-using-react-native-2340bdba9a8d)
        - ViroReact
            - based on 2 APIs (**ARKit for iOS** and **ARCore for Android)**
            - open source
            - 
    - Viro
        - https://github.com/viromedia/viro
    - Aframe : web framework
        - [https://aframe.io/](https://aframe.io/)
        - [https://aframe.io/blog/arjs3/](https://aframe.io/blog/arjs3/)
    - Digitally decorate your room
    - hidden messages
    - put yourself on a billboard
    - secret message for someone → send it to someone
    - put it in a place that means something to you → only you can see what it is
    - ‘for someone you love’, ‘to make you laugh’, ‘to make you cry’, ‘something scary’, ‘I want to tell you a secret’
    - look inside the building → becomes a window
    - send location + secret message →
    - own printable template that you can hang anywhere
    - could also work for ‘enemies’ → send them very far to see a pointless message
    - wireframes:
        - account?
        - map with locations
        - send/create
        - received messages/map
        - notifications
    
- Looking on creative belgium for inspiration
    - [https://www.creativebelgium.be/new-talent-award-briefings](https://www.creativebelgium.be/new-talent-award-briefings)
        - game for mums
        - find interesting way to teach maths

## 22/11/22

**_Feedback moment_1**
See feedback page for details.

### Researching and brainstorming
- AR game → when scanning area → see the game play

- [https://www.8thwall.com/?gclid=Cj0KCQiA4OybBhCzARIsAIcfn9ne3fRDjHydzZS3blPMjTWBK7rRX3IbZSAVHUfZXBC0_5siulQh6fcaAt__EALw_wcB](https://www.8thwall.com/?gclid=Cj0KCQiA4OybBhCzARIsAIcfn9ne3fRDjHydzZS3blPMjTWBK7rRX3IbZSAVHUfZXBC0_5siulQh6fcaAt__EALw_wcB)
    - image targets: [https://www.8thwall.com/products-web#image-target](https://www.8thwall.com/products-web#image-target)
    - support for three.js
    - a-frame

- AR posters
    - [https://educationaltechnology.wooster.edu/ar-posters/](https://educationaltechnology.wooster.edu/ar-posters/)
    - [https://medium.com/@devdevcharlie/how-to-create-augmented-reality-posters-with-unity-vuforia-ec80a82e6d51](https://medium.com/@devdevcharlie/how-to-create-augmented-reality-posters-with-unity-vuforia-ec80a82e6d51) → unity + vuforia
        - target image
        
- Comparing options
    - [https://answers.unity.com/questions/1456462/arkit-vs-arcore-vs-vuforia-vs-8th-wall.html](https://answers.unity.com/questions/1456462/arkit-vs-arcore-vs-vuforia-vs-8th-wall.html)
    - vuforia: runs on both iOS and android + older phones
        - paid (or watermark)
        - uses arKit or arCore if phone supports it, otherwise own AR tech
        - has image tracking
        - well-documented
        - baked into unity
    - 8th wall
        - doesn’t have image tracking
        - but free
        - great documentation
        - same as vuforia (both iOS and android + older devices)
    - EasyAR (OpenVC)
        - free image tracking
    - ARKit (iOS) and ARCore (android)
        - more stable while building apps
        
- Do I need an app?
    - [https://blog.cws.net/do-we-need-an-app-5-things-to-consider](https://blog.cws.net/do-we-need-an-app-5-things-to-consider)
        - cons of apps
            - no live update
            - website: as many updates as you want, live immediately
            - bad SEO
            - need Google/Apple approval for distribution
                - need different versions for the different platforms
            - asking for permissions: discouraging for users
            - uses phone storage
    - [https://vwo.com/blog/10-reasons-mobile-apps-are-better/](https://vwo.com/blog/10-reasons-mobile-apps-are-better/)
        - apps: more personalisation
        - sending notifications (in-app or push notifications) (→ but there are web push notifications)
        - using device features (camera, contact list, …)
        - can work offline
        - websites depend on browsers for styling
            - app: easily use gestures
        - apps can work faster (locally stored data)
    - [https://www.crowdbotics.com/blog/how-to-know-if-you-really-do-or-dont-need-a-mobile-app](https://www.crowdbotics.com/blog/how-to-know-if-you-really-do-or-dont-need-a-mobile-app)
    - [https://clearbridgemobile.com/mobile-app-vs-mobile-website-which-is-the-better-option/#:~:text=Unlike mobile apps%2C which only,apps available in app stores](https://clearbridgemobile.com/mobile-app-vs-mobile-website-which-is-the-better-option/#:~:text=Unlike%20mobile%20apps%2C%20which%20only,apps%20available%20in%20app%20stores).
        - 

- react native
    - [https://mmcgbl.com/top-react-native-features/](https://mmcgbl.com/top-react-native-features/)
        - live reloading
        - 

- AR
    - [https://en.yeeply.com/blog/frameworks-sdks-augmented-reality-app/](https://en.yeeply.com/blog/frameworks-sdks-augmented-reality-app/)
        - marker based AR
            - [https://digitalpromise.org/initiative/360-story-lab/360-production-guide/investigate/augmented-reality/getting-started-with-ar/types-of-ar/#:~:text=Marker-based AR&text=Maker-based AR works by,device using its camera feed](https://digitalpromise.org/initiative/360-story-lab/360-production-guide/investigate/augmented-reality/getting-started-with-ar/types-of-ar/#:~:text=Marker%2Dbased%20AR&text=Maker%2Dbased%20AR%20works%20by,device%20using%20its%20camera%20feed).
    - AR on the web
        - [https://ar-js-org.github.io/AR.js-Docs/](https://ar-js-org.github.io/AR.js-Docs/)
            - image tracking
            - marker tracking
            - works with webgl and webrtc
            - marker-based: light weight, image tracking: CPU consuming
            - problem in chrome with phones with multiple cameras
            - need https
            - image tracking documentation
                - [https://ar-js-org.github.io/AR.js-Docs/image-tracking/](https://ar-js-org.github.io/AR.js-Docs/image-tracking/)
        - [https://www.unitear.com/WebAR](https://www.unitear.com/WebAR)
            - 
        
- Idea: send AR cards to people

- other cross platform app frameworks than react native
    - [https://www.aalpha.net/articles/cross-platform-app-developent-frameworks/](https://www.aalpha.net/articles/cross-platform-app-developent-frameworks/)

- [https://www.intelivita.com/blog/augmented-reality-frameworks/#:~:text=Vuforia Engine is one of,UWP (Universal Windows Platform)](https://www.intelivita.com/blog/augmented-reality-frameworks/#:~:text=Vuforia%20Engine%20is%20one%20of,UWP%20(Universal%20Windows%20Platform)).


**_Feedback moment 2_**
See feedback page for details.


### Further research
- web AR vs native AR
    - [https://rockpaperreality.com/insights/web-ar/why-web-based-ar-outperforms-apps/#:~:text=There are two primary ways,it a more effective choice](https://rockpaperreality.com/insights/web-ar/why-web-based-ar-outperforms-apps/#:~:text=There%20are%20two%20primary%20ways,it%20a%20more%20effective%20choice).
        - Browsers now allow Web AR to use the camera, gyroscope, magnetometer, and accelerometer of devices, giving developers the tools needed to produce creative experiences.
        - key differences
            - app:
                - more features available
                - better-quality computer vision that ARKit and ARCore
                - better performance (more memory)
                - con: user needs to download the app
                - con: needs to be compatible with multiple devices & operating systems
            - web
                - accessible through QR code or link
                    - greater reach/engagement
                - reaches more mobile devices
                - less power
                - instant accessibility across multiple devices and platforms.
    - [https://rockpaperreality.com/insights/web-ar/is-webar-better-than-ar-apps/](https://rockpaperreality.com/insights/web-ar/is-webar-better-than-ar-apps/)
        - web
            - via NFC tag, QR, link
            - Due to the constraints on hardware and network resources, WebAR experiences are generally slightly shorter and less detailed than traditional AR app experiences. For most use cases, however, WebAR more than compensates due to its accessibility on all smartphones. For extremely detailed scenes, however, one may prefer to develop a more expensive AR app.

→ these 2 articles were written by company that uses WebAR to create AR experiences, so they might be less positive about AR apps