# Live demos and videos
On this page you can find some videos and live demos of the experiments I did with the different AR frameworks. 

## mindAR

Working example of using mindAR library in a plain html project. 

### Code
[html-mindAR-test](https://github.com/ava-mc/passion-project/tree/main/html-mindAR-test) 
  
### Live Demo
- [The link](https://ava-mc.be/mindar-example/?model=1&image=0&message=hello+and+welcome+to+my+mindAR+example) of the demo online. 
  
- Or scan the code:

<img width="250" alt="image" src="https://user-images.githubusercontent.com/91590248/215572732-43fc5cec-cb79-4f39-a2d2-b1e05b6d9a67.png">

- Default image target:
  
  <img width="654" alt="image" src="https://user-images.githubusercontent.com/91590248/215572830-691e91db-3033-4ac9-82ea-d390a0cf4f41.png">
  
- You can customise it via querystring:
  - image: 0 or 1 (0 is lego.png, 1 is question.png image in the [assets folder](https://github.com/ava-mc/passion-project/tree/main/html-mindAR-test/assets/img)).
  - model: 0 or 1
  - message: any string

### video

[mindar-example.mp4](https://user-images.githubusercontent.com/91590248/213866297-952866bc-ee40-499c-a81b-7fd36a35b5a8.mp4)

## AR.js
Successful attempt of adding AR.js image tracking functionalities to my existing Mystery Mail web application, made with Next.js.

### code
[react-arjs-web-version-app](https://github.com/ava-mc/passion-project/tree/main/react-arjs-web-version-app)

### Live demo
There is a [live demo](https://passion-project-y4sr.vercel.app/) version of this:
  
<img width="254" alt="image" src="https://user-images.githubusercontent.com/91590248/215576037-283e07b3-7b14-4409-a6fd-b03d494ea0be.png">
  
The idea is that you create your post card first, this will create a pdf you can save and/or print out with your secret AR message, contained in a scannable QR code, and with the chosen target image on the front of your card.

If you just want to scan an already made example, try this one:
  
<img width="710" alt="image" src="https://user-images.githubusercontent.com/91590248/215576117-41e093b8-1e69-4ff3-aba3-1d1bf2812982.png">

### videos
Full Mystery Mail web app with Next.js and AR.js marker tracking.

[Sender-react-arjs.mp4](https://user-images.githubusercontent.com/91590248/214335143-4101ef06-ca5b-43b3-8954-3b1fe00faffc.mp4)

[Receiver-react-arjs.mp4](https://user-images.githubusercontent.com/91590248/214335152-ce9cb44b-722d-42c3-820f-c1664ea07427.mp4)

## 8th wall
Experiment with web AR on 8th wall platform.
### code 
[8thwall-code](https://github.com/ava-mc/passion-project/tree/main/8thwall-code)

I used the 14 day free trial offered by 8th wall, to experiment with the platform. In this trial, you are limited to working on their online Cloud Editor. So, the contents of this folder follow the set-up they use, where I copy pasted the code directly into files with the same name. 

<img width="212" alt="image" src="https://user-images.githubusercontent.com/91590248/215566023-c7ce34e0-906e-44fd-8d97-ec04f61d737b.png">

### Live demo

Live demo: https://avamc.8thwall.app/image-tracking-basics 

(This demo did not work on my desktop, so you will probably need to test it with your phone. You will also probably land on a project overview page of 8thwall. There should be a button 'launch' that you have to press.)

You can customise the visual AR effects via the query string.
(Options 0, 1, 2 or 3 for model, 0 or 1 for image variable, message variable can be any string).

_Note_: this demo was made with a 14-day free trial, so it could be at the time you are reading this, that the demo is no longer available live.

<img width="151" alt="image" src="https://user-images.githubusercontent.com/91590248/215566531-273146dc-d197-466a-bae3-d9fb60126ad9.png">

Used target image:

<img width="721" alt="image" src="https://user-images.githubusercontent.com/91590248/215566477-a4aa6522-9ded-4378-ac8f-3948ddf32540.png">

### video
[8thwall-full-demo.mp4](https://user-images.githubusercontent.com/91590248/215275690-c1cf400e-8eb1-40eb-8e5c-0f021c9aa3d0.mp4)

## ViroReact
I made a short image tracking demo starting from the starting kit project of ViroReact, an AR framework for React Native.

### code
[ViroSample](https://github.com/ava-mc/passion-project/tree/main/ViroSample)

### video
[Viro-React-Experiment.mp4](https://user-images.githubusercontent.com/91590248/214702690-0f2e56b4-3a33-43a5-8188-b0be74ded9d9.mp4)

## Unity AR Foundation
### code
[AR Experiment v2021](https://github.com/ava-mc/passion-project/tree/main/unity-experiment/AR%20Experiment%20v2021)

I made an AR project for Android (ARCore), following this [youtube tutorial](https://www.youtube.com/watch?v=gpaq5bAjya8). I just combined the Unity project folder with the standard unity .gitignore file.

### video
[unity-ar-experiment.mp4](https://user-images.githubusercontent.com/91590248/215145276-9c3a782b-7f5d-49cb-9929-9299076ff765.mp4)

## Comparison videos mindAR vs AR.js vs ViroReact
[viroreact-tracking-comparison.mp4](https://user-images.githubusercontent.com/91590248/215732849-cddff727-a7c4-4a81-967e-9f76ef56933a.mp4)

When I compare it to my previous webAR results, I do find that the tracking goes more smoothly and I noticed that the AR effects 'stay in place' even when the tracking image is only partly in view, or not in view of the camera at all. If the image is not in view yet, but the AR effects would in reality still be visible, due to their size, you would still see this. This provides a more immersive feeling of the AR.

[comparison-arjs-markers.mp4](https://user-images.githubusercontent.com/91590248/214705277-77c5f420-5ea2-4b90-bf94-ccca5ea41b14.mp4)

If you look at the tracking here, it is rather instant as well, put the AR effect disappear once the markers are half out of view.

[comparison-mindAR.mp4](https://user-images.githubusercontent.com/91590248/214705492-6e8a59b0-d4ab-4233-9fcb-5ce7f1afd348.mp4)

Looking back at mindAR, I feel like the tracking is still happening when the image is partly in view, but due to the lagging, it does not look smooth. All effects are also lost when the image is completely out of view.

## Comparison videos 8th wall vs mindAR
The image tracking of 8th wall was rather smooth, limited lagging. However, compared to mindAR for example, it had some more issues with detecting some of my own target images. The peculiar thing was that the issues occurred on a newer phone. You can see the tracking issues in these comparative videos:

- Older Android:

   - can find question mark target in the mindAR example: [mindAR-can-find-target-phone-2.mp4](https://user-images.githubusercontent.com/91590248/215276336-7f6bbd0b-31b3-421e-b059-186b81157909.mp4)
   - can find question mark target in 8th wall example: [8thwall-can-find-target-phone-2.mp4](https://user-images.githubusercontent.com/91590248/215276306-5f68ec65-04e0-44ab-b082-b7b049869255.mp4)

- Newer Android:

   - can find question mark target in the mindAR example, but rather sketchy: [mindAR-sporadically-find-target.mp4](https://user-images.githubusercontent.com/91590248/215276410-37bd9d60-6208-427c-92a1-6712bdfad5ae.mp4)
   - can't find question mark target in 8th wall example: [8thwall-cant-find-target.mp4](https://user-images.githubusercontent.com/91590248/215276605-21f068ba-b8d7-4763-9700-34aa2ead3548.mp4)

## Basic React Native demo without AR
### code
[native-version-app](https://github.com/ava-mc/passion-project/tree/main/native-version-app)

### videos
[sender-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481003-5f9be2be-43d0-4c15-981e-7f9830ff58b9.mp4)

[receiver-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481232-7e77179d-4b34-45c3-909a-4c94a9c4efe3.mp4)

## Basic Next.js demo without AR
Basic Mystery Mail demo made with Next.js. It contains all the functionalities, except the AR part. This was meant as a basic project to try to add different web AR frameworks to for the AR functionality.
  
### code
[web-version-app](https://github.com/ava-mc/passion-project/tree/main/web-version-app)

### live demo
This example is running live on this [link](https://passion-project-dusky.vercel.app/).


