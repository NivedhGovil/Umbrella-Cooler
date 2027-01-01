
# 11 November, 2026

Living in Vadodara, a western region of India, the temperature is **always hot**, whether it's in the winters or in the summers. <br> 
While coming back from school, I hold an umbrella to shade myself from the sun, but the blistering heat still catches me.
<br> 
<br> 
I thought, "How could I make myself feel cool even though it's hot outside?" After a bit of thinking, an idea struck me. How about I create a small device or an enclosure which will produce air such that I can feel cold? 
It'll be even better if that could be attached to my umbrella. 

So then I started **brainstorming**. 
- How would I create the enclosure?
- What electronics will I need?
- What is the attaching mechanism?

# 12 November, 2026

I now have the answers for most of the questions I posed to myself earlier. I would use Onshape to create and design an enclosure using CAD. I was thinking of creating a round box or a type of cylinder which can house the electronics. <br>  
Coming to the electronic parts, I'll be needing a motor and a fan, of course, a switch to turn it on and off, and a battery(ies). <br> 
However, I am still stuck on how I could attach it to the umbrella. Should I use magnetic attraction, a clamp, or a ring in which I can put my umbrella rod? 

# 14 November, 2026

## Sketching Version 1 and Version 2

Version 1 was the first idea that came to my mind on the design of the enclosure. Version 1 had a cylindrical profile which was attached laterally to the umbrella's rod. I later realised that this could cause added weight to the main body, causing the system to droop down. So, I designed version 2. It has a cuboidal profile and 3 clamps, giving it more stability. There are some holes, to let heat (from the motor) escape. I also designed the clamp. 

<img width="750" height="900" alt="v1 and v2 sketch" src="https://github.com/user-attachments/assets/4c2e79f9-34eb-42d5-98a7-8d03972d6b48" />
<img width="750" height="900" alt="Clamp Design Sketch" src="https://github.com/user-attachments/assets/20acc2a9-cdac-40c5-929f-29186e0aed62" />

# 15 November, 2026

## Making the cap of the enclosure

I designed the enclosure's cap, which would house the electronics (motor, switch, battery, fan). I thought that it would be nice to add slits that could let air(and heat) pass through and make the enclosure look cool. I designed it in Onshape CAD.


<img width="567" height="469" alt="image" src="https://github.com/user-attachments/assets/957679db-eec8-4bec-b2f8-2f89fc844218" /> <br> 
**Timelapse:**
* https://lapse.hackclub.com/timelapse/7x1L_4f_VGMA

# 16 November, 2026

## Electronics

I soldered the electronics: motor, switch, battery holder.

**Timelapse:**
* https://lapse.hackclub.com/timelapse/i2Xwk4GUVo23
  
<img width="897" height="1752" alt="BOM Circuit Diagram" src="https://github.com/user-attachments/assets/bc63b646-9a83-4a37-8669-7cac3055a545" />

# 15 November, 2026

## Calculating dimensions

Using a scale, a notebook and pen, I calculated the dimensions of the enclosure's body, lid and clamp. 

<img width="1058" height="1487" alt="v2 dimensions and v3" src="https://github.com/user-attachments/assets/88b9f760-9ffa-4654-ac0b-a7d5da753344" />


# 16 December, 2026

## Updating the body's shape to fit V3

V3 was about a circular opening for the motor, unlike the square outline in the previous versions. 

I updated the lid and started building the box body


I also created the **variables**: 
* BodyLength
* BodyWidth
* Corner_radius_curvature
* Lid Height
* Fan_blade_length

<img width="965" height="731" alt="image" src="https://github.com/user-attachments/assets/fb15f9f5-8d84-42f6-b8af-a2f9d38b7425" />
<img width="847" height="670" alt="image" src="https://github.com/user-attachments/assets/13c446ae-9a62-4b5e-b411-397600540b76" />


**Timelapse:**
* https://lapse.hackclub.com/timelapse/wllZcyxAPJL3
* https://lapse.hackclub.com/timelapse/AtNNkcOqWF1x

# 18 December, 2026

## Joining the lid and body together

I joint the lid and body using XYZ translation as the first step to making the enclosure a sliding box.
At first, I tried to joing usinng mate connectors, but it turned out to have issues, so I used the Measure tool to find the distance between one point and the other, to translate one point to the other by those XYZ distances. 

<img width="858" height="684" alt="image" src="https://github.com/user-attachments/assets/64a76141-d68c-4d51-9b3f-fd598e4bf1a0" />


**Timelapse:**
* https://lapse.hackclub.com/timelapse/JzCFLc96Ar-Z


# 26 December, 2026

## Modified enclosure, lid and clamp


I joined the lid and body together and made a track for the lid to slide. Now, the enclosure is a sliding box. 

There is a clearance of 0.15 mm for the track. 
<img width="1274" height="849" alt="image" src="https://github.com/user-attachments/assets/c5404c1d-f0b7-4ff1-9ade-97cb125d787a" />
<img width="875" height="654" alt="image" src="https://github.com/user-attachments/assets/2c806e88-a352-4015-b15b-b6ee5d04cfe8" />
Holes in the body are used to fasten the clamp and body together

I modified the design of the vents on the lid, by adding block segments rather than thin lines. 
<img width="859" height="756" alt="image" src="https://github.com/user-attachments/assets/eb08ebab-63c9-4d53-b212-308d23ee7a8d" />


The clamp's design has been modified too. It is no longer like an arch, but semi-hexagonal. It can be fastened to the enclosure by screws(i have made their holes) and a zip-tie running through the thin free space under the semi-hexagonal cutout can be tied to the umbrella. 
<img width="685" height="610" alt="image" src="https://github.com/user-attachments/assets/fd3d6532-a9ed-4bb4-87cd-1c07047371f7" />

<img width="601" height="691" alt="image" src="https://github.com/user-attachments/assets/21e12c5d-cad0-48fe-9fcd-c41c266e199a" />

**Timelapse:**
*https://lapse.hackclub.com/timelapse/rW0539l5Z9wR


# 1 January, 2027

## Added screws, modified holes, built Assembly

I first changed the size of the holes on the enclosure's body to fit the standard M3 size. I then checked the same for the clamp and made an assembly where I fastened the clamps onto the enclosure's body and the lid onto the body also.

<img width="383" height="473" alt="image" src="https://github.com/user-attachments/assets/7697d9d3-f306-4c33-93f5-dad97a0eaa1b" />

I then extruded a rectangle of 220 mm by 10 mm to have this place for the switch. I also put M3 screws on the holes joining the body and the clamp. 
<img width="890" height="952" alt="image" src="https://github.com/user-attachments/assets/4b14dc55-b877-40fa-afdc-eef3131c1d3b" />

**Timelapse:**
* https://lapse.hackclub.com/timelapse/fMkNPfH7KFUS
