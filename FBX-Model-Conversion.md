##  Importing

1. Navigate to the **01_PLACE AVATARS HERE** folder in the **Project** area.
2. Place the fbx model you want to convert in that folder.

![](https://i.imgur.com/lc1rRei.gif)

3. Click the **Rig** tab and make sure the **Animation Type** is set to **Humanoid**.

![](https://i.imgur.com/awkEZnq.gif)

4. Click **Configure** to open the Avatar Configuration.

![](https://i.imgur.com/h9W1Snm.gif)

5. Make sure all the finger bones are assigned properly.

![](https://i.imgur.com/tOABroE.gif)

6. Check that the **Jaw** bone is assigned to **None**.

![](https://i.imgur.com/7xDLg7A.gif)

7. Click **Apply** to save the changes.

![](https://i.imgur.com/pnYAxdJ.gif)

8. Click the **Materials** tab. Set the **Location** to **Use External Materials**, then click **Apply** to save the changes.

![](https://i.imgur.com/yB5mr9L.gif)

9. Drag the model into the scene and use the **Scale** tool to adjust the height.

![](https://i.imgur.com/B9xeirA.gif)

10. Drag the model back into the folder to create a prefab.

![](https://i.imgur.com/ySPoa4L.gif)

11. Click the **VRM0** tab in the top menu, then click **Export to VRM 0.x**. Click the **Make T-Pose** button, then click **Export**

![](https://i.imgur.com/rI5NunT.gif)

12. Delete the model left in the scene (the one named **"\/"** + **_the name of the original model_**).

![](https://i.imgur.com/yCzcgMQ.gif)

13. Navigate to the Data folder of your model inside the **Avatars** folder. Open the **Exported** folder, then drag the exported model into the scene.

![](https://i.imgur.com/RFK87lj.gif)

## Customization

1. Make sure the model is selected in the **Hierarchy**.
2. Use the **Eye Height** slider in the **VRoid Avatar Metadata** script to adjust the height of the camera. Make sure the eyes fall right between the 2 green lines.

![](https://i.imgur.com/aIcetjq.gif)

2. Use the **Voice** dropdown menu to set the voice the model will use. **Default** will use the gender the player selected during profile creation.

![](https://i.imgur.com/9TII5wU.gif)

3. Click **Overrides** and **Apply All** to save the changes.

![](https://i.imgur.com/bpMrIaj.gif)

## Springbones

You can add springbones to make objects sway, such as tails, hair, clothing, etc.

1. Hide the **Reference** object.

![](https://i.imgur.com/qdOBwDD.gif)

2. In the model hierarchy, click the **SpringManager** object.

![](https://i.imgur.com/2UqBupg.gif)

3. Navigate to the bones you want to add springbones to, in this case I will use the bones that form the cape.

![](https://i.imgur.com/9clm1Fd.gif)

4. Drag each bone to the **Root Bones** area in the **V Roid Spring Bone** script.

![](https://i.imgur.com/fc9G0vu.gif)

5. Navigate to the parts of the body that should collide with the cape, in this case the torso and the hips. 
6. Add a **V Roid Spring Bone Collider Group** script to each bone that should have a collider.

![](https://i.imgur.com/ruYyTkJ.gif)

7. Adjust the parameters on each collider.

![](https://i.imgur.com/LCacYub.gif)

8. Click on the **SpringManager** object and drag each collider you created to the **Collider Groups** area.

![](https://i.imgur.com/GKpLItR.gif)

9. Repeat the process for every springbone group you want to create.

![](https://i.imgur.com/ir5XhSL.gif)

10. Click **Overrides** and **Apply All** to save the changes.

![](https://i.imgur.com/Wd2eEEy.gif)

11. Turn on the **Reference** object.

![](https://i.imgur.com/4Dtjyzm.gif)

## Uploading (optional, but recommended)
You can upload the model to an online server that allows other players to see it even if they haven't downloaded it themselves. They still can't use it or save it if you haven't shared the file with them.
1. Make sure the model is selected in the **Hierarchy**.
2. Click the **VRM0** tab in the top menu.
3. Click **Upload**.
4. Wait for the process to finish, then click **Close**.

![](https://i.imgur.com/LdtP6vr.gif)
## Exporting
1. Make sure the model is selected in the **Hierarchy**.
2. Click the **VRM0** tab in the top menu.
3. Click **Export**.
4. Wait for the process to finish, then click **Close**.

![](https://i.imgur.com/tyUbNYS.gif)

5. The model will be copied to the folder you defined before (by default, it will be inside the **_Converted** folder in the **Avatars **folder).

![](https://i.imgur.com/byz02qm.png)

6. Copy the avatar file to the **Avatars** folder of the mod.

![](https://i.imgur.com/XxdNMR9.png)