# [BETA] OFFICIAL GWATER DOCUMENTATION #
This wiki page covers the GWater functions, what you should use, and what you shouldn't!  
To use a function, call it from the "gwater" table like so:  
`local radius = gwater.GetRadius()`

NOTE: All of the GWater functions below only exist on the clientside.  
If you want to use them from the serverside, you will need to use networking!  
  
Format:  
(return type) (function name)(arguments and their types)  
  
Type guide:  
`float` - non-whole number, ex. 1.2341 or 0.452  
`int` - whole number, ex. 64, 128, 36  
`Vector` - a vector with its x, y, z components  
`table` - a Lua table
  
## int gwater.ParticlesNear(Vector pos, float radius)
Returns the amount of particles at `pos` within `radius` units.

## table gwater.GetData()
Returns a table containing the position of every particle.
(This is expensive due to how large the table can be! Use this sparingly.)

## gwater.RemoveAll()
Removes every single particle, and sets the particle count to 0.

## gwater.SetRadius(float radius)
Sets the radius of all particles to `radius`.  
Due to the way Nvidia's FleX library works, all particles share the same radius.

## gwater.CleanLostParticles()
Cleans particles falling into the void

## gwater.DeleteSimulation() 
Cleans all internal data buffers and invalidates the water simulation.  
Preferably, you shouldn't use this, unless you're running this just before the game closes.

## gwater.SpawnParticle(Vector pos, Vector vel)
Spawns a particle at `pos` with `vel` velocity.

## gwater.SpawnCube(Vector pos, Vector rsize, float apart, Vector vel)
Spawns a cube of water at `pos`. `rsize` is the size of the cube in particles, `apart` is the distance in units between particles, and `vel` is their velocity.  
(This is different from SpawnCubeExact! Look at the very bottom for examples.)

## gwater.SpawnCubeExact(Vector pos, Vector rsize, float apart, Vector vel)
Spawns a cube of water at `pos`. `rsize` is the size of the cube in particles, `apart` is the distance in units between particles, and `vel` is their velocity.  
(This is different from SpawnCube! Look at the very bottom for examples.)

## gwater.SpawnSphere(Vector pos, Vector radius, float apart, Vector vel)
Spawns a sphere of water at `pos` with radius `radius`, particles being `apart` units apart from eachother with a velocity of `vel`.

## gwater.Blackhole(Vector pos, float radius)
Removes all particles within `radius` units of `pos`.  
In a future update, this will return the amount of particles that were removed.    
(This is slightly expensive, because it loops through all particles.)

## gwater.ApplyForce(Vector pos, Vector vel, float radius, bool linear)
Applies a force `vel` to particles within `radius` units of `pos`, `linear` determines if the force is weaker the further it is from `pos`.  
(This is slightly expensive, because it loops through all particles.)

## gwater.ApplyForceOutwards(Vector pos, float force, float radius, bool linear)
Applies a force outwards to all particles within `radius` units of `pos`. The higher the `force` value, the harder it is pushed from that origin.  
This can be used to simulate an explosion's impact to all the surrounding particles.  
(This is slightly expensive, because it loops through all particles.)

## gwater.SetConfig(String param, float num)
Changes the value of the simulation parameter `param` to `num`.
(NOTE: The parameter name is case-sensitive!)
List of available params:  
"viscosity"  
"drag"  
"dissipation"  
"damping"  
"sleepThreshold"  
"maxSpeed"  
"maxAcceleration"  
"adhesion"  
"cohesion"  
"surfaceTension"  
"solidPressure"  
"vorticityConfinement"  
"gravityX"  
"gravityY"  
"gravityZ"  
"windX"  
"windY"  
"windZ"  
"dynamicFriction"  
"staticFriction"  
"particleFriction"  

## float gwater.GetConfig(String param)
Returns the value of the simulation parameter `param`.
(See list above for available parameters)

## gwater.GetModuleVersion()
Returns the version of the currently loaded module.

## gwater.SetTimescale(float time)
Sets the simulation time multiplier, in range of 0 to infinity (don't actually use infinity though lol)
(This is similar to host_timescale)

## gwater.AddClass(String class)
Adds a class to the allowed collision group.
Default allowed collision classes include:
`prop_physics`
`gwater_sink`
`gwater_shower`
`gwater_fountain`
`gwater_blackhole`
`gwater_bathtub`

## gwater.SetGravity(Vector dir)
Sets the simulation gravity to direction `dir`

## Vector gwater.GetGravity()
Returns the simulation gravity in form of a directional vector.
  
  
***

  
# DEPRECATED / INTERNAL FUNCTIONS (They exist, but you probably shouldn't use them)

## int gwater.RenderParticles()
This function renders all of the particles and returns the total amount of particles rendered.  
(You shouldn't use this, as it is used already by the addon)

## bool gwater.AddConvexMesh(Table verts, Vector boxMin, Vector boxMax, Vector pos, Angle ang)
Creates a collision mesh for flex to use, returns true if successful.  
You really shouldn't use this, as it can easily lead to crashing and collision issues if misused.  
The addon takes care of this for you, automatically adding and removing meshes in the correct order and configuration.

## bool gwater.AddConcaveMesh(Table verts, Vector boxMin, Vector boxMax, Vector pos, Angle ang)
Creates a collision mesh for flex to use, returns true if successful
(See above function, it applies here)

## gwater.SetMeshPos(Vector pos, Angle ang, int ID)
Sets collision mesh `ID` at `pos` and with rotation `ang`
(0 will always be the world, so if you want to do a little trolling, go ahead and `gwater.SetMeshPos(VectorRand(-10, 10), Angle(), 0))`.

## gwater.RemoveMesh(int id)
Removes a mesh from FleX, this will break everything if used incorrectly  
(Although you shouldn't use it anyway, the addon handles that)

## gwater.SetExtraConfig(String param, int id)
This is currently useless.  
Its purpose is to configure things about the simulation such as its FPS, but there is little use for it currently.

## gwater.GetExtraConfig(String param)
(See above function)



--- EXAMPLES ---

## EXAMPLE OF SETCONFIG
This sets the viscosity of the water to 10.
gwater.SetConfig("viscosity", 10)


## EXAMPLES OF SPAWNCUBE AND SPAWNCUBEEXACT:
1. `gwater.SpawnCube(pos, Vector(2, 2, 2), gwater.GetRadius(), Vector())`
2. `gwater.SpawnCubeExact(pos, Vector(2, 2, 2), gwater.GetRadius(), Vector())`
(Vector(2, 2, 2) is the size)  
(Vector(1, 1, 10) would spawn a rectangle with 1x1 size and 10 units tall)  
(x is the center, o is particles created from func)

1. spawned like a radius, 2 units from origin  
ooooo  
ooooo  
ooxoo  
ooooo  
ooooo  

2. cube is spawned with exact size of 2x2x2  
oo  
xo  



## SIMPLE EXAMPLE
```lua
--Spawns a constant viscous liquid at your position  
gwater.SetConfig("viscosity", 50)  
hook.Add("Think", "lol", function()  
	gwater.SpawnParticle(LocalPlayer():GetPos(), Vector())  
end)  
```