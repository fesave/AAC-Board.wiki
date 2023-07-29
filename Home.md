# Overview
**AAC-Board** is a free Android app for children and adults with speech and language impairments that assists with symbol and text-to-speech communication.

AAC stands for Augmentative and Assistive Communication.

The app presents a board or grid of images. The user can select the images on the board and combine them to form a "sentence". This sentence can be spoken out using Android text-to-speech functionality. Persons with physical disabilities that cannot use a touch screen, can still interact with the app using a mouse, a joystick or an assistive switch.

Users or their caregivers can create new boards. Multiple boards can be defined for different situations or topics (e.g. games, home, restaurant, school, etc). The app includes a search feature to browse the open-source catalogue of pictograms provided by Arasaac project through a [REST API](https://arasaac.org/developers/api).

# Implementation
The app is implemented in Kotlin according to these guidelines:
* Use of Android Architecture components and MVVM pattern
* Single activity using Android Navigation Component to move between screens
* Retrofit for REST API requests
* Room for local data storage and management

# Screens and screen flow
Refer to [[Application Screens|Application screens]] section for a detailed description.

![Slide1|alt="Main screen"](https://github.com/fesave/AAC-Board/assets/1650863/7ea2be75-e89d-4e86-9361-e14e440b98e0)
![Slide2|alt="Boards list screen"](https://github.com/fesave/AAC-Board/assets/1650863/381fa8e5-0164-47a2-88e5-d85385b53208)
![Slide3|alt="New board screen"](https://github.com/fesave/AAC-Board/assets/1650863/51bec2bc-24db-4c31-a386-77e48721bc26)
![Slide4|alt="Search pictogram screen"](https://github.com/fesave/AAC-Board/assets/1650863/733939b1-20fe-4dbd-906b-059eed8fed5f)
![Slide5|alt="Edit board cells screen"](https://github.com/fesave/AAC-Board/assets/1650863/de0ac02c-c20a-41b7-bd80-88c37b11c14f)
![Slide6|alt="Edit cell screen"](https://github.com/fesave/AAC-Board/assets/1650863/c26380a3-5c23-43ff-bd7c-1307a59203d3)
