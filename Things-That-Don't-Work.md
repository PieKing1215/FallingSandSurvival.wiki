# Things That Don't Work
This list is almost certainly incomplete
<br>
* World/Chunk saving is currently disabled since it hasn't had an optimization pass.
* ~The Chisel tool hasn't been updated for the new RigidBody system yet, so it crashes.~ (Functionality removed, see commit [b7b8aad](https://github.com/PieKing1215/FallingSandSurvival/commit/b7b8aad473e984045e7000db643f0c8707e0e90e))
* The Container tool breaks when dropped and picked up again.
* Particles don't land on RigidBodies like they should.
* Multiplayer is **EXTREMELY** far off and not remotely functional, despite the appearance of the "ip:port" and "connect" inputs.
* The liquid simulation is terrible and needs to be rewritten.
* The temperature system is terrible and needs to be rewritten.
* General instability (random crashes for no particular reason)