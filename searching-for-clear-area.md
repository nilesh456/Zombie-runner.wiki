this we are going to search for a clear which can be used to tigger the helicopter area to be landed.
// here we are going to create a empty game object in the player so that the player will keep track of the clear area.
// the trigger points for searching the clear area is that the collider is not being colliding with any other collider for some time period.
// this will trigger the player that he has entered in the clear area and can now call the helicopter for perfect landing.
// for this we have create a empty game object under the player and have a script attached in this game object (ClearArea.cs)

public float timeSinceLastTrigger = 0f;       // here we want to check that is our player is contineously colliding with some collider or not.

void Update ()
{
  timeSinceLastTrigger += Time.deltatime;
  if (timeSinceLastTrigger > 1f)
  {
    debug.log ("Found the clear area");

  }

}

void OnTriggerStay ()
{
  timeSinceLastTrigger = 0f;
}

