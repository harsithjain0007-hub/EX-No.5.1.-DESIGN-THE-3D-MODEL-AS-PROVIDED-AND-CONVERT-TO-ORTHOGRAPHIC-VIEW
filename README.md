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
## Step 1: Set up the design
Open Fusion 360 and start a new design in mm. Save it as "Chair Parts". Make each part
as its own component using Assemble > New Component.

## Step 2: Make the seat
In the Seat component, start a sketch on the front plane. Draw a rectangle from the origin,
set it to 35 mm wide and 6 mm high, and finish the sketch. Press E and extrude it 50 mm as
a New Body.
<img width="740" height="430" alt="Screenshot 2026-12-03 081130" src="https://github.com/user-attachments/assets/104956b4-93c8-4470-bf87-f9bc1cc80eaf" />

## Step 3: Make the legs
In the Leg component, start a sketch on the bottom face of the seat. Draw a 6 x 6 mm
square at each corner and finish the sketch. Extrude the four squares 40 mm downward as
a New Body.
<img width="508" height="553" alt="Screenshot 2026-12-03 081148" src="https://github.com/user-attachments/assets/d95b08ad-2fa0-4c12-971c-ba1fd4cc605e" />

## Step 4: Make the back posts
In the Back Post component, start a sketch on the side plane. Draw a slanted post that is 6
mm wide and 56 mm high, leaning backward from the rear edge of the seat, and finish the
sketch. Extrude it 6 mm as a New Body, then repeat on the other side to get two posts.
<img width="812" height="820" alt="Screenshot 2026-12-03 081214" src="https://github.com/user-attachments/assets/af1e1b66-42f0-4608-b3ae-9c689389a8cb" />

## Step 5: Add the rounded top and cross rails
Start a new sketch on the side plane and round the top of the post. Mark two rails, each 4
mm thick: the first 12 mm below the top and the second 16 mm below the first. Extrude the
rails between the two posts as a New Body in a Rail component.
<img width="805" height="745" alt="Screenshot 2026-12-03 081231" src="https://github.com/user-attachments/assets/28e9f1fe-7d85-4415-a185-ed4b022d2e13" />

## Step 6: Assemble the parts
Create a new design and save it as "Chair Assembly". Go to Insert > Derive, select "Chair
Parts", tick all the components and click OK. Press M (Move) to place the legs under the
seat corners, the posts at the rear edge and the rails between the posts. Then use Modify >
Align to fit the faces of each part exactly.

## Step 7: Check the model and make the drawing
Rotate the model and check the sizes: seat 35 x 50 x 6 mm, legs 6 x 6 x 40 mm and an
overall height of 102 mm. Save the assembly and go to File > New Drawing > From Design.
Choose ISO, mm and a 1:1 scale, then click OK. Place the front view, add the top and side
views, then add the isometric view and the dimensions


## INPUT
![image](https://user-images.githubusercontent.com/113594316/199408705-ed302b2a-90c3-41c0-9cc4-791a93366e2a.png)

## OUTPUT
<img width="2029" height="1440" alt="EXP 5 1" src="https://github.com/user-attachments/assets/05d9bf00-848f-4933-ba99-386a9376f93e" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.


