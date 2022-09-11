## Printer.cfg

`[delayed_gcode _INIT]`

`initial_duration: 1`

`gcode:`

`   _USER_VARIABLE`

   `_USER_VARIABLE_ATC`

   `_USER_VARIABLE_TOOL`

   `_CHECK_CONSITENT`

   `_EXECUTE_AT_INIT`

   `TOOL_CONNECT_DETECT`



  `{% set user_z_endstop_xy = [201.5,334.5] %}  ; z Endstop position insight left profile `

  `{% set user_probe_dock_pos = [27,329] %}     ; position of the dock`



`#####################################################################`

`      Automatic Tool Changer`

`#####################################################################`

`[include 3DProbe/*.cfg]`

`[include ATC/*.cfg]`

`#[include ATC/3DProbe/*.cfg]`

`[include ATC/Tools/*.cfg]`




***

## Probe_QGL.cfg
`[quad_gantry_level]`

`points:`

	`11,82`

	`11,242`

	`276,242`

	`276,82`

***

## Stepper.cfg
`[stepper_x]`

`position_endstop: 306`

`position_min: 0`

`position_max: 306 `


`[stepper_y]`

`position_endstop: 339 `

`position_min: 0`

`position_max: 339`


***

## Z_Calibration.cfg
`[z_calibration]`

`nozzle_xy_position: 201.5,334.5`
 
`switch_xy_position: 201.5,295 `

`bed_xy_position: 129.5, 174.5 `


***

## Moonraker.conf
`[update_manager client klipper_toolchanger]`

`type: git_repo`

`#primary_branch: tool-detect`

`path: ~/Klipper_ToolChanger`

`origin: https://github.com/ben5459/Klipper_ToolChanger.git`

`install_script: install.sh`

`is_system_service: False`

