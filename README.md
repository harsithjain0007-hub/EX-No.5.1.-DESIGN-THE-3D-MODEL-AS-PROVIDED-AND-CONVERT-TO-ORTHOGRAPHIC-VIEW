# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:03/12/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
## Step 1: Make the base plate
Click Create Sketch and select the top plane. Choose Center to Center Slot and draw a slot
with 100 mm between the centres and 76 mm width. Fix the sizes with Sketch Dimension
(D) and click Finish Sketch. Press E (Extrude), select the slot and extrude it 15 mm as a
New Body.

<img width="1122" height="606" alt="Screenshot 2026-12-03 133147" src="https://github.com/user-attachments/assets/c2ea358a-fd12-400a-b16d-032cf745d0ae" />


## Step 2: Sketch the main body
Click Create Sketch on the top face of the base. Draw a Ø55 Circle at the origin and a Ø24
circle at the left end of the slot. Join the two circles with a Line and apply the Tangent
constraint. Use Mirror about the X axis and the Y axis to complete the outline, then click
Finish Sketch.

<img width="1147" height="761" alt="Screenshot 2026-12-03 133249" src="https://github.com/user-attachments/assets/cc86fc62-b8df-48d9-b81c-e9d6ef07ae61" />


## Step 3: Extrude the main body
Press E, select the closed profiles, enter 40 mm and set the Operation to New Body.

<img width="1230" height="618" alt="Screenshot 2026-12-03 133430" src="https://github.com/user-attachments/assets/c179d187-88c1-446d-a83d-c5d436f0d68e" />


## Step 4: Make the lugs
Select the bottom face of the base and click Create Sketch. Draw a Ø20 circle 45 mm from
the centre, join it to the Ø55 circle with a tangent Line, and Mirror it to the other side. Press
E and extrude the two lug profiles as a New Body. Then use Extrude with the Operation set
to Cut and a distance of 25 mm to set the lug height.

<img width="1342" height="666" alt="Screenshot 2026-12-03 133520" src="https://github.com/user-attachments/assets/d08e45d6-7084-4c81-af8d-40c63a5dc3a9" />


## Step 5: Make the holes
Click Create Sketch on top of the main body, draw a Ø12 circle at each end, 50 mm from
the centre, and use Extrude (Cut) to make the holes. On the base, draw a Ø20 circle at one
corner, Mirror it to get four, and use Extrude (Cut) 2 mm to make the recesses. Draw a Ø10
circle at the centre of each recess and use Extrude (Cut) 100 mm to make the through
holes. Draw a Ø10 circle on each lug, Mirror it, and Extrude (Cut) 90 mm.

<img width="1127" height="695" alt="Screenshot 2026-12-03 134138" src="https://github.com/user-attachments/assets/b144ab4b-30df-4bd6-842c-4753a91628b8" />


## Step 6: Add the boss and the bore
Draw a Ø55 circle on top of the main body and press E to extrude it 10 mm with the
Operation set to Join. Draw a Ø20 circle at the centre and use Extrude (Cut) 200 mm to
make the bore through the whole part.

<img width="1165" height="623" alt="Screenshot 2026-12-03 134331" src="https://github.com/user-attachments/assets/17438b77-caaf-4cc2-92b6-c673da7484fe" />

<img width="1145" height="662" alt="Screenshot 2026-12-03 134715" src="https://github.com/user-attachments/assets/0c1e22a0-e520-4da3-a44f-1341db963d52" />



## Step 7: Add the support ribs
Click Create Sketch on the side plane and draw a triangle beside the boss, 2 mm wide at
the top and 40 mm high. Press E, set the Direction to Symmetric, enter 4 mm and set the
Operation to Join. Use Mirror to copy the rib to the other side.

<img width="1072" height="591" alt="Screenshot 2026-12-03 135027" src="https://github.com/user-attachments/assets/3caaa239-05d7-4f28-ab22-e28b272cbf6d" />


## Step 8: Round the edges
Use Fillet with a radius of 2 mm on the edges of the ribs and the body. Use Chamfer (Equal
Distance) of 2 mm on the top edge of the bore.

<img width="916" height="682" alt="Screenshot 2026-12-03 135356" src="https://github.com/user-attachments/assets/b9c077be-8abb-4b0f-9fe3-205333402ded" />


## Step 9: Cut the pocket on the underside
Select the bottom face and click Create Sketch. Draw a Rectangle around the bore, then
press E, set the Operation to Cut and enter 3 mm.

<img width="847" height="405" alt="Screenshot 2026-12-03 140032" src="https://github.com/user-attachments/assets/260de6ff-ffbc-45f2-b4eb-05dea0d2f6eb" />


## Step 10: Make the hub and spokes
Inside the bore, draw a Ø20 circle and press E to extrude it 15 mm as a New Body. On top
of the hub, sketch one spoke 8 mm wide with a 4 mm offset from the centre line and
extrude it 5 mm with Join. Use Circular Pattern with Distribution set to Full and Quantity 3 to
make the three spokes. Finally, draw a Ø10 circle at the centre and use Extrude (Cut) 70
mm to make the centre hole.

<img width="762" height="473" alt="Screenshot 2026-12-03 140943" src="https://github.com/user-attachments/assets/c5b76d19-4b10-41a0-bd0c-c1b5d68ddeec" />

<img width="1016" height="656" alt="Screenshot 2026-12-03 141027" src="https://github.com/user-attachments/assets/b13f8987-e83f-4aec-9d4c-e4e2f660923a" />



## Step 11: Create the drawing
Save the design and go to File > New Drawing > From Design. Set the Standard (ISO),
Units (mm), Sheet size and Scale, and click OK. Place the front view, project the top and
right side views from it, add the isometric view and add the dimensions.


## INPUT
![image](https://user-images.githubusercontent.com/113594316/199408705-ed302b2a-90c3-41c0-9cc4-791a93366e2a.png)

## OUTPUT
<img width="2029" height="1440" alt="EXP 5 1" src="https://github.com/user-attachments/assets/05d9bf00-848f-4933-ba99-386a9376f93e" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.


