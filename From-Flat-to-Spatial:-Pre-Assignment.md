# Screen vs Spatial Interactions
### Identify 3 key differences and 3 key similarities between screen-space design and spatial design.

I generally believe that screen-space design and spatial design are mostly different in terms of design tactics. Many of the strategic goals and considerations of design still apply to both spaces (leveraging multiple interaction inputs, onboarding people effectively, designing for emotion, etc).

Differences
* Jump to 3D: when working on a spatial design, affordances and signifiers extend into three-dimensional space. That creates new opportunities to empower people and we should be cautious of only applying screen-style thinking. 
* Framing: for me, it's useful to imagine all spatial interactions as emerging from the physical world as opposed to a screen. Instead of starting with paper prototyping, I imagine designing the room around me, a diorama, etc.
* Universal vs Varied Specifications: screens offer relatively universal specifications to design within. Spatial design requires more support for various spaces that people might be in.

Similarities
* Design Strategy and Considerations: many design strategies and considerations are still the same. I've listed two specific examples below.
* Onboarding: people need some form of onboarding to ease into an experience.
* Case Coverage: we need to design for and empower people in various ways that they might use the experience.

### Document finding for future reference.

__Consider Pinch and Pull Interactions__: I liked how one Meta example explored the effectiveness of pinch and pull interactions in 2D and 3D space.

![2023July01_16 32 15](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/17af3a94-1caf-476b-8909-0e6549017627)

__Pointers for Visual Feedback on Pinches__: I liked how one Meta example explored the value of providing visual feedback on pinch strength via a hand-based pointer.

![2023July01_16 37 58](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/0c542224-a20d-4d43-89c9-cadf255572f6)

__Maps for PBR Texturing__: I liked how one Google example provided an overview of why various maps are useful for PBR textures.

![2023July02_07 58 33](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/9dd8db4a-d2ba-4c8e-800a-4358a6f7dc3f)

__Starting In Screen Space__: I liked how one Google example proposed that we should start people in screen-space and transition them into our spatial designs. They were specifically discussing phone-based spatial designs, but I believe it's worth considering across XR devices. As controversial as it sounds, should we always start users in a 2D UI for the earliest stages of onboarding and then transition them into fully spatial designs?

![2023July02_08 16 46](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/8a38a012-c978-4727-adc6-0d90dab5ef5e)

# Create a Draft Prototype
Goal: prototype a mixed reality tooltip interaction. I'm currently prototyping a project in which people can explore dioramas and the dioramas provide more information via tooltips that people can select. I knew that I could not complete a full implementation within the give time, but I applied some learnings from the module to my prototyping.

__Requested Feedback__

Feedback Goals
* Exploring Great Designs: please share if you've ever experienced any really great XR interactions for tooltips or searching on objects.
* Design Inspiration: if you have proposals for tweaks in the overall direction of any interactions, please share those.
* Gaze vs Hand-Based Hovering: in what contexts do you prefer gaze- or hover-based interactions?

Feedback Non-Goals
* Visual Design: I didn't spend much time on visual design (lighting, color, textures, iconography, etc) so related feedback would be welcome but is likely too early. Please still share if you have any especially strong inspiration related to visual design.

__Physical UI__: I believe it's important to have physically-based and physically-embedded UI in MR experiences. I started by creating a 3D object that could work as a tooltip. In the future, I would add 2-3 layers of visual designs such as an icon, textured foreground, and possibly a background color.

<img width="528" alt="2023July04_09 56 01" src="https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/244ff549-136e-4246-ae15-7600f997884f">

__Intent Feedback__: I like the idea of providing feedback to people as soon as we start to detect their intention. For this prototype, I display a border when people hover over the tooltip. In the future, I believe this could be improved in many ways. The feedback could be redesigned for the button to come forward or animate in some way rather than adding a border. The feedback could also be based on gaze instead of hand input, but that might be confusing to people. The best solution might be to have some very subtle (almost sub-conscious) gaze-based feedback combined with a more obvious but still subtle feedback when the hand hovers.

![ezgif com-gif-maker](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/1b397111-292c-4937-a1c2-45e203391c0c)

__Continuous Feedback__: I like the idea of providing continuous feedback to people using MR experiences, so I prototyped gradually changing the tooltip color from white to orange based on the strength of the pinch. In the future, I might animate physical movement of the tooltip instead. For example, I could imagine the tooltip slightly coming forward or scaling up based on the pinch strength until it finally snaps back into a full selection mode.

![ezgif com-gif-maker (1)](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/82cff616-56a1-4fba-98f0-6ad064923651)

__Selection Feedback__: to provide feedback on selection, I scale up the tooltip. The tooltip would eventually show some kind of visual information and people could close the tooltip too. I plan to iterate on the whole design, but right now I believe the selection feedback would need the most improvement. In the future, I would especially try to have a more organic scaling animation and other kinds of subtle feedback such as a rush of color, an ephemeral click mark on the tooltip, or a sound.

![ezgif com-gif-maker (2)](https://github.com/farmerinatechstack/XRB_Design_Portfolio/assets/3243504/e300a6cb-5088-4926-8a75-23555d67de01)

# Conclusion
That's all for now! Thank you for reading and please reach out if you're interested in diving deeper into these design decisions, tooltip design in general, or product concepts for exploring places around the world while leveraging tools such as XR and AI. I'll be continuing to prototype in the space during at least H2 2023.