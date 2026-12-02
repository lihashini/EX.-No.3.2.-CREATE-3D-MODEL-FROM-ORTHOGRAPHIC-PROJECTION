# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:03-11-2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Fusion 360, choose New Design and click Create Sketch.
<img width="442" height="471" alt="Screenshot 2026-11-30 211916" src="https://github.com/user-attachments/assets/a9e4e8bc-7e0d-49c2-a9db-1943509d360a" />

2. Choose the TOP (XY) plane as the sketch plane.

3. Go to Slot → Center to Center Slot, click the origin as the slot centre and draw a slot with a 300 mm distance between the end centres and a 120 mm width (R60 ends).
<img width="673" height="963" alt="WhatsApp Image 2026-11-30 at 7 35 17 PM" src="https://github.com/user-attachments/assets/4ca4c145-9894-4bf2-b4c8-de9553949236" />

4. Go to Circle → Center Diameter Circle and draw a Ø40 mm hole at the centre of each round end. Add the Concentric constraint between each hole and its arc.
<img width="583" height="874" alt="screenshot" src="https://github.com/user-attachments/assets/25110e07-103b-4c6a-acd6-a91a42e0fa43" />

5. Use Sketch Dimension (D) to fix 300, 120 and Ø40 until all the lines turn black, then click Finish Sketch.
<img width="585" height="413" alt="WhatsApp " src="https://github.com/user-attachments/assets/ef4dd298-6d2a-436d-9343-57b70fc83ed9" />

6. Choose Extrude, select the slot profile (the holes stay empty), enter 30 mm and press Enter to form the base flange plate.

7. Start a new sketch on the Front (XZ) plane.

8. Draw a Ø220 mm circle at the origin and a horizontal line along the X axis across its diameter.

9. Use Trim (T) to remove the lower half of the circle, so an R110 semicircle sits on the base line. Click Finish Sketch.
<img width="617" height="656" alt="WhatsApp Image " src="https://github.com/user-attachments/assets/f03a7d4d-5bf6-4951-ac48-fbd859d54a91" />

10. Choose Extrude, select the semicircle, pick the Symmetric option and enter 150 mm (75 mm on each side) to form the arch.

11. Start a new sketch on the Front (XZ) plane and draw a Center Rectangle 120 mm wide × 60 mm high, sitting on the base line and centred on the origin. Click Finish Sketch.

12. Choose Extrude, select the rectangle, set Operation to Cut and Extent to All (both directions) to cut the tunnel through the arch and the plate.

13. Start a new sketch on the TOP (XY) plane and draw a Ø20 mm circle at the origin. Click Finish Sketch.

14. Choose Extrude, select the Ø20 circle, set Operation to Cut and extrude 110 mm upward to make the hole through the top of the arch.

15. Use Inspect → Measure to verify 300, 150, 120, 110, 100, 30, Ø40 and Ø20 against the given projection.

16. Rotate to the isometric view, compare it with the given drawing and save the model.

17. Go to File → New Drawing → From Design. Set Standard: ISO, Units: mm, Sheet: A3 and a suitable scale (e.g. 1:5), then click OK.

18. Place the Base View (Front), then add the Top, Right and Isometric views.

19. Insert dimensions, centre marks and centrelines with the Dimension and Center Mark tools.

20. Complete the title block (name, date, experiment number) and export the drawing as a PDF.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:

<img width="1078" height="800" alt="Screenshot 2026-12-02 152446" src="https://github.com/user-attachments/assets/c246dee1-7ef2-48c1-a2a3-5a38a758d96a" />
<img width="722" height="501" alt="Screenshot 2026-12-02 152503" src="https://github.com/user-attachments/assets/3abd9d05-c4b9-4b0f-b33f-8fe61df0bc01" />

## RESULT:
Thus, 3D model is created from orthographic projection.



