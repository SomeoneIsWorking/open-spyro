# Camera view axes

World space is z-up. The camera matrices `BuildCameraViewMatrix` (`0x80033C50`) writes act on the
offset of a world point from the camera position (`0x80076DF8`) taken as `(-dy, -dz, dx)` and shifted
right by 2 (near view units):

- the terrain sphere test loads IR1 = cam.y - y, IR2 = cam.z - z, IR3 = x - cam.x;
- the paired actor renderer (`0x80023AC4`) places its model centre the same way.

The view matrix is Pitch(rows 1, 2) · Yaw(rows 0, 2) · Roll(rows 0, 1) of the halfwords at
`0x80076E1C` (roll), `0x80076E1E` (pitch) and `0x80076E20` (yaw). With yaw 0 its row 2, the view's
forward axis in the turned space, is (-sin p · sin r, sin p · cos r, cos p). The projection matrix at
`0x80076DD0` is that matrix with row 1 scaled by 0x140/512, so it is not orthonormal.

`g_anWorldLightDirVec[0..2]` (default {-0x9D5, -0x99A, -0xB20}) is a world direction in the same
z-up space: the moby and sprite shading's light comes along it, from a sun about 39 degrees up.
