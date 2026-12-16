# FinalExam

Water Shader:

<img width="968" height="487" alt="Screenshot 2026-12-16 141809" src="https://github.com/user-attachments/assets/722ba07c-ad1f-40e1-aa23-bb1824140149" />
The Water Shader uses the position of the object and multiplies it to the frequency variable creating the amount of waves the object will have. Then adds it to the speed variable which was multiplied by time creating different speeds that the water can flow by adjusting the speed variable. I added a rotation to the time that was being multiplied by the speed to allow the water to move on an angle similar to the image shown. The two added components are then put through a sin wave which I changed to a noise sin wave to add a small amount of jitter within the wave to make the scene like the setting is in a more dangerous environment. It then multiplies with the amplitude variable that adjusts how big the waves will be. Then to make the visual part of the water Shader, I multiplied a 2D Texture with a noise gradient to make the water look more rough and a little more realistic

Hologram Shader:

<img width="865" height="515" alt="Screenshot 2026-12-16 141948" src="https://github.com/user-attachments/assets/2b31555a-ec4b-4c4b-9790-062e022790af" />
For the Hologram Shader I tried to make it so it appeared to look similar to one of the fireballs by making the fresnel rim outline the darker colour of the fireball and then make the base line colour the lighter yellow. I wanted to make the outline pulse in and out in one direction to create the look that there was a flame effect on the object. However I had issues trying to make the shader look right and had some visual issues with it in the scene. After getting all the components for the line and fresnel effect I added them together and applied it to the base colour. The transparency variable was also added to the alpha to change the transparency of the object.

Rim Lighting Shader:

<img width="940" height="398" alt="Screenshot 2026-12-16 142013" src="https://github.com/user-attachments/assets/050058c7-582e-48d6-9fb9-1f62f2f44352" />
The Rim Lighting Shader uses the view direction and normal vector of the world and saturates and powers it with the Rim Power variable which represents how large the rim lighting will be. Then multiplies with the rim colour and adds to the base colour. I added an offset to the normal vector to help create the look of the fireball in the image, instead of it being even around the whole object.

Ambient Lighting:

<img width="797" height="452" alt="Screenshot 2026-12-16 144654" src="https://github.com/user-attachments/assets/9f8cd0a2-cbbd-4760-bc5e-874e4a002cf0" />
The ambient shader helps create a more realistic lighting in the game scene by emitting light to objects from reflections of light off other objects. The shader is very basic as it takes the texture and multiplies it by the base Colour.
