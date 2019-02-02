// in this we are going to crate a landing area prefab.
// also we are going to use the flare particle effectand set the game to start at dusk.
// also we are going to make the player to deploy the flare.
in (Player.cs)

public GameObject landingAreaPrefab;

void DropFlare ()
{
  Instantiate (landingAreaPrefab, transform.position, transform.rotation);
}