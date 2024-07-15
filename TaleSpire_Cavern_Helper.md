## Usage
You will build your layout in TaleSpire, Copy it to the clipboard, Paste it into the Cavern_Helper in Houdini and then copy the results from Houdini back to TaleSpire.

### Tiles To use
- Floorplan use the 1x1 and 2x2 Swamp Floor tiles. The ones that look like lumpy dirt.
- Entrances and Exits use the 2x2 grass tile.
<img src="https://github.com/user-attachments/assets/7130ad37-8e48-4f77-8f3e-9be494c50cfb" width="806.5">

### Floorplan Layout
Build your layout in TaleSpire using the above tiles. You don't have to concern yourself with the look of the tiles or the rotation, all the floor tiles will be replaced and optimized. You can even use just 1x1 tiles for the entire layout. The layout can change elevation but cannot pass under or over itself, you could handle this by doing multiple passes and manually stitching the results together.

<img src="https://github.com/user-attachments/assets/12db5a12-c516-4aaa-a860-fd1c18e5a2a9" width="500">
<img src="https://github.com/user-attachments/assets/599a40ac-d002-4f0a-adb6-a414b3594f2d" width="500">

### Cavern Helper
In Houdini place down a TaleSpire_Cavern_Helper node in the Objects network and Copy your creation from TaleSpire.

On the node interface:
1. Paste your slab into the "Slab String" field.
2. Click the "Decode Slab" button.
3. Once Houdini is done processing click the "Copy Slab" button.
<img src="https://github.com/user-attachments/assets/e154d4b4-9177-4434-b0d2-8ce08cfd6a9e" width="960">

Then simply paste the results back in TaleSpire!

<img src="https://github.com/user-attachments/assets/4f688627-f01d-46a9-889b-0df33f605d93" width="960">

### Finishing Touches
The results may not be perfect, there are cases it is not designed to handle. It may just take a little cleanup.
![image](https://github.com/user-attachments/assets/899503d6-37b3-4c2a-8255-0a04f5261d65)

#### Floor Tiles
You can add or swap out the floor tiles used in the helper, just click the "Edit Tile Objects" button on the Cavern Helper node and it will take you to a network where you can use TaleSpire_Object nodes to setup different tiles to use.  You can even combine floor tiles in TaleSpire and copy them in as slabs. Just be sure the dimensions of your combined tiles adhere to the 1x1 and 2x2 limitations of the system.

![image](https://github.com/user-attachments/assets/8200a70a-c372-4033-9f2a-fbb775befda8)
