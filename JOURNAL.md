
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
