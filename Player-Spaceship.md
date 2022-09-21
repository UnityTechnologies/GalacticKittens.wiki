There are four main characters to choose from:
<table>
  <tr>
    <th>
      <img src="https://user-images.githubusercontent.com/50964911/176002486-aaa420a6-a551-40b2-9d6d-4b968d6abbea.png"/>
    </th>
    <th>
      <img src="https://user-images.githubusercontent.com/50964911/176002642-e933b53f-15b0-4e97-ad91-b5b7a1440f5d.png"/>
    </th>
    <th>
      <img src="https://user-images.githubusercontent.com/50964911/176002731-de848586-38e3-4e32-93fb-0e2d21cb4602.png"/>
    </th>
    <th>
      <img src="https://user-images.githubusercontent.com/50964911/176002939-fd986cdb-8d70-41d8-a55f-948e9ed570ca.png"/>
    </th>
  </tr>
  <tr>
    <th>
      <p style="text-align:center;">Kat</p>
      <img src="https://user-images.githubusercontent.com/50964911/176003046-a7a70a4f-eed6-4047-bacd-11ed92b2df10.png"/>
    </th>
    <th>
      <p style="text-align:center;">Dante</p>
      <img src="https://user-images.githubusercontent.com/50964911/176003136-7b5aa82f-5bf2-48bd-8160-91ebf485cd9c.png"/>
    </th>
    <th>
      <p style="text-align:center;">Sabrina</p>
      <img src="https://user-images.githubusercontent.com/50964911/176003211-7bac6b6a-7323-4dfd-abf4-4db2d181d6d5.png"/>
    </th>
    <th>
      <p style="text-align:center;">Muyu</p>
      <img src="https://user-images.githubusercontent.com/50964911/176003281-cbbdfdc3-8f92-4c2d-8ed0-0805b12319dd.png"/>
    </th>
  </tr>
</table>

Because of this, we create a scriptable object for setting the data of every character, in this system you can create more characters or edit the ones created:
![DataFolder](https://user-images.githubusercontent.com/50964911/176002157-87df3bbc-1ebf-40b2-87cd-a07fecce57fb.png)

<br>

The player ship has different values that can be modified from the inspector:
![PlayerVariants](https://user-images.githubusercontent.com/50964911/176002234-3a11af57-8acf-4a1e-8e81-f6f255f69015.png)

### Data
* `Character sprite`: Sprite used on the selection screen

* `Character ship sprite`: Sprite of the ship use on the selections screen
  
* `Icon sprite`: Sprite use on the health UI

* `Icon death sprite`: Sprite use on the health UI when dead

* `Character name`: Name of the character

* `Spaceship prefab`: Spaceship prefab use in the gameplay scene

* `Spaceship score prefab`: Prefab use on the victory/defeat screen

* `Color`: Color to identify the character use on different UI and effects

* `Dark color`: Alternative color to identify the character used on different UI and effects.

### Client Info
* `ClientId`: id of the client who selected this character

* `PlayerId`: Player id of this character can only be (1,2,3 or 4)

* `IsSelected`: A boolean to check if this character is selected

### Score
* `Enemies destroyed`: Number of enemies this character destroyed during the game session

* `Power ups used`: Number of power ups the player used during the game session

<br>

And you can create a new spaceship file by clicking on :`Assets/Galactic Kittens/Character Data` from the editor main toolbar or `Create/Galactic Kittens/Character Data` by right-clicking on the project window.