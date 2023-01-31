# Project Overview
## Comparative study of AR frameworks
### **Goal:**
Comparative research with feature analysis about AR functionalities in both web and native context. Specifically researching image tracking in marker based AR ([what is marker-based AR?](https://www.aircards.co/blog/markerless-vs-marker-based-ar-with-examples)) in different AR libraries.

### **Deliverables:**
#### Comparative article/blog post
In the end I hope to write an article about my comparative analysis of the (native and web) AR frameworks and libraries, based on the findings I will gather from working out a small demo in multiple frameworks. 

#### Small demos
To compare the technologies I will work out small demos with a similar AR functionality. For this demo I wanted to work around some sort of 'mystery mail' system, that can show some secret content on top of the image on a postcard via AR. The general form of the demo I want to work out is as follows:

##### Sender:
On the sender side, you will be able to create your secret message post card, by choosing some text and some (possibly animated) visuals. The content of the card, along with the choice for tracking image, will be stored via a QR code. Once you have chosen your message, you get a printable pdf of the postcard, that has the tracking image and the QR code.

**_Note:_** To not overcomplicate things, I will not work out a backend system, but keep the message rather simple, and store the details via a querystring in the QR code. This way you can customise the message, without relying on a complicated backend or loosing focus from the main goal.

##### Receiver:
On the other side a person has received a postcard with a tracking image on the front and a QR code on the back. First they scan the QR code to get the content of the secret message. And once this content has been read, they can view the secret message via AR on top of the tracking image at the frontside of the card.

### Life Long Learning
In the mindset of 'Life Long Learning', I will also try to explore some relevant frameworks (not related to AR), that I don't have experience with yet. Thinking for example about frameworks used in the work field or specifically at my internship work place. For example, I plan to explore React Native, Next JS,...

## Week 1

### GOALS
- Background research
- Defining direction of my project
- Wireframes/functionality of basic demo set-up
- Exploring React Native

### Some Research
#### Getting a feel of other comparative studies
In the first week of working on this project I started by looking at other articles that compared different tech with each other. I did this to get a better idea and direction of which properties I want to look at while comparing the AR frameworks. This is a summary of some of the most important elements I want to keep in mind when comparing the frameworks:

##### **GENERAL**

- Availability/Quality of resources and Documentation
- Learning curve and prerequisites
- Support/integration in other frameworks
- Community
- Performance
- Price
- Device range
- Side-by-side comparison of similar functionalities/features 
  - ease of implementation
  - clarity of code
  - length of code
  - syntax?

##### **AR SPECIFIC**
- Accuracy of image tracking
- Limitations/conditions for tracking image design
- Dependencies on internet speed
- Dependencies on camera quality (darker room, worse camera)
- Possibilities/quality of animated visuals.

##### **WEB vs NATIVE**
Since I want to compare AR frameworks in both web and native context, I will look into the limitations and benefits of both.

#### Some AR background
Before immediately diving into the project, I wanted to quickly do some research about what AR actually entails and some of its most common applications.

I also made a shortlist from all the AR frameworks I came across, to limit myself of which ones I want to try out.

##### Web

- 8th wall
- AR js
- Babylon.js + WebXR

##### Native

- ARCore (Android)
- ARKit (iOS)

Of course I will have to see how quickly I get the hang of these frameworks, to see how many of them I will actually be able to use in my demos. Minimally, I want to have 1 web example and 1 native example.


### Starting to set up the basic skeleton of my demos
Instead of immediately starting to look into AR, I first want to set-up a basic skeleton for the demo app I want to make. This way, I can set-up all functionalities needed without the AR. I believe this will make the process of then implementing the AR functionalities easier.

#### Wireframes
For this first week, I wanted to wait with actually diving into the AR frameworks. I focussed on defining the basic set-up of my demo. To make this easier, I made some quick wireframes for this.

#### React Native
Since I have no prior experience with native app development, I started with exploring React Native. Since I do not have a lot of time for this project and I want to limit the learning curve for native development, I chose React Native, as I am already familiar with React and from my preliminary research, I already found some React wrappers for AR frameworks.

##### Result of first React Native demo (without AR) in week 1
[sender-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481003-5f9be2be-43d0-4c15-981e-7f9830ff58b9.mp4)

[receiver-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481232-7e77179d-4b34-45c3-909a-4c94a9c4efe3.mp4)


Some first findings:

- Camera permissions are fairly easy to get in React Native via the expo-camera library.

     https://docs.expo.dev/versions/latest/sdk/camera/

- The permissions are stored, so if you have given it once, it automatically remembers this.

## Week 2
### GOALS
- Getting familiar with Next JS.
- Setting up basic demo (without AR) for web version.
- Some quick extra AR background about marker-based image tracking specifically.
- Starting first experiments with AR.

### First Web version of Demo (no AR)
Getting familiar with the basics of Next JS (https://nextjs.org/learn/basics/create-nextjs-app), didn't take very long, as I have some (very limited) experience with Nuxt for Vue. So, I decided not to follow a full tutorial, like I did with React Native/Expo, but just look into the set-up of a Next JS project, and immediately try to apply this to the web version of my basic demo app (without AR).

I deployed the resulting web version of my demo app with Vercel. I chose Vercel, since Next JS is closely linked to Vercel. This makes it very easy to deploy your Next JS project on Vercel, as you can link a certain folder of your github repo in Vercel, and Vercel will automatically recognise that it is a NEXT JS project and execute the right build methods to deploy your project and update it on each push to your main branch. The result can be found here:

https://passion-project-dusky.vercel.app/

In general, when working out the web version in Next JS, I struggled the most with the following:
- Hydration issues caused by Server Side Rendering:
    Since Next (similar to Nuxt) pre-renders the pages of your app on the server, there can be some hydration issues, when the content that was rendered on the server, does not coincide with the content shown on the client side. This will most of the time happen when a certain component depends on info from the client(e.g. query string, ...). Most of the time I could easily solve this by combining a useEffect that changes some state, when the info from the client side is accessible, with a conditional rendering of the component, only when the necessary data from the state is available. 

- The biggest issues I had was when one of the packages I used (for QR code scanner) depended on a client side feature (blob). Here I could not use the previous solution, seeing as the problem occurs the moment the package is imported in my file. So, to fix this, I had to separate the logic of the QR code scanner to a separate component, where the QR scanner package was imported. And then, in my page component, dynamically import this QR component, while explicitly setting SRR to false. (I found this solution here: https://blog.bitsrc.io/using-non-ssr-friendly-components-with-next-js-916f38e8992c).


### Some first native vs web findings (17/1/23 & 18/1/23)
At this point I have set-up the same basic app in React Native and React (Next JS) with the basic functionality of my app, without the AR portion. These are some of the things I noticed while making these first 2 demos:

- Sharing info via page routing parameters is a bit more convoluted in Next Js vs React Native (because of the server side rendering that needs to wait for the client side to be loaded, before being able to access the query).
- For web, we will be able to easily create a QR code that goes immediately to our web app on the right page and reads the info hidden in the querystring. (So, technically, a custom QR scanner in our app is not necessary if the user already has a built in QR scanner app. However, for a complete user flow, we will still add our own QR code scanner function on the receiver part of our app for the web version.).
- In React Native, ‘require(path)’ for an image source, was easily translated and transferred via the query params. For Next JS, this did not easily transfer via querystring, so instead, I opted to use my public folder to store my assets, to have static defined paths to my images, and just send the path string via the query to share the info between the pages.
- Qr code generation/download seems to happen faster for native app
- No download permissions/file access needed to download final pdf, while in React Native, you needed to allow access to your file system, to be able to download a file. On web, this depends on your browser settings. 
- On web: the camera permission depend on your browser AND OS
    - chrome: will remember once you allow, even after refresh, but not when you close the window
    - Firefox: gives the option to remember the permission, otherwise it will remember on refresh, not on window close
    - Safari: asks again on every refresh
    - chrome on iOS: asks on every refresh
    - chrome on Android: same as on desktop
- Chrome pdf download on iOS
    - since each pdf gets the same name right now, it overwrites the downloaded file. So maybe, it’s better to add some sort of time stamp to it, so that you could create more than 1 card and download them all.
- In general: In native app, you only need to give permission once.


### First AR experience
#### [mindAR](https://github.com/hiukim/mind-ar-js)
The plan was to first try out the free, open source AR.js library, to try out a first experiment with webAR. On the current github page of AR.js, one of the first things to read, was that there was a great, more recent library called 'mindAR', based on AR.js, which should be great for image tracking and face tracking. Since I am interested in images tracking, I decided to check it out. 

At first glance, it looked like a small and new, but promising library. The documentation is still rather limited, the community is very small, but the explanation and guide on their site was very clear. The focus was mostly on the ease of use via plain html examples, using cdn to load the necessary libraries (mindaAR AND Aframe). 

I was eager to try it out, and since they mentioned that you could now also use the library via npm packages, I immediately tried to fit it inside my current working next js app. This proved to be my first major set-back. There seemed to be a lot of underlying issues behind the scenes trying to make the basic example work in react. And since the community is very small, I did not find any resources to really help with this.


#### [AR.js](https://ar-js-org.github.io/AR.js-Docs/)
After the discouraging experience with mindAR, I decided to take a step back to my initial plan: AR.js. This library is already much more used and has a bigger community than mindAR. However, I find the current documentation rather lacking. The explanation on the documentation site is very limited. And sometimes left me with more questions than answers:

- What is this 'A-frame' that keeps coming up and how does AR.js even differ from it?

   AR.js provides 2 options: based on A-frame or THREE.js. Most examples use the A-frame version. (https://aframe.io/)

- Is image tracking not the same as marker based tracking?

    On the documentation of AR.js you find a distinction between marker tracking and NFT (natural feature tracking) image tracking. This confused me a bit, as I was under the impression that Image tracking was a form of marker tracking. But here they make a distinction: markers are more limited. They can be QR codes, bar codes or square, simple, high contrast, simple drawings with a notable thick border. 


With the larger community and the more wide-spread use of the library, I was optimistic to get a working example in react. I even found a react wrapper (https://github.com/artcom/react-three-arjs). This gave me a first working example, with a preset Hiro marker and a simple green cube (https://passion-project-y4sr.vercel.app/ARSystem). The marker used: 

<img width="200" alt="image" src="https://user-images.githubusercontent.com/91590248/213878156-3df26daa-0930-402b-af83-1edf0d6702ea.png">



 However, again a set-back: when wanting to use my own custom marker, I could not get an example to work.

The markers also seemed much too limiting to me, so the nft image tracking was still on my mind. However, in the react library I had found, there was no mention about the nft options from AR.js.

I tried making AR.js work without the react wrapper, but still no working example came out of it. 


#### Asking for help
At this low point of not really getting anywhere decent, I could have a chat with my coach. To try to get some overview back, we tried starting from scratch with a quick example from AR.js in plain html. However, even their built in example was not working at the moment (most probably because of an underlying dependency on heroku for some of their assets, and Heroku recently revoked their free plan).

Even-though we didn't exactly get further than before, it was encouraging to know that we both had some of the same struggles with the AR.js library, their limited documentation and nft vs marker confusion.

We decided it was best to start fresh, and really try to just make a plain html example to work, no react yet, and work our way up from there.


#### Starting over
A new day, a new start. I still had the easy html examples in mind that were mentioned all over the mindAR documentation site, so I felt like this was a good place to start again, just in plain and simple html. And what would you know, it worked! And it was just as easy as they made out to be actually. The structure is straightforward, clear, and you can easily understand it without a big background in A-frame.

Doing customisations also worked very easily. I was able to get a working example, using my own images (pre-compiled using the very handy tool from mindAR itself: https://hiukim.github.io/mind-ar-js-doc/tools/compile). This tool precompiles your images, so you can easily used your own tracking images, without needing a lot of loading time on your site itself to compile them. The compiler gives you a xx.mind file with all the info needed. You don't need to worry about the details, you just drag and drop your file, and there you have it. You can even compile multiple images at once into 1 single file and access the tracking info via the right tracking-index. 

I ended up with a working example where I could pick a tracking image, a 3D model and set a personal text-message via the query string of my site. I can even show an overlay preview that indicates which tracking image you should hold in front of the camera, so it is more clear to the user. So, this was a very promising example. The result can be found here:

https://ava-mc.be/mindar-example/?model=1&image=0&message=this+is+my+message

[mindar-example.mp4](https://user-images.githubusercontent.com/91590248/213866297-952866bc-ee40-499c-a81b-7fd36a35b5a8.mp4)


#### Back to react
Hopeful, with my first decently working example in plain html, I figured the step to react again, would be not that difficult, but here I hit a wall again. I found 1 working sandbox example, but it was rather old, and trying to use the exact same structure in a new react project (via creat-react-app), gave the exact same errors as when I first tried making mindAR work with react. So, still some more work to do!

## week 3
### GOALS
- Revisiting AR.js from the start (plain html and trying again with React)
- Trying out AR in React Native.
- Trying out one the paying webAR framework 8th wall, if I have time. 
- Writing out summary of my findings in a short article.

### Reaching the limitations of mindAR in React
I found only one working example of image tracking with mindAR in React on codesandbox. I tried to set up my own React project again from the start and follow what they did. I even went back to older version of packages, the same as was used in the example, but to no avail. I could not figure out how this older codesandbox example differed from the set-up of my own project. 

So, as a last resort, I started from the codesandbox example, and was able to expand it with customisation of the AR content, via the querystring, in the same manner I would need in my full demo app.

### Revisiting AR.js
Just like with mindAR, I decided to try again with AR.js from the start. 

#### NFT image tracking
I wanted to start with looking back at the NFT image tracking, as this was the kind of image tracking I was interested in. However, even the given demo example from the documentation did not work for me. Nor did any live demos of other people. So, I figured there were some limitations for my device (both laptop and Android phone). 

When quickly looking into the options for React, I did not even find any example that tried it out.

#### Marker tracking
As I had a working example for marking Tracking from before, with the preset Hiro marker, I decided to revisit this. The markers have way more limitations than the NFT image tracking, but at least this method seemed to work at all. 

I started again in plain HTML. I quickly got the basic example to work again. So, I wanted to try with some custom markers. To create these markers, I could use a tool mentioned in the documentation: [marker generator](https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/generator.html). From playing around with some custom examples, I found that the markers have some big limitations. You need to construct your marker in just the right way, with the right border thickness (about 0.5 ratio border to image) and enough color contrast for your marker to be recognisable for AR.js. But, after getting some of my own markers to work, I could finally get a bit further with AR.js again.

Thinking back to the first example I tried in React with marker tracking in AR.js, I figured the issue might have been that my custom markers were not created well enough. So, I went back to the example I made with the React wrapper package I had found for AR.js, based on three js: [react-three-arjs](https://github.com/artcom/react-three-arjs). And as it turned out, it worked! The issue had indeed been that my custom markers did not have the right properties. But, with the custom markers that I knew did work, I could work further on the example I had before. 

The only difficulty from then on, was getting a bit more familiar with THREE.js and specifically react-three-fiber. Namely, the AR.js react wrapper I was working with, was based on react-three-fiber, so I needed to work out how to add some text and a gltf model to my AR system, just like you can do in the A-frame syntax. Apart from adding animations to my gltf model, this was achievable. If I had more time to figure out the Animations in THREE.js I am sure this could also have been added, but within my time frame and limited pre-requisite knowledge of THREE.js, I could not add any animations to my gltf model, like I was able to with mindAR in the Aframe version.

In the end, I did end up with the first fully working example that I could implement in my existing Next js web app project, where you can create a custom message, by choosing a marker, a text message and a 3D model. The printable card can be downloaded and contains all the info in the QR code, and has the right marker image in the front of the card. 

The result can be found here:

https://passion-project-y4sr.vercel.app/


[Sender-react-arjs.mp4](https://user-images.githubusercontent.com/91590248/214335143-4101ef06-ca5b-43b3-8954-3b1fe00faffc.mp4)


[Receiver-react-arjs.mp4](https://user-images.githubusercontent.com/91590248/214335152-ce9cb44b-722d-42c3-820f-c1664ea07427.mp4)


### Short overview of some WebAR frameworks
| features| mindAR | AR.js|
|-----|-----|-----|
| Web/native | web | web |
| open source | yes | yes |
| free | yes | yes |
| github stars | 1.4k | 4.3k on their new github project (https://github.com/AR-js-org/AR.js), 15.7k on their old github project (https://github.com/jeromeetienne/AR.js)|
| Community | Very small. Almost no existing examples, except for the limited ones given in the documentation. Almost no representation in Stackoverflow (6 questions, 2/6 answered, max votes: 1, max views: 518). Googling for a problem, gives no help. At most you will find someone with the same unanswered question.  | Fairly big. One of the biggest free AR libraries. Big on stackoverflow (500 questions, max 78 votes, max 39k views) and CodeSandbox. However, when looking into React specific issues, the resources were very limited. No real working examples were found. Overall more resources for the aframe based version than the THREE.js version.  |
| Documentation |  [The documentation](https://hiukim.github.io/mind-ar-js-doc/) is still limited, but clear for the pure html examples. Very limited examples and the examples are not all up to date. I do appreciate the compiler tool to pre-handle your tracking images for easy integration. The main concepts are very clearly explained. However, for going a bit further than the obvious, you will not find much help in the resources. It also does not explain any of the A-frame components, even-though most of the use-cases are clear. I am still missing some references to the A-frame systems. | Despite the rather large community of this library, [the documentation](https://ar-js-org.github.io/AR.js-Docs/) is very lacking. It is short, the demo examples do not work for the moment (heroku issue with the assets) and I am missing a step-by-step overview or quickstart guide. |
| Ease of use | Very simple in plain html. They also provide platforms to create no-code example. |. So far, demo examples do not work as given from documentation. The Nft image tracking has some real issues, even in plain html, errors persisted. The marker tracking did work, but there are a lot of restrictions on the custom markers. |
| Integration in other frameworks | Very difficult. Apart from plain html, I could not get it to work in React (either create-react-app or next.js). | Difficult. The normal html examples do not even work as given. There are some react wrappers, such as ( https://github.com/artcom/react-three-arjs), but they provide very limited examples, only for marker based tracking, no nft image tracking. Without the react-wrapper, implementing Ar.js directly in react did not work as well in the limited time frame I had to experiment with it. |
| Dependency on other frameworks | A-frame, THREE.js |  A-frame, THREE.js |
| Pre-required knowledge | Basic html is enough. | A-frame use is not really that self-explanatory, so some pre-required A-frame knowledge. It is also not that clear how AR.js differentiates from A-frame. THREE js knowledge is needed when working with the React wrapper I used.|
| AR features | Image tracking, face tracking | Image tracking, face tracking, location based tracking, marker tracking. |
| AR accuracy | fairly accurate. Good enough for most projects. | Marker tracking was not great, but not bad. When tracking got lost, you needed to obstruct the camera for a second, as it would not re-register a marker, even-though it was perfectly back in camera view. With the react wrapper package, the tracking seems good enough. However, there are very strict limitations when making your own custom markers. |
| Target images | You can use any image using their [compiler tool](https://hiukim.github.io/mind-ar-js-doc/tools/compile) | Marker tracking is very limited in the options. You need a thick border, the ratio of border to image really made a difference in my case. If I deviated too much from a 0.5 ratio of border to image, my custom marker did not work. It is also very contrast sensitive, if your colors lie too close to each other, your custom marker will also not be rocgnised. Nft should be more free for any type of image. They also provide a link for choosing good images for NFT and a image to nft converter. (https://github.com/Carnaux/NFT-Marker-Creator/wiki/Creating-good-markers) |
| overall impression | Small, but promising. Even-though it is still limited in resources in community, I do see some great value with their easy html examples. I think for the small, unexperienced developers, this might be a great way to get a quick, substantial image tracking AR project up and running. However, if you have more complex use-cases, you can not rely on many resources or a big community, and since developers greatly depend on each other and on finding similar solved problems online, the reach stays limited. | So far a bit disappointed. I expected a lot more as the library comes up as the most-used free AR library at the moment. The more free NFT image tracking did not work in any form for me. Not in plain html and not in react. For the marker tracking, I did manage to implement AR.js via a react package based on the THREE js version of AR.js. However, the documentation and examples I found online for React and AR.js, were very limited. The aframe based version, did not work for me in react, only in plain html. |


### First Experiments with native AR: Viro React
First, I want to note that my experience with native app development exists out of the few experiments I did earlier in this project with React Native via Expo. So, the findings I made during my first experiment with the React Native AR framework Viro React, is to be seen through this lens. 

[ViroReact](https://viro-community.readme.io/docs) is a platform to help build AR/VR applications in a cross-platform way via React Native. It was first owned by Viro Media, but became open source since 2019 and is now managed by the Viro community. This change has created some confusion regarding the documentation. You often find articles linking to documentation that does not exist anymore and you sometimes find contradicting information about the current state of things.

#### Some general findings about native AR
During the process of trying to figure out image tracking AR with ViroReact, I noticed the following things in general about native AR so far.

- Device limitations

  One of the biggest restrictions I found when trying to develop a native AR applications, was the strict limitations of the devices. You are dependent on devices that support ARKit (the AR framework for iOS) and ARCore (the AR framework of Android). In my own experience, this meant that I did not even own a device that this app would work on, and thus be able to test it on. There are some emulators, however, for iOS you can not emulate the camera usage, which is necessary for AR. I also tried to set-up a Virtual Android Device via Android Studio, but in my tries, it worked immensely slow on my laptop, when trying to run an app that did not even use camera yet. So on this front, native AR development is a much bigger hassle than web AR development, even separate from my native development experience so far. 

- AR performance

  A positive however, is that I found the resulting AR experience much more frictionless. The tracking is instant and continues even when the tracking image has gone out of the view of the camera. This is probably because of the direct access to the operating system of the phone and the device hardware, such as the camera, gyroscope, GPS, and so, which are needed for AR. 

- Permissions

   The permissions seem more strict, but the permissions only need to be accepted once, while in web AR, most browser will ask on every new visit. 

#### My findings about ViroReact 
This time, I had learned a bit from my previous mistakes, and wanted to start from the beginning. I wanted to follow a step-by-step guide to get a starting example demo working with ViroReact. However, like I mentioned before, because of the change from Viro Media to open source, many tutorial article link to a documentation site of Viro Media that does not exist anymore. But, from the [github page](https://github.com/ViroCommunity/viro), I was finally able to access the current documentation. 

The documentation includes a starter kit quick start guide, which I found helpful. The set-up process was well explained and I quickly got their starting project set-up. They also provide a free Viro Media App, through which you can easily view and test your ViroReact project. However, this only provides a way to set-up a ViroReact project from scratch, in their set-up. This project was also written in the class component syntax of React, which I am not that familiar with. However, in the end, I was able to sufficiently customise the project to have the basic functionality I was looking for for my AR project. 

The set-back happened when trying to integrate ViroReact in an existing project. On the official documentation, they mention that it is possible to integrate it in both existing expo and React Native CLI projects, but they do mention that it requires some manual steps, as you can not add it automatically yet. So, I followed the step-by-step guide to integrate it in an expo project, but it quickly became very complicated, and I could not manage to make it work for me. I realise this could also be because of my limited knowledge and experience with Expo and React Native in general. However, I could not find a one-for-all solution for people with the same problem and experience as me. The error messages sometimes suggest some trouble shooting, but even following these recommendations or suggestions from forums, I could not find a way to make it work in this time frame and level of experience. I mostly attribute this to the newly open-source change of the platform. I believe this makes it so that there are still issues, which they do mention on their documentation. However, I expected my issue to be a quite re-occurring one, so I expected to find a clear solution. I did notice that the react-native versions of the current Expo version does not match the version used in ViroReact. Furthermore, the last update to the integrating ViroReact into Expo guide on the ViroReact documentation happened 10 months ago. 

The quality of the image tracking itself, I found very positive. There is no lagging, and most importantly, the quality really makes for an immersive experience? Namely, the AR effects you attach to the marker, continue even when the marker itself has gone out of frame. This gives the experience overall a very realistic feeling, as it really adds on top of your own reality and environment. 

Another new positive: this is the first time where the tracking image did not need to be pre-processed in any way. You can just use a png or jpg asset. This opens up to the possibility of having the user be able to upload their own target image of choice. (I do note here, that you can't have an extra check whether the image is suited enough as a tracker, but I find this a detail).

The syntax and structure of setting up an AR scene, is also very clear, and all the possible components are well-described in the documentation. The structure is quite similar to what I experienced so far in all my AR experiments. It follows the same general structure of a scene element, containing a marker, to which you add some elements, such as some text, a 3D model or some standard 3D geometries. There seemed to be quite some options as well. 

#### Full ViroReact demo video
[Viro-React-Experiment.mp4](https://user-images.githubusercontent.com/91590248/214702690-0f2e56b4-3a33-43a5-8188-b0be74ded9d9.mp4)

#### Video comparison of image tracking mindAR vs AR.js vs ViroReact
[viroreact-tracking-comparison.mp4](https://user-images.githubusercontent.com/91590248/215732849-cddff727-a7c4-4a81-967e-9f76ef56933a.mp4)

When I compare it to my previous webAR results, I do find that the tracking goes more smoothly and I noticed that the AR effects 'stay in place' even when the tracking image is only partly in view, or not in view of the camera at all. If the image is not in view yet, but the AR effects would in reality still be visible, due to their size, you would still see this. This provides a more immersive feeling of the AR.

[comparison-arjs-markers.mp4](https://user-images.githubusercontent.com/91590248/214705277-77c5f420-5ea2-4b90-bf94-ccca5ea41b14.mp4)

If you look at the tracking here, it is rather instant as well, put the AR effect disappear once the markers are half out of view.

[comparison-mindAR.mp4](https://user-images.githubusercontent.com/91590248/214705492-6e8a59b0-d4ab-4233-9fcb-5ce7f1afd348.mp4)

Looking back at mindAR, I feel like the tracking is still happening when the image is partly in view, but due to the lagging, it does not look smooth. All effects are also lost when the image is completely out of view.

### OVERVIEW ViroReact

| features| [ViroReact](https://github.com/ViroCommunity/viro) | 
|-----|-----|
| Web/native | native | 
| open source | Since 2019, first owned by Viro Media|
| free | yes |
| github stars | 614 |
| Community | Not that big. There is a discussions section on their official documentation page, that is barely used. Limited presence on Stackoverflow (28 questions, half of them unanswered. Most viewed 3k views). There are quite some articles with tutorials, but they are outdated and work with the previous (non-open source) version. Their Viro Media app is downloaded 10k+ times. |
| Documentation | The documentation is not immediateley apparent to find. A lot of sources refer to a documentation site that does not exist anymore (https://viromedia.com/). The [new documentation](https://viro-community.readme.io/docs/overview) can be found from their [github page](https://github.com/ViroCommunity/viro). The documentation itself is quite clear, especially the starter kit quick start and the specific documentation about the different elements and syntax. What is lacking however, is the guide of integrating VrioReact in an existing project. Even though they mention that since being open source, the documentation is not fault less, it is lacking in a clear set-up guide that works and handles common problems. A positive is that they sometimes do try to mention mistakes that are often occurring. Sometimes it works, sometimes it doesn't help and sometimes it is brushed off as "We know, but that's the way it is, sorry!". |
| Ease of use | In general, the development process for native AR is much more convoluted, because of the device restrictions. But, apart from that, if you use the set-up via the starter kit, the process is rather easy. (One personal downside: the start-up project is in the class component syntax and the general project structure could be more clear in their overview.). They even have a free Viro Media App, where you can easily see a testing version of your app. However, testing with a, Android emulator did not work for me. And specifically they mention on the documentation that iOS emulators do not work with ViroReact. The syntax and structure of the built-in AR elements is clear and similar to other AR frameworks I have seen so far (the scene structure with target markers that group some visual elements). However, if you want to integrate it in existing frameworks, it is very complicated. Linking does not happen automatically. There is also confusing info for expo project specifically and I did not even find a clear answer about whether it is because of something I am still missing and don't understand, or whether it is not yet possible to do at all.  |
| Integration in other frameworks | Like I said, integration in existing projects is very difficult. I did not manage to do this, and found no clear resources of solving similar issues. This could partly be because of my limited experience with native development and React Native specifically, but still, with my background, I was not able to implement the ViroReact package into my own expo project. It seems that the versions of react-native and react also don't match. |
| Dependency on other frameworks | React Native. The AR/VR uses ARKit for iOS and ARCore for Android. |
| Pre-required knowledge | For a new project, some basic React Native knowledge is enough. The AR components are very self-explanatory, especially with the documentation. For integration in existing projects, a lot more knowledge of React Native is needed and even some native development and set-up.  |
| AR features | AR and VR options. For AR you have image tracking, location tracking, ... The built in example works with object/geometry recognition (marker-less AR). |
| AR Accuracy | This is where ViroReact is at the top right now from what I tried out so far. The image tracking is very accurate with no visual lagging. And most impressive is the AR effects that continue without the image target staying in frame. This makes the whole experience more immersive and really plays into the realistic environment of the user. |
| Target images | Works with just png, jpg, webp files. No pre-processing is needed, which gives more options. You do need to take into account the basics of chosing good images (resolution, contrast, recognisable features, ...). But we have the option in theory of using uploaded pictures for the user. More flexible without pre-processing. |
| Overall impression | If you need a new, stand-alone native AR project, this definitely has some great options from the starting project. However, if you want to integrate it into an existing project, you would need much more experience than me, because their set-up guide does not help you enough for this. The AR tracking is well-done. But for the extra hassle compared to web AR and the restrictions of devices, both for reaching the public and testing throughout the development process, I would see if the extra performance is really worth it. |


### Dipping my toes into Unity with AR Foundation
During my very first research into AR for native, Unity came up a lot as a way to create an AR application, since it is a strong gaming engine for 3D games as well. 

Despite my inexperience with Unity and C# in general, I still wanted to try to make a quick AR demo, so I could see how the AR image tracking compared to the other (both native and web) examples I tried.

Because of the large Unity community, it did not take long before I found a youtube tutorial for exactly what I needed: AR Image tracking. It was a very well explained [tutorial](https://www.youtube.com/watch?v=gpaq5bAjya8) from Playful Technologies. It really explained it very well, step by step and the steps were actually not hard to follow at all. Even the C# needed for a basic example was understandable, just a new syntax for me.

I did ran into some build issues, when trying to build for Android and I had some problems with a corrupted instalment of some Unity versions. This really took up a bigger portion of my time. The corrupt instalment fixing, took some ugly meddling with the package content of the installed app. The build problem came down to an issue with the default debug key, and was solved by creating a new key file.

I finally got a working demo that I could test on my Android device. The image tracking itself was good. No particular lagging or flickering issues. However, the one thing that is a bit disappointing is that the 3D objects disappeared when the image was not being tracked anymore. This kind of breaks the effect of the immersive reality feeling that was there with the ViroReact example. 

The overall experience with AR Foundation in Unity was positive. There is a template for AR projects. And the image tracking itself was very easy to set up. Just add the right components, create your target image library and via a relatively easy script, you can link certain objects to the right image via a Tracked Image Component. 

AR Foundation is from Unity itself, which made for a seamless use inside the Unity editor itself. This is one of the only things I've tried out where the AR platform is provided by the makers of the platform you want to use it in. This shows in the lack of issues I had actually building it. (The build issues I've had were more to do with some other technicalities, not with the AR Foundation platform itself. )

#### Result
[unity-ar-experiment.mp4](https://user-images.githubusercontent.com/91590248/215145276-9c3a782b-7f5d-49cb-9929-9299076ff765.mp4)

#### Overview: Unity AR Foundation
"Unity's AR Foundation is a cross-platform framework that allows you to write augmented reality experiences once, then build for either Android or iOS devices without making any additional changes". ([AR Foundation](https://developers.google.com/ar/develop/unity-arf/getting-started-ar-foundation#:~:text=Unity's%20AR%20Foundation%20is%20a,via%20Unity's%20AR%20Foundation%20package.)


| features| [Unity AR Foundation](https://unity.com/unity/features/arfoundation) | 
|-----|-----|
| Web/native | native | 
| open source | No|
| free | no |
| github stars | NA |
| Community | The Unity community in general is very big. I easily found a fitting tutorial on youtube for exactly what I needed. Unity has its own forum, that is often used. When I had issues myself, this is where I ultimately found the solutions. |
| Documentation | The documentation of Unity is very extensive. The AR Foundation itself is rather limited, but that is because the building stones itself are clear. Everything you need is there, the different components that it offers, what they do... I also didn't really need them because of the very clear demo I found.
| Ease of use | To set up a basic AR Image tracking scene, the set-up is very easy. The hardest part for me was Adding the C# script to add link the target images to your 3D assets in the right way. But this difficulty mostly stems from my inexperience with writing C# code. And since I had an easy tutorial to follow, it was not that hard to set up the basic image tracking demo. A lot of the construction consists of just adding the right type of item and component and linking them to each other or a script. And because of the larger community and available tutorials, I would say it is possible for starting developers. Though creating a more complex scene and structure might be more challenging, but this mostly comes down to general Unity knowledge, more than something AR specific. The easy thing is that you just set up the structure via the AR Foundation platform, and Unity automatically builds it for the chosen platform, without you needing to do any platform specific coding. |
| Integration in other frameworks | Not really applicable here. But I do think that it would be easy to integrate an AR component in another Unity project. You just need to make sure you have added the right plug-ins that provide the AR functionalities itself. |
| Dependencies | The AR Foundation package contains interfaces for AR features, but doesn't implement any AR features itself. To use AR Foundation on a target platform, you also need a separate provider plug-in package for that platform. This means for native AR, it needs ARKit and ARCore to be able to actually build an AR app. ([Google ARCore XR Plug-in](https://docs.unity3d.com/Packages/com.unity.xr.arcore@5.0/manual/index.html) on Android, [Apple ARKit XR Plug-in](https://docs.unity3d.com/Packages/com.unity.xr.arkit@5.0/manual/index.html) on iOS, [OpenXR Plug-in](https://docs.unity3d.com/Packages/com.unity.xr.openxr@1.5/manual/index.html) on HoloLens 2)|
| Pre-required knowledge | I would say you do need some basic Unity and C# knowledge. However, to just achieve a very basic image tracking scene, the youtube tutorial was enough, despite my inexperience with both Unity and C#. I did have to dive a bit deeper to solve some build issues, but the answer was eventually found on the Unity forum. | 
| AR features | Image tracking, face tracking, marker-less AR (plane detection), object detection, body tracking, ... But depends on your device. (https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@5.0/manual/features/features.html) |
| AR Accuracy | The tracking itself was among the better ones I could try. No real lagging, rather accurate. But, compared to Viro React, the AR elements disappear when image is not being tracked anymore. |
| Target images | No pre-processing needed. Can be just a png or jpg that you load in your unity assets. Just add them to a Reference Library for XR specifically. |
| Overall impression | Despite my lack of experience with Unity and native development in general, I could easily set up a basic AR project. I did have some build issues for Android, but this was because of Unity in general, but I did loose a lot of time trying to solve it. The widespread use of the platform did result in some easy tutorials being available, which made the process of setting up a basic project easy. AR effects in general were among the better once I've been able to try out. |

### 8th Wall
[8th Wall](https://www.8thwall.com/) is the final AR framework I wanted to try out. It is a paying platform for webAR. Interestingly, almost every time I looked something up about AR, for example when I had a problem with another AR framework, both native and web, the first Google search result would almost always be an advertised link to 8th Wall. 

8th Wall is a paying service. I could try it out on a free plan for 14 days. Being a paying service, 8th Wall is mostly self-contained: it has its own Documentation, template project, they work with their own Cloud Editor. You can also host your projects via them. This makes their whole set-up very customer focused, which can be beneficial for their clients. However, this does also mean that you will have to do some more effort to work with their AR features in your own local project set-up.

The Cloud Editor itself was very easy to work with. You can start from some of their build in templates. They really have a lot of options for this, even categorised by which underlying framework you want to use (A-frame, THREE.js, babylon.js). The Editor itself has a very easy image target section where you can add png or jpgs and even choose object detection, where your image is put on a curved can or cone shaped object. There is also an option where you can preview the 3D model files you want to use, even seeing a reference frame for scaling purposes, so you can easily estimate relative dimensions to your other assets.

The documentation is very extensive and clear. They really go through every step with you, from setting up your profile, making a new project, to more syntax and specific subjects. They also have their own youtube channel with tutorials and live learning sessions to help you. They are also very transparent about canceling your subscription.

The testing and development process with the Cloud Editor was also helped with the easy phone testing option. Just by scanning a QR code, you could preview the app on your phone, with hot reloading. And you can 'land' changes and add comments to them (kind of like their built-in git system). 

However, the self-contained nature of the platform, also made it limiting in some other ways. For example, if you needed some more difficult functionalities or custom features, you need some more insight into their background set-up. For example, I ran into some problems when wanting to add some logic through my own script. However, because of a lack of control of how and in which order they load in scripts, you could not easily access and manipulate the DOM for example. Something else small that bothered me as well, there were very restricting arbitrary ESLint rules, such as no semicolon, no double quote usage, which was annoying when copying code from another JS file.

The image tracking itself was rather smooth, limited lagging. However, compared to mindAR for example, it had some more issues with detecting some of my own target images. The peculiar thing was that the issues occurred on a newer phone. You can see the tracking issues in these comparative videos:

- Older Android:

   - can find question mark target in the mindAR example: [mindAR-can-find-target-phone-2.mp4](https://user-images.githubusercontent.com/91590248/215276336-7f6bbd0b-31b3-421e-b059-186b81157909.mp4)
   - can find question mark target in 8th wall example: [8thwall-can-find-target-phone-2.mp4](https://user-images.githubusercontent.com/91590248/215276306-5f68ec65-04e0-44ab-b082-b7b049869255.mp4)

- Newer Android:

   - can find question mark target in the mindAR example, but rather sketchy: [mindAR-sporadically-find-target.mp4](https://user-images.githubusercontent.com/91590248/215276410-37bd9d60-6208-427c-92a1-6712bdfad5ae.mp4)
   - can't find question mark target in 8th wall example: [8thwall-cant-find-target.mp4](https://user-images.githubusercontent.com/91590248/215276605-21f068ba-b8d7-4763-9700-34aa2ead3548.mp4)

There were also some restrictions in the shape of your tracking images. They have a fixed ratio for your image. you can only choose the orientation. However, they do add object tracking as well.

#### General 8th wall demo via querystring:
https://avamc.8thwall.app/image-tracking-basics/?message=this+will+be+your+message&model=3&image=0

Tracking image to test:

<img width="733" alt="image" src="https://user-images.githubusercontent.com/91590248/215275613-0ae4ebb7-77e9-4a86-876e-496d2317e4ac.png">


[8thwall-full-demo.mp4](https://user-images.githubusercontent.com/91590248/215275690-c1cf400e-8eb1-40eb-8e5c-0f021c9aa3d0.mp4)

#### OVERVIEW: 8th Wall
| features | [8th Wall](https://www.8thwall.com/) |
| --- | --- |
| web/native | web |
| open source | no |
| free | no |
| github stars | 409 |
| Community | Around 5000 people on their slack page. 113 questions on Stackoverflow. In my experience, when I had a problem, I did not find a lot of people with the same one. From the 8th Wall platform itself, there is a lot of support. |
| Documentation | Very extensive and clear documentation. They have their own youtube channel with tutorials. They have a lot of templates.  They have a github page to access the code locally (needs a key to use). They have their own Cloud Editor with a lot of built in features. Sometimes, because the documentation is so large, I found it hard to know where to find something again that I had come across before. |
| Ease of use | As a starter, their Cloud Editor is very customer minded: an easy image target upload and process system. You can preview 3D models, with a relative scale system. They have a lot of easy starting templates and support a lot of different backgrounds (A-frame, THREE js, babylon). However, if your want some more custom features, their self-contained platform can be somewhat restrictive. If you want to do some more dofficult things, you can be hindered by lack of access to their underlying file handling system. And you need to fall back a lot more on general a-frame knowledge for example. Hosting can be done easily from their own platform. You need extra steps to deploy and work locally.|
| Integration in other frameworks | They have one template base on React (create-react-app). In general, you can fork their github, to be able to work locally on a project. There is also an option to just integrate a specific page via i-frame into other projects. Working locally on an 8th wall project is only accessible for self-hosted projects, which is only for the pro-plan, and not during free-trial period. |
| Dependency on other frameworks | A-frame, THREE.js, babylon.js |
| Pre-required knowledge | Basic knowledge of THREE js or A-frame. The more you need to step away from their templates and structure, the more you will need to compensate with pre-existing knowledge of these other dependency-frameworks. However, their Cloud Editor system for adding target images and so on is made very self-explanatory. Using their basic templates, you do not need a lot of background knowledge. | 
| AR Features | marker-less, image tracking, face tracking, occulus, world tracking, object tracking |
| AR Accuracy | Least lagging among the web frameworks so far. Tracking itself is mostly accurate. Effects disappear when image is not tracked anymore. More dependent on quality of the images compared to mindAR. |
| Target Images | There is a very easy upload and storage system for your target images in the Cloud Editor. Very clear upload process. You upload simple png or jpg files. Up to 5 images, you can auto load, which means you don't need any extra code, you can just refer to them by their name. However, the ratio is fixed, only orientation can be chosen. Image tracking on curved objects is also possible (e.g. cans and cones). |
| overall impression | I get the appeal of the platform and I understand the pricing. Compared to the other web frameworks, I needed to do a lot less extra research to just get something to work. The cloud Editor is easy to use. However, you are constricted a lot to their platform. Deviation is possible, but requires more work. Ease of use is best among the web frameworks, however, I don't know if the price is compensated enough with the image tracking performance itself. |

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


## CONCLUSIONS
***WEB vs NATIVE***

![https://cdn-images-1.medium.com/max/1600/1*QQlC1lE__CMBJCRE7RGc9g.png](https://cdn-images-1.medium.com/max/1600/1*QQlC1lE__CMBJCRE7RGc9g.png)

***WEB AR FRAMEWORKS***

![https://cdn-images-1.medium.com/max/1600/1*2p0eErKCXzLUSRqJEsJGRw.png](https://cdn-images-1.medium.com/max/1600/1*2p0eErKCXzLUSRqJEsJGRw.png)


***NATIVE AR FRAMEWORKS***

![https://cdn-images-1.medium.com/max/1600/1*fI3j55-AJpYjS3Iq1jaysw.png](https://cdn-images-1.medium.com/max/1600/1*fI3j55-AJpYjS3Iq1jaysw.png)

## FINAL THOUGHTS
I learned a lot throughout this project. So, to conclude, I would like to share some unsolicited advice based on what I learned as a developer.

- You will get stuck. Many times. Sometimes you will find a way out, and sometimes you will reach the limitations of your own knowledge or the framework itself. Or both.
- Development is about more than performance. In the beginning, when I wanted to make a comparative analysis of AR technologies and frameworks, I assumed most of my findings would relate to the actual functionalities of the frameworks or the specifics of how well the image tracking worked and how fast. And while that is definitely a part of it, I found the ‘development experience’ just as important as a comparative factor.
- Don’t go too fast. To give myself some direction in the beginning, I worked on a small concept demo that incorporated AR image tracking in some way. So, in the beginning, I wanted to work too fast to get that AR functionality immediately embedded in my full example demo. However, this meant that I would often want to jump a few steps ahead. I needed to take a step back and first try out the very most basic examples I could find, and then work my way up to adding elements and seeing whether I could incorporate it more easily in my project. Sometimes I was able to do this and sometimes I wasn’t.
- Testing an AR application can become tricky if you want to try it out with your own target images. It helps if you already know that your image can be tracked or recognised. If you are not sure of this, you will need to check sufficiently if the problem is caused by the target image itself not being recognised, or your AR functionalities not working correctly.
- Almost all web AR frameworks depend on [[A-frame](https://aframe.io/docs/1.4.0/introduction/)](https://aframe.io/docs/1.4.0/introduction/) and/or [[THREE.js](https://threejs.org/docs/)](https://threejs.org/docs/). So, having prior experience with these frameworks will be a big help. Though it is not necessary for all of the frameworks I tried out, just looking at the basics can save you some time.
- At first, I thought that the result of my comparison would be ‘framework A is the best, because of reasons X, Y and Z, so use this one’. The reality is more nuanced. A comparative study mostly has the goal to get a clear overview of the differences and aspects of multiple frameworks, so that you can hand the tools to someone to make an informed decision of what is best suited for their specific case.