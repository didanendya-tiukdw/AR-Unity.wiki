## Planets: Tracking Images

Pada bagian ini, kita akang menggunakan augmented reality untuk visualisasi data dan pendidikan melalui proyek pemgembangan sistem tata surya. 
In this chapter, we will be using augmented reality for data visualization and education. We're going to build a project where users can learn about the planets in our Solar System. Suppose you have a children's science book on the Solar System with a companion mobile app. On the page about planet Earth, for example, the reader can point their mobile device at the picture on the page and a 3D rendering of the Earth will pop out of the page. <br/>
The AR mechanism we'll be using is known as image tracking. With image tracking, you prepare a reference library of images that may be recognized and tracked in the real world at runtime. When the user's device's camera detects one of these images, a virtual object can be instantiated at the image location.<br/> 
I have provided you with "planet cards," which have pictures and unique markers on them for each planet that I created from free resources available on the web, for you to print yourself and use with the app. For rendering the planets' spherical surface skins, we will be using free-texture images of the actual planets. <br/>

Obyektif:
1. Understanding AR image tracking
2. Specifying the Planets project and getting started
3. Defining and tracking reference images
4. Creating and instantiating a virtual Earth prefab
5. Rotating a planet on its axis
6. Expanding the project with multiple planets
7. Making a responsive UI
