# [Naming and Location](https://learn.microsoft.com/zh-cn/minecraft/creator/reference/content/particlesreference/particlesintroduction?view=minecraft-bedrock-stable#naming-and-location)

Naming is same as Bedrock Edition

Location is not in the `particles` folder, but in the `particle_definitions` folder, and the path in your resource pack is like `./assets/<modid>/particle_definitions`

# [Materials](https://learn.microsoft.com/zh-cn/minecraft/creator/reference/content/particlesreference/particlesintroduction?view=minecraft-bedrock-stable#materials)

|Name|Description|
|---|---|
|terrain_sheet|Will change atlas from particle to block.|
|particle_sheet_opaque|Pixels will always be opaque.|
|particle_sheet_translucent|Same as `particle_blend`.|
|particle_sheet_lit|Same as `particles_alpha`.|
|custom|Useless.|
|no_render|As the name suggests.|
|particles_alpha|Same as Bedrock Edition.|
|particles_blend|Same as Bedrock Edition.|
|particles_add|It's unfortunately be same as `particle_sheet_translucent` now.|
|particles_opaque|Same as `particle_sheet_opaque`.|

# [Example effects](https://learn.microsoft.com/zh-cn/minecraft/creator/reference/content/particlesreference/particlesintroduction?view=minecraft-bedrock-stable#example-effects)
- particlestorm:golden_ball
- particlestorm:green_ring
- snowstorm:loading
- snowstorm:magic
- snowstorm:rain
- snowstorm:rainbow
- snowstorm:trail