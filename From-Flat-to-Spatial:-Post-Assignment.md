## Mozaix First Prototype
I'm prototyping a concept named Mozaix for people to explore places around the world. My goal was to explore an interaction for engaging with a globally significant site. I also wanted to refamiliarize myself with Blender and Unity while applying new design considerations from our bootcamp.

My chosen interaction: you point and click to find "souvenirs" on a mini model of the Statue of Liberty. You receive hints from a UI menu which also displays the time you took to find the "souvenir" and shows how many souvenirs you have found.

I'll need more weeks to complete more functionality and design passes as we go, but the following GIFs showcase a few of the interactions I have been exploring. Building in Unity and Blender requires some additional time to refamiliarize myself with those tools, but it's worthwhile for me since I plan to further develop and playtest my prototypes as part of my goals to launch an app. I'm eager to run incremental playtesting as I build.

## Menu Developments
![2023July24_21 59 33](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/53e1a01d-a9d0-432b-a6cc-9197304e2e19)

Our bootcamp inspired me to consider a few new approaches to an application menu:
* The menu is layered.
* The menu uses more transparent layers than I have in the past.
* I started to explore more "life" on the menu by having scrolling sprite textures and icons that toggle between silhouettes and full color. Some full color icons are shown below. These toggle on in the menu only once you find them on the model.

<img width="250" alt="2023July24_22 11 07" src="https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/3b97b527-de6b-4711-b8e1-13acffd2d9c9">
<img width="250" alt="2023July24_22 11 23" src="https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/1a8082b3-3277-426b-abf0-7cb860e6ca99">
<img width="250" alt="2023July24_22 11 30" src="https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/38d017fd-c4dd-4c1a-ac79-20a8ddd634a3">

I also plan to improve the menu:
* Improve the visual design (especially colors, fonts, and composition).
* Add some interactable 3D elements into the menu itself and around the menu.
* I might consider ways to make the menu more diegetic or spatialized in a person's room.

## Continuous Feedback
![2023July24_22 14 49](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/69e84fdc-48fb-4c2c-9381-1fc76360564b)

I've been reflecting on the need for continuous feedback in mixed and augmented reality settings. Given that, most of the hover, select, and activation actions are accompanied by at least some form of audio-visual feedback. In the GIF above, I show that hovering over a selectable souvenir causes a hologram-like outline to appear.

My plans to improve the continuous feedback include the following:
* I might include a way to give feedback while someone is pointing around the souvenir and getting closer. One example would be some form of particle effect or point cloud visualization that demonstrates when they are getting closer.
* The raycast could have a reticle to help people know exactly where they are pointing.

## Indirect Selection
My original concept was to have people actually select souvenirs directly from the model with a grab interaction. That is functionally possible and was a compelling idea because many people say they want to "touch and hold artifacts." However, it felt awkward to grab something so small and our cohort discussed the value of indirect selections. That led me to prototype indirect selections with raycasts. 

![2023July24_22 25 37](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/2d583f6a-320f-4055-addb-5cfde0fd2102)

## Next Steps
Let me know if you'd like to try various prototypes for exploring the world in XR!

I'm really enjoying the cohort experience and my next steps include the following:

* Polish and playtest the current mechanics to determine if they are worth refining.
* Iterate on the UI and UX (especially the menu) to have improved visual design and interactive 2D/3D elements. I've posted some of my curated visual inspiration below.
<img width="546" alt="2023July24_22 33 20" src="https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/3c0ced2a-d042-418a-9c41-8f33999f82d2">
