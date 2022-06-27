In this document, we'll show you how to play Galactic Kittens from the Editor, and how to build it and play locally with multiple clients!

### **From the Editor:**

1. Open the project. You can start with the latest **Unity Editor ver. 2020.3**

2. Open the scene called `Bootstrap`. This scene sets up the [NetworkManager](https://docs-multiplayer.unity3d.com/netcode/current/components/networkmanager) Singleton.
<img src="https://user-images.githubusercontent.com/50964911/176005870-42d81c4c-e96a-4466-b8ba-78fe5aeaad01.png" style="width:70%;height:70%">

3. Play the scene.

4. Press any key on the title screen.

5. When you reach the main menu, click on the **HOST** button:
<img src="https://user-images.githubusercontent.com/50964911/176006014-a4bf80c8-5b6d-4cd6-a0d7-c3ffddd1f854.png" style="width:70%;height:70%">

6. Select a character, using the *A* or *W* keys and then press the spacebar or click on the **Ready!** button below:   
<img src="https://user-images.githubusercontent.com/50964911/176006090-0444954f-0950-4559-a4ae-70511f4a1f2d.png" style="width:70%;height:70%">

7. The game will automatically take you to the `Controls` scene, and then shortly after will transition to the main gameplay.
<img src="https://user-images.githubusercontent.com/50964911/176006156-4830513d-c40a-410c-b8b9-047669c9341b.png" style="width:70%;height:70%">

### **From a Build:**
1. Open the project. You can start with the latest **Unity Editor ver. 2020.3**

2. Open the build menu, by clicking on `File\BuildSettings...` on the main menu toolbar. Build the game as it is, by clicking on the `Build` button below:
<img src="https://user-images.githubusercontent.com/50964911/176006260-d8196c6b-e5c5-4fc3-9713-01d1360b6292.png" style="width:60%;height:60%">

3. Open the output executable, and play the game. Follow the same steps as running from the editor to play the game, starting at step **#4**.
<img src="https://user-images.githubusercontent.com/50964911/176006352-f3c84a39-9089-45c9-9567-e3d0deefef26.gif" style="width:50%;height:50%">

### **Testing Local Multiplayer:**

1. Build the game following the instructions above.

2. Open one instance of the game, and run it as the host, by clicking on the **HOST** button:
<img src="https://user-images.githubusercontent.com/50964911/176006418-7f0dca8f-71e7-4cec-a784-09b866c76a80.png" style="width:50%;height:50%">

3. Open another instance of the game, and run it as the client, by clicking on the **JOIN** button:
<img src="https://user-images.githubusercontent.com/50964911/176006496-551bb33d-ccc5-4ec3-9bdf-daf78fd4fa9b.png" style="width:50%;height:50%">

4. The client instance will now join the host's networked session! Now select a character on both running instances, and  click on the **READY!** button:
<img src="https://user-images.githubusercontent.com/50964911/176006570-6e7bb579-c43b-4d25-aaf8-5e134db41379.png" style="width:50%;height:50%">

5. Both instances will now automatically proceed to the gameplay stage, after displaying the controls:
<img src="https://user-images.githubusercontent.com/50964911/176006645-3bfdce90-a851-4880-88dd-5cc869921136.png" style="width:50%;height:50%">

6. You can try this with up to `4` concurrent instances!