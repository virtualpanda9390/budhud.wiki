## VTF
#### You will need an image (png, jpg, etc.) to vtf converter
  - ##### Desktop App (Windows)
  - http://nemesis.thewavelength.net/index.php?c=238#p238 (Most versatile)
  - ##### Online (Windows, OSX, Linux)
  - https://mishcatt.github.io/VTF-Editor/ (Allows some control of texture format, sampling and compression)
  - https://tf.heybey.org/vtfconv/
  - https://sprays.tf/

##### VTF Settings: "mipmaps" and or "level of detail (LOD)" should be disabled if available

## Steps
##### 1. Edit `/budhud/scripts/chapterbackgrounds.txt` to enable the other background files
```
"chapters"
{
	1	"background_upward"
	2	"background_2fort"
	3	"background_gravelpit"
	4	"background_mvm"
}
"BackgroundMaps"
{
	1	"background_upward"
	2	"background_upward"
	3	"background_upward"
	4	"background_upward"
}
```

##### 2. Populate `/budhud/materials/console/` with 4 vtf backgrounds and their `_widescreen` clones. Once done the folder will contain these files:
```
background_2fort.vtf
background_2fort_widescreen.vtf
background_gravelpit.vtf
background_gravelpit_widescreen.vtf
background_mvm.vtf
background_mvm_widescreen.vtf
background_upward.vtf
background_upward_widescreen.vtf
```


#### notes
- Only the `chapters` section seems to need to be changed for multiple backgrounds. `BackgroundMaps` seems to have no effect
- I was unable to get arbitrary names or amount of backgrounds to work. Only (background_upward, background_2fort, background_gravelpit, background_mvm)

