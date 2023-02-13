editable CRC card model link:

https://docs.google.com/document/d/1iQyJ-QAkTIm1USvOsz1Con66GyH0DB4bUeQD6SaZdlE/edit?usp=sharing


## CRC Card 1: Login

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-bd9eb3c4-7fff-f9cd-72a1-a43137570c47"><div dir="ltr" style="margin-left:0pt;" align="left">


Responsibilities | Class Collaborations
-- | --
Ask for usernameConnect user to app | Sign up 
Prompt for sign up if needed | UserAccount 
 --| Firebase Playerbase

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 2: Sign up

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-458aab4e-7fff-b649-c54a-e76bf93a7308"><div dir="ltr" style="margin-left:-0.75pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Prompt user to sign up | UserAccount
Ask for username and contact info | Firebase Playerbase
Save new user to database | Login  

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 3: UserAccount

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7e98359f-7fff-c3b3-4242-c88bfacba50d"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Manage login Info | FireBase Playerbase
Calculate and display user score | Inventory
Maintain consistency with firebase | --
Display inventory | -- 

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 3: Inventory

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0490b02c-7fff-894f-9eef-4bf2a6cbf090"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Keep track of user scanned QR codes | QR Scanner
Connect user accounts to QR code database | Firebase Inventory
Display user obtained QR codes | UserAccount
Sort based on user preference | --
Allow deletion of QR codes | -- 

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 4: FireBase Inventory

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ac1fa8a2-7fff-962d-31cd-1fdb0754c8d7"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Track each players inventory | Firebase QR Codes
Connect users and QR code database | Inventory
Add newly scanned QR codes into player inventory | -- 

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 5: FireBase Playerbase

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-2647e32e-7fff-c31f-2b96-11518c0a454c"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Keep track of user data | UserAccount
Tell database to update | Sign Up
Add new users to database | Login
Maybe delete user accounts when necessary | --

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 6: FireBase QR Codes

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1045c318-7fff-9b3f-e3cf-87d4dfbd79d6"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Store hashed QR codes, images, geolocation | QR Scanner
Store players who have scanned it, and comments made by them | QR Information
Connect QR code database and player database | QR Hasher
Double check uniqueness in hashes | Location Saver

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 7: UserAction

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-35e44c66-7fff-bf61-bfa6-47e3fa787ddf"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Prompt users to scan QR codes | Map
Hold current user position | Social Menu
Move from main to inventory and social | Inventory
-- | UserAccount

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 8: QRCode Hasher

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-29656b98-7fff-1b86-5562-5d4b8488da4f"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Check if QR code exists in database already | QR Scanner
Hash code provided by QR code | Firebase QR Codes
Calculate QR code points | --
Create QR code image | --
Add new QR code to database | -- 

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 9: Map

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-6d675280-7fff-7e00-2a3d-c26e3b0af834"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Display local map | UserActions
Indicate user position | Map Elements
Show QR codes near user on visual map | QR Information
Show travel direction allowed | --

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 10: Map Elements

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-979d326b-7fff-61b6-de84-b8aea0d78079"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Show and update tags | Map
Show and update visited places | UserActions
Show and update saved spots | --

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 11: Leaderboard

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-6652c33a-7fff-153c-44e9-9704b98b4ecf"><div dir="ltr" style="margin-left:0.75pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Contains ranking of players | FireBase Playerbase
Sort users and display ones with most points | Social Menu
Total number of points/score | UserAccount
Determine position of current user | --  
</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 12: Social Menu

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-382dadfc-7fff-0e69-673e-7d4e90f5d33e"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Search for users by username | Leaderboard
Search for existing users from player database | FireBase Playerbase
Allow user to navigate to leaderboard | Inventory
Look at other player inventories | --

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 13: QR Scanner

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d2e20650-7fff-e9cb-0717-b4ec7f1da589"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Scan QR code | QR Hasher
Display generated image | FireBase QR Codes
Save to user inventory | Location Saver
Ask for comments on QR code | Inventory 
-- | QR Information

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 14: Location Saver

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9251d211-7fff-e4ec-10c7-90925adb76df"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Take picture of location | QR Scanner
Ask to save geolocation | QR Information
Save location to database | FireBase QR Codes

</div></b><!--EndFragment-->
</body>
</html>

## CRC Card 15: QR Information

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-55aec6cf-7fff-cd42-439a-0d79d804312b"><div dir="ltr" style="margin-left:0pt;" align="left">

Responsibilities | Class Collaborations
-- | --
Display QR info to the map elements | Location Saver
Display data in the user inventory | Map Elements
-- | Inventory
-- | FireBase QR Codes

</div></b><!--EndFragment-->
</body>
</html>













