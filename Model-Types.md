## `ARMOUR_STAND` and `SMALL_ARMOUR_STAND`
This type uses armour stands as the base entity. Entity yaw is used for y rotations, so they are interpolated. This can cause issues with some models, if you see jittering try `SMALL_ARMOUR_STAND_NO_INTERPOLATION`

## `ARMOUR_STAND_NO_INTERPOLATION` and `SMALL_ARMOUR_STAND_NO_INTERPOLATION`
This type also uses armour stands, but the entity does not rotate for yaw. Instead, the head rotation is set. This means that yaw is not interpolated.

## `SMALL_ZOMBIE` and `ZOMBIE`
This type uses zombies as the base entity. Both yaw and pitch are interpolated, but there is no roll, meaning rotations on the Z axis won't work. Models will only work if they are designed for this type.