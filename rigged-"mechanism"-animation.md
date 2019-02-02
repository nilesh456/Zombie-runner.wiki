// in this we are going to introduce the unity mechanim system/animation system for bipeds or humanoids or something.
// and exploring how ethan is constructed and finding the rigging and muscle tools in ethan.

// we are going to see how our ethan(Zombie) works or behave accordingly.
animator-> avtar-> double click to open the components of the avatar and see how it works by clicking on configure avatar.
// ethan is consist of a set of bones which is defined by the set of transform.
// and there is a hirarchy of bones connected with all the ststem of the ethan.
// when this character is setup all these transform is defined the bones and the ouside is defined by the mesh renderer.
// which gives the unity to understand how this humanoid character is rigged or he has the bones realted to all of these different position.
// other thing that have the avtar is the muscle tab what it does is to allow us to define the movement of the grops of muscle around it.
// and the other thing that can be done is that we can customize them side by side that can allow us restrict some movement around the group of muscles.
// its a pretty cool system that understands basically the summary, that how bones are connected together right across the boby and how the muscle movement are restricted.

// other thing that our avtar consist is the fundamental top level construction what he has as the primary inspector is the root.
// under that fundamental level he has a body(Skined mesh renderer) which is different to a normal mesh renderer because it automatically distord the mesh.
// when the thing like arm or any joint moves which is basically use to create when the avtar has a clothing or skin on the outside.
// and takes ethan body as a mesh and also ehtanhibs as its root bone as another parameter.
// and things he also got is the set of glasses which is also kind of sepfrate from the skinned mesh renderer.
// the benifit of having a skinned mesh renderer on the glasses is that if we are to increase the head size of the ethan that it automatically adjust the glasses accordingly.

// and the other object he got is the skeleton which is just the hirarchy of transform under it.
// but these transform define the bone position, rotation, and even scales.
// the purpose of this hirarchy is to completely define the ethan skeleton.


 --- exploring humanoid animation