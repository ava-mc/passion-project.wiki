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
  - image: 0 or 1 (0 is lego.png, 1 question.png image in the [assets folder]).
  - model: 0 or 1
  - message: any string

### video

[mindar-example.mp4](https://user-images.githubusercontent.com/91590248/213866297-952866bc-ee40-499c-a81b-7fd36a35b5a8.mp4)

## AR.js
###

### videos
Full Mystery Mail web app with Next.js and AR.js marker tracking.

[Sender-react-arjs.mp4](https://user-images.githubusercontent.com/91590248/214335143-4101ef06-ca5b-43b3-8954-3b1fe00faffc.mp4)

[Receiver-react-arjs.mp4](https://user-images.githubusercontent.com/91590248/214335152-ce9cb44b-722d-42c3-820f-c1664ea07427.mp4)

## 8th wall

### video
[8thwall-full-demo.mp4](https://user-images.githubusercontent.com/91590248/215275690-c1cf400e-8eb1-40eb-8e5c-0f021c9aa3d0.mp4)


## Comparison videos mindAR vs AR.js vs ViroReact
[Viro-React-Experiment.mp4](https://user-images.githubusercontent.com/91590248/214702690-0f2e56b4-3a33-43a5-8188-b0be74ded9d9.mp4)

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

### videos
[sender-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481003-5f9be2be-43d0-4c15-981e-7f9830ff58b9.mp4)

[receiver-demo-react-native.mp4](https://user-images.githubusercontent.com/91590248/212481232-7e77179d-4b34-45c3-909a-4c94a9c4efe3.mp4)