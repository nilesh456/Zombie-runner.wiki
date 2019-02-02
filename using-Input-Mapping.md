// in this we are to handle the unity input manager.
// create input for view zoom.(default v)
// create input for call helicopter.(default h)
// give both inputs basic 'placeholder' behaviour.

// the default v and h bacause the whole point in the input mapping is to allow the player to change the input binding of the player.
edit-> project settings-> input 

// now we want to create the script for the fps controller(camera) Eyes.cs 

private camera eyes; 
private float defaultFOV;                 
// in this we click a button and then we can zoom.
// whatever we are going to set the field of view in the inspector it is going to remind that so the designer can set the field view.
// and when we zoom in we want to go 1.5 times larger when it was before.

void start ()
{
  eyes = GetComponent <camera>();
  defaultFOV = eyes.fieldOfView

}


void Update ()
{
  if (Input.GetButton("Zoom"))
  {
    eyes.fieldOfView = derfaultFOV / 1.5f;
  }
  else 
  {
    eyes.fieldOfView = derfaultFOV ;
  }

}

// creating a new empty game object (helicopter) and adding a script to it (Helicopter.cs)

public AudioClip callSound;

private bool called = false;

void Update ()
{
  if (Input.GetButtonDown ("Helicopter") && !called)
  {
    called = true;
    Debug.log ("Helicopter called");
    audioSource.clip = callSound;
    audioSource.Play();
  }
}

 --- adding sound to the helicopter