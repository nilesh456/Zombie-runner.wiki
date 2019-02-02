a concept about how much area the helicopter need to land on the surface.
// and what we want to happen is that when the player the clear area we want to send the message to up in the hirarchy.
// to anything anoue it like in this case is the player and player will decide to call the helicopter.
// so we are going to connect the player script to the helicopter through the inspector.
// we are going to to set the helicopter miles away so that it would take some time to reach to the player.
// the exact moving spped of helicopter is 100 knots which is equal to the 50m so we will send the helicopter to 9000m away in z axis.
now in Helicopter.cs

private RigidBody rigidBody;

void start ()
{
  rigidBody.GetComponent<RigidBody>();

}

Public Void Call ()
{
  if (! called)
  {
    called = true;
    Debug.Log ("Helicopter called ");
    audioSource.clip = callSound;
    audioSource.Play();
    rigidBogy.velocity = new Vector3 (0,0,50f);
  }
}

// now the helicopter is all set up to be called but how to call the helicopter to us.

in Player.cs

public Helicopter helicopter;

void OnFindClearArea ()
{
  Debug.Log ("Found clear area in player");   
// now we just got a method which can be called from somewhere else 
// it is a broadcast that is going to call this method.

  helicopter.call ();
}

on ClearArea.cs

void Update ()
{
  under if ()
  {
    SendMessageUpwards ("OnFindClearArea");                
// it is going to broadcast the method name.
// its goping to look on every ancistor that which object is having this method (OnFindClearArea).

  }
}