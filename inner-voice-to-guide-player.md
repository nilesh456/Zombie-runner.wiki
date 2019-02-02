this we are going to use the techniques called inner voice to guide the player
// and then use thid techniques to trigger at the right time.

// first we have to give the player some time to call the helicopter.
// as the player is colliding regulary with the tree and the script is also acting that way.
in (ClearArea.cs)

void Update ()
    {
        timeSinceLastTrigger += Time.deltaTime;
        if (timeSinceLastTrigger > 1f && Time.realtimeSinceStartup > 10f)
        {
            SendMessageUpwards("OnFindClearArea");

        }
    }

// here the player need to access to the various different sounds.
// in that we are having a multiple audiosources which are attached to the player.
// now the main concept is that how to know that which audio source can be use for which component.
// for knowing that efficiently we have to go through the priority and set the priority of each audio source accordingly.
// for that firstly we have to set the set the priority for our fps controller script so that he can verify that which audio source he has to refer while playing the game.
in (FPSController.cs)

void Start()
{
  AudioSource[] audioSources = GetComponents<AudioSource>();
  foreach (AudioSource audioSource in audioSources)
  {
    if (audioSource.priority == 128)
    {
      m_AudioSource = audioSource;

    }
  }
}

in (Player.cs)

public AudioClip whatHappened;

private AudioSource innerVoice;

vois Start()
{
  AudioSource[] audioSources = GetComponents<AudioSource>();
  foreach (AudioSource audioSource in audioSources)
  {
    if (audioSource.priority == 1)
    {
      innerVoice = audioSource;

    }
  }
  innerVoive.Clip = whatHappened;
  innerVoice.Play();
}