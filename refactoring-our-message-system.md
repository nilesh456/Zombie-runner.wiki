in (ClearArea.cs)
private bool foundClearArea = false;

void Update ()
{
  if (&& !foundClearArea)
  {
    FoundClearArea = true;

  }
}

void onTriggerStay (Collider collider)
{
  if (collider.tag != "Player")
  {
    timeSinceLastTrigger = 0f;
  }

}

in (InnerVoice.cs)

public AudioClip whatHappened;
public AudioClip goodLandingArea;

private AudioSource audioSource;

void Start ()
{
  audioSource = GetComponent<AudioSource> ();
  audioSource.clip = whatHappened;
  audioSource.Play();
 
}

void OnFindClearArea()
{
  audioSource.clip = goodLandingArea;
  audioSource.Play ();

  Invoke ("Helicopter", goodLandingArea.length + 1f);

}

void Helicopter ()
{
  SendMessageUpwards ("OnMakeIntialHeliCall"); 
}

in (Player.cs)
Void OnFindClearArea ()
{
  Invoke ("DropFlare", 3f)
}

Void DropFlare ()
{
// drop a flare

}

in (RadioSystem.cs)

public AudioClip initialHeliCall;
public AudioClip initialHeliReply;

private AudioSource audioSource;

void Start ()
{
  audioSource = GetComponent<AudioSource>();
}

Void OnMakeInitialHeliCall ()
{
  print (name + "OnMakeInitialHeliCall")
  audioSource.clip = initialHeliCall;
  audioSource .Play ();

  Invoke ("InitialReply", initialHeliCall.length + 1f);
}

void InitialReply()
{
  audioSource.clip = initialHeliReply;
  audioSource.Play ();
  BroadcastMessage ("OnDispatchHelicopter");
}
