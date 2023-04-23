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

# Sketches and screen flow
Refer to [[Application Screens|Application screens]] section for a detailed description.

[[https://user-images.githubusercontent.com/1650863/231194914-2b31fe7a-9f77-44ab-930c-804dde1082f3.png|alt="Sketches of app screens and flow between screens"]]
[[https://user-images.githubusercontent.com/1650863/231194736-a161c17e-959b-421d-a285-fbb771eb21e1.png|alt="Sketches of app screens - continuation"]]

