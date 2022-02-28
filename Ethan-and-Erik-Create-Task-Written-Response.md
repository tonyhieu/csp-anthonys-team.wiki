https://user-images.githubusercontent.com/89223558/155940446-3ce60c1d-950e-4764-b9f2-b1c38bc3bb04.mp4

**3A**
i. The overall purpose of our program is to keep the user entertained. This is a game that we created specifically to have no end and be playable for large amounts of time. 

ii. My video demonstrates how the game is played. It shows how the photo can be clicked and how the score can be gained. It shows how all of the upgrades work and how the different photos can be switched between. 

iii. There were several different inputs and outputs shown in the video. First, when the photo is clicked, the player's score is increased by a certain amount depending on the level of click upgrades the player has bought. When the user clicks all of the different upgrades, they gain a score per click or activate an auto clicker. There are also the image switches that switch the current photo depending on which ones have been bought so far. 

**3B**
i. ![snip1](https://user-images.githubusercontent.com/89223558/155902006-df110cb6-8f3c-43d0-b7fb-69f9b70f729c.png)
![image_2022-02-27_141124](https://user-images.githubusercontent.com/89223558/155902034-4d098ea4-d913-4ccd-a4e5-8e36ad658677.png)

ii. if (photos[2] == 0 && photos[1] == 1)
if (photos[2] == 1 && photos[1] == 0)
if (photos[2] == 1 && photos[1] == 1)

iii. The name of this list being used is **photos** because it keeps track of the bought photos. 

iv. The data contained within my array is whether or not the different photos have been bought yet. This array keeps number values because my code doesn't need to display values that much. The photos become 0s and 1s for off and on and those values are used in the switch function to ensure the right photos are being switched between. 

v. This list helps me keep track of users' bought images easier. Instead of having individual variables, they are just numbers in a list that I can use in my functions that require their values. If I hadn't used the list, I would've had to use individual variables probably, which is what I tried to do earlier in the coding. They were a lot harder to keep track of compared to the array that I created. Having the list made the data a lot easier to manipulate and keep track of. 

**3c**

i. ![image_2022-02-27_141205](https://user-images.githubusercontent.com/89223558/155902045-40dd4116-6f05-4b0b-8a61-4630c5e516f8.png)
![image_2022-02-27_141236](https://user-images.githubusercontent.com/89223558/155902058-ab6d56cd-54f0-4902-8639-9aff6dd67928.png)
![image_2022-02-27_141308](https://user-images.githubusercontent.com/89223558/155902071-aeb554b1-5b62-4b3f-9f71-f8c6c03ad61f.png)

ii. ![image_2022-02-27_141329](https://user-images.githubusercontent.com/89223558/155902080-ba9c38c9-b638-4730-a1ee-9e1caaa21e6e.png)

iii. This procedure detects which addon photos have been purchased and switches between the ones that have been bought. It allows the user to switch back and forth between their owned photos. If the user purchases a photo but doesn't like it or wants to switch to a different photo, they can use this button. 

iv. 3 different if statements for having one image or having them both. Use the array that keeps track of the photos to create the logic gate if statements. Have currentPhoto start at 0 and tempPhoto start at 0, when it switches to the other photo, add a currentPhoto and after the if statements but still in the 3 main if statements, add one to tempPhoto. Have the second switch detect if tempPhoto equals 1 as well to not instantly switch between the two. The part with both 2 photos bought will be more complicated, when it switches to the second photo, set tempPhoto to -2 so that it will get one added at the end and have the third switch detect tempPhoto = -1 so that it doesn't get confused and instantly switch back and forth or switch to the wrong photo. For all of the if statements, have document.getElementById using the id for the clickable photo and switch the .src to the location of the image within the files. [Clicker Game Format](https://github.com/tonyhieu/csp-anthonys-harem/commit/95065c6097cb675682f143442a94676d166d2e44)

**3d**

i. First call: Button pressed while the user owns the default cat picture and the braces picture. 
Second call: Button pressed white the user owns all three of the photos: cat, braces, and bruh photos. 

ii. First call: To activate the first if statement, the if statement uses an AND statement to check if bracesPhoto = 1 && bruhPhoto = 0.
Second call: To activate the last if statement, the if statement uses an AND statement to check if bracesPhoto = 1 && bruhPhoto = 1. 

iii. First call: Sets the clickable photo to bracesAnthony and sets the currentPhoto variable to 1 and tempPhoto to 1. When clicked for a second time, it sets the photo back to catAnthony and sets currentPhoto back to 0 and tempPhoto back to 0. 
Second call: Sets the clickable photo to bracesAnthony and sets currentPhoto to 1 and tempPhoto to 1. When clicked for a second time, it sets the photo to bruhAnthony, sets currentPhoto to 2, and tempPhoto to -1. On the third click, it resets the image to catAnthony, sets the currentPhoto back to 0 and tempPhoto back to 0. 


**Commits**

Erik - [Clicker Game Format](https://github.com/tonyhieu/csp-anthonys-harem/commit/95065c6097cb675682f143442a94676d166d2e44)

Ethan - [New Photos](https://github.com/tonyhieu/csp-anthonys-harem/commit/348e431c9d3cfb0084bd3fa49815ac291cc2415b)
<br>
[Switch between photos](https://github.com/tonyhieu/csp-anthonys-harem/commit/90ae85a14fcbda4aa03ff83085912de634897669)