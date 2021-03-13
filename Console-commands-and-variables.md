This page describes the different console commands and console variables players and servers can use to customize the Lightsabers.

Console Command | Arguments | Realm | Info
------------ | ------------- | ------------- | -------------
`rb655_select_force` | `<number>` | Client | Directly selects the Force Power at given slot
`rb655_select_next` | `1/-1` | Client | `1` Selects the Force Power at the next slot, `-1` selects the Force Power at the previous slot.

Console Variable | Default | Realm | Info
------------ | ------------- | ------------- | -------------
`rb655_lightsaber_hud_blur` `1/0` | 0 | Client | Enables the fancy blur effect on the Lightsaber SWEP HUD. It **will** kill your FPS
`rb655_lightsaber_hiltonbelt` `1/0` | 1 | Server | Show the Lightsaber hilt on player models belt if you holster your Lightsaber
`rb655_lightsaber_infinite` `1/0` | 0 | Server | Enables infinite Force
`sbox_maxent_lightsabers` `<number>` | 2 | Server | Server Lightsaber Entity limit
`rb655_lightsaber_allow_knockback` `1/0` | 1 | Server | Allow Lightsaber SWEP to knock players back when they are damaged by it
`rb655_lightsaber_disallow_custom_content` `1/0` | 1 | Server | If set to non 0, disallows custom content (model paths that are not in the tool options) to be used when loading settings from Sandbox tool