this we are going to know about earth's orbit.
// we are going to use simple earth scale parameter to code the day night cycle.
// so we are going to create a script in the directional light for the daynight effect.(DayCycle.cs)

[tooltip ("number of minute per second, try it 60")]
public float minutePerSeconds;

private Quaternion startRotation;

void Start ()
{
  startRotation = transform.rotation;

}

void Update ()
{
  float angleThisFrame = Time.deltatime / 360 * minutPerSeconds;                      
// without the time it is the frame independent which is divided by 360 degrees 
  transform.RotateAround (transform.position, Vector3.forward, angleThisFrame);

}
