# FINAL ARTICLE
## Current draft
The current draft of my article can be viewed here:
https://medium.com/@ava.mirzaee.cheshmeh/859089cb3ab2

## Draft notes for the article:

## What AR my options?

### - A comparison of web and native AR frameworks -

GOAL

This article is meant to give a comparative analysis of different AR frameworks, focussing on the image-tracking functionality. 

WHICH FRAMEWORKS DID I TRY?

For WebAR:

- mindAR
- AR.js

For native AR:

- Viro-React

(THE DESIRED RESULT

For my analysis, I focused on a small application goal I wanted to hypothetically be able to achieve: a Mystery Mail service, that shows a secret AR message on top of the front image of a physical, printed out post-card. With this goal in mind, I wanted to find the best way to create such an AR project.)

INTRO

As a student developer, I often depend on resources created by other developers, when diving into a new topic. So, for my final project for my development course, I wanted to try and return the favour.

Specifically, I wanted to start experimenting with image tracking Augmented Reality (AR). So, instead of just delivering a single, fully fleshed out end-result, I made the research itself my project. The final result is exactly what you are reading right now: the summary of the findings I made along the way.

Hopefully, this article can help as a guide for some other unexperienced developers when they want to dive into AR for the first time.

PREREQUISITES & LIMITATIONS

I am writing this article from the standpoint of a student developer. My pre-existing knowledge is mostly

- html, css
- JavaScript
- React

Furthermore, I was working within a limited time frame of 3,5 weeks. Within this time frame, I also experimented with some frameworks that were new for me:

- React Native
- Next.js

I had no previous experience with AR.

This is just mentioned to give some background about the pre-required knowledge for this article.

### What is Augmented Reality?

If you didn’t know already, Augmented Reality or AR, is a way to add digital layers to your physical environment. 

#### Image tracking: NFT vs Markers

Initially, I was under the impression that Image Tracking is a subcategory of Marker-based AR, as it often described this way. 

### Native AR or WebAR

When you want to develop an AR project, one of the most important choices you need to make is: do I need a native app for this or can I do this on the web?

Currently, there are already a lot of working options for Augmented Reality on the web. So, you do not need to rely on native applications anymore to be able to make an AR based experience. 

These are some of the benefits I encountered for webAR

- No need to download an app:
    
    At the current time, people are less and less prone to download an app. It makes for an extra added step, before reaching your desired content and takes up precious storage space on their device. AR also often starts from a QR code that needs to be scanned. If you have your application running on the web, this QR code can take you directly to the AR experience, without the hastle of needing to download an app first. 
    
- Share-ability of the experience
    
    Especially in my specific case, I relied on a user group receiving an AR experience, that might have been unfamiliar with the service providing the experience. This means that there is a smaller chance that the intended user already has the app pre-installed. So opting for web in this case, can more easily reach new users, who did not know about your service before.
    
- Better SEO
    
    Discoverability of apps is still very difficult via the app store, so a web experience will have much better SEO (Search Engine Optimisation) and will more easily be discovered by people.
    
- Bigger device range
    
    Apps are very limited in which devices can run them. You do not have this same limitation for the web. If you have a device with a camera that can run a browser with the right support, you can use the AR web application. 
    
- Cheaper and easier development
    
    Since native apps differ and depend on the operating system of your device, it is harder and more resource intensive than developing a website. But not only is the cost much lower for a web experience, it also requires much less maintenance: you only need to update one project and you can update it automatically for all your users at once. 
    

However, there are also some reasons why a native app might be a better choice for you

- Performance
- Security
- Offline use
    
    

### Web AR

1. mindAR

I found mindAR via the official AR.js github. It is mentioned as a new, super easy framework, specifically for Image tracking and Face tracking. They position themselves as a framework that is as easy as writing plain html. 

- open source
- Free
- Limited in quantity, but clear documentation. Very limited examples.
- Small community
- Very easy in plain HTML, difficult to implement in other frameworks, such as React.
- Only Image tracking and Face tracking
- Options for tracking images is not limited. Easy to convert your own image via their Image Target Compiler tool:  [https://hiukim.github.io/mind-ar-js-doc/tools/compile/](https://hiukim.github.io/mind-ar-js-doc/tools/compile/)
- Pre-required knowledge:
    - Can be understandable with just html knowledge
    - A-frame or THREE.js knowledge is a plus, but not needed.
- ‘Google-ability of your problems’: Very low. The community is still very small. At most you will encounter someone who has the same issue as you, but without any solution for it for the time being.
- My opinion: Despite the limited community, I found this library very promising for those who want to quickly set-up a simple webAR project with just some basic html knowledge. The image tracking accuracy is good, you can use your own images and the structure is very self-explanatory and clear, even without any previous background in A-frame or THREE.js. There is however still a lot of work to be done if you want to expand upon the basic simple examples they offer, such as integrating it in other frameworks or via ES6 modules.
- Code simplicity
    
    The set-up for a simple Image tracking example is as short as a few lines in html. It has the following basic structure (dependent on some A-frame syntax)
    
    ```markdown
    <a-scene mindar-image="imageTargetSrc: assets/custom/multi.mind; uiScanning: #example-image"> <!-- A scene object to group your AR set-up. Here you specify which image target you use. This .mind file can contain the info of multiple images together, you will later need to specify the index of your target -->
    	<a-assets>
    		<!--Option to preload the assets you want to use -->
    	</a-assets>
    	<a-camera></a-camera> <!-- This adds the camera object -->
    	<a-enitity mindar-image-target="targetIndex: 0"> <!-- The object that groups the AR effect, linked to a certain image target. You specifiy the index here.  -->
    		<!-- Here you add the elements that you want to show on top of the tracking image. These can be any A-frame elements, such as gltf 3D models, images, text  -->
    	</a-entity> 
    </a-scene>
    ```
    

1. AR.js

I encountered AR.js as one of the biggest currently free AR frameworks for the web. They position themselves as the open-source, free AR framework that should be able to do everything from marker-based, Image tracking, Location based and Face tracking AR on the web.

- open source
- Free
- Limited documentation, both in quality and quantity. No clear starting guide. Demo examples do not work currently.
- Fairly large community.
- Marker tracking is fairly easy. Nft tracking did not work for me within my time-frame and knowledge.
- Marker tracking, NFT image tracking, Location based AR, Face tracking
- Since only Marker based tracking worked out for me, I can only talk about the requirements for these types of images. You can create your own custom markers via a convertor ([https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/generator.html](https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/generator.html)) mentioned in their documentation. However, I did notice that for your custom marker to be recognised within the tracking functionality, you really need to test it out and make sure the thickness of the border has the right ratio and the contrast of your image is high enough. For me, I found that a 0.5 ratio of border to image works best, combined with a simple illustration or text, with hight contrast between the background and the simple elements.
- 

Some tips/things I learned in this process

- Take it step-by-step. In the beginning, I wanted to work too fast. I wanted to immediately try to implement the AR logic into an existing react or Next.js project. When hitting a wall in this way, I took a step back and started from separate plain html examples, and worked on that until I had a working example and then looked from there how it could be incorporated within my existing demo project. Sometimes this worked, and sometimes it didn’t. But then at least I knew whether it worked in a simple example or not and I could more easily figure out my mistakes.
- SSR and AR
    
    For this project, I wanted to explore Next.js as well, as a commonly used framework for making web-based applications. One of the features of Next is server side rendering (SSR), which has its benefits for creating websites. However, you do need to be careful when combining it with AR. Since most AR frameworks depend on client side properties, in my experience, I needed to dynamically load my AR component, without SSR, to make sure there weren’t any issues of the AR framework needing to access client-specific properties, which are not accessible yet, when the content is first rendered on the server.
    
- 

Things I did not have the chance to look into: interaction events and UI that can 

Unity, 

even more of the existing frameworks

Aframe and THREE js dependency!!

GOALS

So, what did I want to achieve in 

WebAR vs native AR

You might think your question will be, which is the best way to do AR? Well, because of the current progress, web AR has come to a similar level of quality as native AR frameworks, so your question might actually first rather be: do I need a native app for this or not? And to be truthful, if an app is not absolutely necessary for your product, I believe a web app alternative will be able to respond to all your needs. 

Web vs native 

- permissions
- notifications
- download threshold
- local storage
- current ‘app’ culture (remove after a month)
- 

REFERENCES: