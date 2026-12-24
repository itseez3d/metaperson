---
sidebar_label: 'Export to VRChat'
description: "Export a 3D character from MetaPerson Creator as a ready-to-upload VRChat avatar with lip sync, blinking, eye movement and optional face tracking."
slug: /export_to_vrchat
---
# Export to VRChat

MetaPerson Creator exports **Humanoid characters** as **VRChat avatars**. You download a Unity package with the avatar already set up, import it into a VRChat project, and upload it.

![A MetaPerson Creator character in VRChat](./img/vrchat_avatar.jpg)

These features work without any extra setup:

* **Lip sync**: the mouth follows your voice.
* **Blinking** and **eye movement**.
* **Body animation**: movement, gestures and emotes.
* **Face tracking** (optional): your facial expressions drive the avatar's face.

### Before you start

You need:

* A Windows PC with [VRChat](https://vrchat.com/home/download) and [VRChat Creator Companion](https://vrchat.com/download/vcc). Creator Companion installs the right version of Unity and the VRChat SDK.
* A VRChat account. A Steam, Meta or Viveport account can't upload avatars, so link it to a VRChat account first.
* The **New User** trust rank or higher to upload. With the **Visitor** rank you can still test the avatar on your computer.

:::note

Export to VRChat is available for Humanoid characters with a facial rig. Avatars created from a selfie and generic 3D models can't be exported to VRChat.

:::

### Export the character

1. In [MetaPerson Creator](https://metaperson.avatarsdk.com), choose **Create a 3D model**, then **Create a humanoid character**, and generate the character. If you already have one, open it from **My library**.

2. Click **Facial Rig** and add the rig. A new model with the rig appears in **My library**.

3. Open the model with the rig and click **VRChat** in the top right corner.

![VRChat button in the model viewer](./img/vrchat_button.png)

4. Turn on **Face tracking** if you plan to use it, and click **Export**. See [Face tracking](#face-tracking) for details.

![Export to VRChat dialog](./img/vrchat_export_dialog.png)

5. Unzip the downloaded archive. It contains the `model.unitypackage` file.

### Import it into Unity

1. In Creator Companion, create a new project from the **Avatar** template and open it.

2. In Unity, select **Assets > Import Package > Custom Package...**, choose `model.unitypackage`, and click **Import**.

3. In the **Project** window, open `Assets/AvatarSDK/MetaPersonCreator`. Each exported avatar has its own folder there.

4. Drag the `MetaPerson_...` prefab from this folder into the **Hierarchy** window.

![Avatar prefab in the Unity scene](./img/vrchat_unity_scene.png)

The avatar is ready. You don't need to change anything in its **VRC Avatar Descriptor**.

### Test and upload

1. Select **VRChat SDK > Show Control Panel** and sign in with your VRChat account.

2. Open the **Builder** tab. Enter a name, choose the content warnings if they apply, and set the visibility. Only you can use a **Private** avatar.

3. Add a thumbnail: click **Select Image** to choose a file or **Capture In Scene** to take a picture in Unity.

![Builder tab of the VRChat SDK control panel](./img/vrchat_sdk_builder.png)

4. To try the avatar first, set **Build Type** to **Build & Test Your Avatar** and click **Build & Test**. In VRChat, the avatar appears in the **SDK Test Avatars** section of your avatars list. Nobody else can see it.

5. To upload the avatar, set **Build Type** to **Build & Publish Your Avatar Online** and click **Build & Publish**.

6. When the upload finishes, click **See it on the VRChat Website**.

![Upload Succeeded message in the VRChat SDK](./img/vrchat_upload_succeeded.png)

7. On the avatar's page, click **Change Into Avatar** to use it in VRChat. You can also edit the avatar's details and make it public on this page.

![Avatar page on the VRChat website](./img/vrchat_website.png)

To check lip sync, blinking and eye movement, stand in front of a mirror in VRChat and say something.

For more about the upload process, see VRChat's guide [Creating Your First Avatar](https://creators.vrchat.com/avatars/creating-your-first-avatar/).

### Face tracking

With **Face tracking** turned on, the avatar gets more blendshapes for the brows, cheeks, jaw, mouth and tongue. They are already connected to VRChat's face tracking.

VRChat can get your expressions from a camera or from a tracking app that supports OSC. To use a webcam, open **Tracking & IK** in the VRChat settings and turn on **Selfie Expression** in the **Camera Tracking** section. See [VRChat's face tracking documentation](https://creators.vrchat.com/avatars/face-tracking/) for the supported options.

Lip sync, blinking and eye movement don't need this option. If you don't use face tracking, leave it off to keep the avatar lighter.

### PC and mobile

The package is made for **VRChat on PC**. The avatars have about 32,000 triangles, which is around the limit between the **Excellent** and **Good** [performance ranks](https://creators.vrchat.com/avatars/avatar-performance-ranking-system/) for PC.

On Quest, Android and iOS the limits are much lower: more than 20,000 triangles is **Very Poor**, and VRChat hides these avatars by default. If you need an avatar with fewer triangles, contact us at support@avatarsdk.com.

### Troubleshooting

**There is no VRChat button.** The model has no facial rig. Add it with **Facial Rig**, then open the new model from **My library**.

**There is no VRChat SDK menu in Unity, or the prefab has missing scripts.** The project doesn't have the VRChat Avatars SDK. Create the project from the **Avatar** template in Creator Companion and import the package there.

**You can test the avatar but can't upload it.** Check that you signed in with a VRChat account and that your trust rank is **New User** or higher.

### Support

If you have issues or questions, contact the MetaPerson Creator support team at support@avatarsdk.com.
