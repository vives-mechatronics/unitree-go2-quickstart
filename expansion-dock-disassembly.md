# Expansion Dock (Orin) Disassembly

One of the use cases to dismantle the expansion dock is to take an initial backup of the storage device. For this you will need to open the casing.

**Warning !!! Make sure that the robot is turned off and the battery is removed. Also make sure to protect against ESD, especially when handling the PCB or NVMe.**

## Disassembly

Start by removing the carrier band by loosening the two screws:

![](img/dock-carrier-band.jpg)

Next loosen the 4 black top screws in the rails:

![](img/dock-top-screws.jpg)

Next disconnect the two connectors at the front:

![](img/dock-front-connections.jpg)

Now you can remove the expansion dock from the go2.

Next remove the small green quality check sticker and place it a bit to the side. There is a fourth screw below it.

![](img/dock-fourth-screw.jpg)

Now you can open the casing by loosening the 4 screws. Note that there are 2 short and 2 longer screws. The longer ones go in the back:

![](img/dock-different-screws.jpg)

Gently remove the casing. It may require a little wrigling but it should come off without too much force. Don't use prying tools as you may damage the internal board.

**Warning: The current expansion dock has a damaged factory reset button as we tried to pry open the casing the first time. We had to remove the button from the PCB as not to allow for a short later on.**

Now you should be presented with the PCB:

![](img/dock-pcb.jpg)

Note that the fan is not horizontally placed inside the slot. It is at a slight angle. The top part of the casing clearly has angled support too.

![](img/dock-fan.jpg)

The NVMe can be found right next to the fan:

![](img/dock-m2-nvme.jpg)

The storage device is an M.2 2242 NVMe SSD.

### Removing the NVMe

To remove the NVMe, move the fat a bit out of the way and unscrew the little black screw.

![](img/nvme-screw.jpg)

You cannot unplug the fan connector, it seems to be glued in. So now you will need to gently lift up the backside of the NVMe a bit and slowly pull it out of the slot.

## Assembly

Just follow the disassembly steps from the back to front. Some hints.

- Make sure that the fan is at an angle and that the opening is directed at the cupper cooling element. The fan should be facing down.
- Slide in the front part of the casing first. Then the back should just click in place.
- The long screws go in the backside

- Make sure the cables are inside the cutout.

![](img/dock-cables.jpg)

- When fitting the expansion dock back on the dog, make sure that the front side cutout in the plastic matches the connector on the dog:

![](img/dock-cutout.jpg)

When all went well this should be the final result:

![](img/dock-front.jpg)

![](img/dock-back.jpg)
