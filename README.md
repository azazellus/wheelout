# wheelOut

A first-person 3D racing game inspired by WipEout, played with a wheelbarrow.

**Play it: https://azazellus.github.io/wheelout/**

| Key | Action |
| --- | --- |
| W, Up, Space | Thrust |
| A, D | Steer |
| Left, Right | Airbrakes |
| S, Down | Brake, or lift the nose in the air |
| C | Change camera |
| P, R | Pause, restart |
| M, N | Mute everything, or just the music |
| G | Settings |
| F | Full screen |

A gamepad works too: stick to steer, A to thrust, triggers for the airbrakes, Y for the camera and Start to pause. In the menus, A confirms and B goes back.

## Multiplayer

Up to six players can race in a private room. Choose **Multiplayer**, then **Create room**, and send friends the link or the five-character code. The host starts each race.

Browsers in a room connect directly to each other, introduced by the free [PeerJS](https://peerjs.com) service, so there is no game server to run. Players in a room can see each other's network address, and the room closes when the host leaves.
