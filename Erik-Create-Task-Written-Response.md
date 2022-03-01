**3A**
i. The overall purpose of our program is to keep the user entertained. Our program is meant to add to the overall experience of our PBL, providing different games for each user to play.

ii. My video demonstrates how to play the game and how each component within the game works. For example, my video shows the clicker button, each upgrade, and the photo switches. 

iii. Some inputs and outputs shown in the video were the clicker button being clicked and the upgrades being clicked. When the clicker button is clicked, the player's score is increased depending on the level of your clicker (upgrade). Also, when the different upgrades are clicked, the output is either your clicker score increasing or the auto-upgrade increasing.

**3B**
i. ![snip1](https://user-images.githubusercontent.com/89223558/155902006-df110cb6-8f3c-43d0-b7fb-69f9b70f729c.png)

ii. ![image](https://user-images.githubusercontent.com/89223490/156046396-4d253523-0c25-4377-b6c7-016a6f2246fe.png)

iii. The name of this list being used is "photos." 

iv. The data in the list describes whether or not the different photos have been bought yet. The photos become 0s and 1s for off and on and those values are used in the switch function to ensure the right photos are being switched between. 

v. Instead of using this list, the photos would be used as individual variables. However, by using the list instead of the variables, it makes it easier to keep track of each photo within the list.

**3c**

i. ![image](https://user-images.githubusercontent.com/89223490/156091717-f9c37788-6907-4e80-893a-fd69819bcb58.png)
![image](https://user-images.githubusercontent.com/89223490/156091741-eeecb8af-b10b-475d-b4d9-cc40d2fbffc7.png)
![image](https://user-images.githubusercontent.com/89223490/156091773-3a366675-3d55-4516-abb8-66d482933f41.png)

ii. ![image](https://user-images.githubusercontent.com/89223490/156091873-1d463c9c-a3a3-43ff-aac5-7fc5603f3470.png)

iii. This procedure creates an upgrade button where if clicked, it starts an automatic counter for your amount of clicks. As long as you have enough clicks to upgrade the Mega Anthony Clicker, you will get 5 clicks multiplied by the number of upgrades at a faster rate. This adds to the complexity of the game, allowing for more goals that the user can reach and help boost their overall score.

iv. Define the function with an if statement that will change the amount of clicks you get at a certain rate and the cost of the upgrade as long as your click value is more than the upgrade value. To do this, you need to set multiple variables like cost, cost2, etc. or clickval, clickval1, etc. Then you add on to the variables so that the upgrades are harder when clicked. For example, cost2 = cost2 + 50. Within that if statement, you need another if statement that if the upgrade is clicked, the click value will increase at the set rate or else the amount of clicks won't increase.

**3d**

i. First call: The upgrade button is clicked for the first time, starting the automatic click increase. 
Second call: The upgrade button is clicked again, changing the amount the clicks increase and raising the price. 

ii. First call: To activate the first if statement, the amount of clicks must be above the cost of the button.
Second call: To activate the last if statement, the upgrade must be clicked to add to the cost and clicks given at the set rate. 

iii. First call: If the amount of clicks is less than the upgrade, then the button can't be clicked (it won't do anything). If the amount of clicks is more than the upgrade, then the mega anthony clicker will start. 
Second call: If the mega anthony clicker is started, then it sets the click rate. If the mega anthony clicker isn't active, then nothing will be added to the number the clicks increase by.

**Commits**

Erik - [Clicker Game Format](https://github.com/tonyhieu/csp-anthonys-harem/commit/95065c6097cb675682f143442a94676d166d2e44)

**Video**

[Erik Create Task](https://www.loom.com/share/705d53e4c2644b68ace1887edd9855fa)