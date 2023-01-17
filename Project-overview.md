# Project Overview
## Comparative study of AR frameworks
### **Goal:**
Comparative research with feature analysis about AR functionalities in both web and native context. Specifically researching image tracking in marker based AR in different AR libraries.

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