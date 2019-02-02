// we want the player to respawn in different palces.
// so what game object is responsible for redspawning, so in this project we are going to stick at object oriented as possible.
// the slight challenge in spawning the player is its a very non physical idea.
// what is really responsible of respawning the player, we don't have to get in the scene and dying suddenly.
// so we are going to make a player script oin our fps controller (Playee.cs)

// adding a empty game object as (Player Sapwn Points) and then adding child in it (Spawn Points) to make our player spawn at different palces so selected or cordinated at all tghese spawn points.

public Transform playerSpawnPoints;      
// which is simply the parent of the SpawnPoints.
public bool reSpawn = false;       


private Transform[] spawnPoints;
private bool lastToggle = false;

void Start ()
{
  spawnPoints = playerSpawnPoints.GetComponentsInChildren<Transform>();      
// here we need to find the spawn points by looking at the playerspawnpoints component we have added in our inspector pane.
// and then we are looking at the children of the component added in the palyerspawnpoints.
// and by looking at the component in hirarchy the component has only got his child.
// now we want to know what we are looking for is the type of component he have.
// and the tranform is the component attached to the children.
// now its entirely clear that the only thing it will return is the playersapwnpoints.

}

// then we want to have a reSpawn Method 

private void Respawn ()
{
  int i = Random.Range(1, spawnPoints.Length);          
// as we have tested the matrix is loaded the child in the 2 row after counting the parent itself.
// because the top end of the length is exclusive rather that inclusive.                    
  tranform.position = spwanPoints[i].tranform.position; 
   // now we want to set the transfoerm object of the player to one of the spwan points transform.
}


void Update ()
{
  if (lastToggle != reSpwan)
  {
    Respawn ();
    reSpawn = false;
  }
  else 
  {
    lastToggle = reSpwan;

  }


}
