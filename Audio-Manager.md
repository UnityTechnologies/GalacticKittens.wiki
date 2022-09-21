The script controls all the audio from the game. For the background music, there is a simple fade effect on changing between the two backgrounds.

If you want to play a sound effect, just call the `AudioManager.Instance.PlaySound(...)` function, passing in the desired audio clip and a volume level with a default volume of `1.0` (*on a scale from 0.0 to 1.0*), which is the max level:
```C#
public void PlaySoundEffect(AudioClip clip, float volume = 1f)
{
    m_sfxSource.PlayOneShot(clip, volume);
}
```
This class is `persistent singleton` that gets initialized on the `Menu` scene in the project:
![AudioManagerOnMenuScene](https://user-images.githubusercontent.com/50964911/176001708-ebd3f4b6-8f99-4235-ba92-0e1f8bf0e401.png)

In case it is needed to change the background music, the max music volume, or other audio/music settings, modify them in this scene:
![AudioManagerOnHeirarchy](https://user-images.githubusercontent.com/50964911/176001764-1a9e98c4-53ff-45c4-a30f-7b89955b9d4c.png)