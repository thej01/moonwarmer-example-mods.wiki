This is a list of *all* the GML API functions that Moonwarmer provides.

# NOTICE before using API functions...
> [!CAUTION]
> Before using any of these, it is *extremely recommended* that you check if Moonwarmer exists first.

You can check for Moonwarmer by doing *this* (you can store if moonwarmer exists in a global variable or something):
```gml
var moonwarmer = false;
if (script_exists("gml_GlobalScript_moonwarmer_version"))
    moonwarmer = true;
```

# Moonwarmer info functions
Functions related to information about the *last-imported mod's* Moonwarmer build.

## moonwarmer_version()

Simply returns the Moonwarmer version as a string. Example use:
```gml
if (moonwarmer_version() == "v5")
    show_debug_message("hooray!")
```

## moonwarmer_version_atleast(version)

Returns if the Moonwarmer version is at least equal to the inputted *string*. Example use:

```gml
if (moonwarmer_version_atleast("v1"))
   show_debug_message("The Moonwarmer version is atleast or newer-than v1.")
```

# Mod related functions
Functions related to *other moonwarmer mods imported into the data.win*.

## moonwarmer_mod_exists(mod_id)

Returns whether a mod with exists or not, from the `packageID`. Example use:
```gml
if (moonwarmer_mod_exists("github.shaderexample.thej01"))
    show_debug_message("Shader Example installed!")
```

## moonwarmer_get_mod_json(mod_id)

This function is powerful. It returns a *struct* generated from the original mod's `_moonwarmer.json` file. The input should be the `packageID` of the mod. 
Returns `noone` if the mod isn't found.

The struct contains the same keys and values as the `_moonwarmer.json` would. 

Note that that some fields in `_moonwarmer.json` are *optional*, here is what those fields contain at default.

```gml
{
    // Default values incase these aren't defined in _moonwarmer.json
    supportedPackageTypes: [],
    deltaruneVersion: noone,
    deltaruneVariants: ["fullgame"],
}
```

Also, `moonwarmer_get_mod_json()` comes with an extra sub-struct that isn't normally in `_moonwarmer.json`

The `_manifest` sub-struct contains information about how the mod was imported into the data.win

```gml
{
     _manifest:
     {
         // What Moonwarmer version the mod was imported with
         moonwarmerVersion: "vNum",
         // When the mod was imported into the data.win
         timeString: "Year-Month-Day-Hour-Minute-Second-Millisecond"
     }
}
```

Example usage of `moonwarmer_get_mod_json()`

```gml
var mod_json = moonwarmer_get_mod_json("github.shaderexample.thej01")
show_debug_message(mod_json.metadata.name) // Outputs: Shader Example Mod
if (mod_json.deltaruneVersion != noone)
   show_debug_message(mod_json.deltaruneVersion) // Outputs: 1.04

// The below output depends on how the mod was imported.
show_debug_message("This mod was imported with Moonwarmer version: " + mod_json._manifest.moonwarmerVersion)
show_debug_message("This mod was imported at: " + mod_json._manifest.timeString)
```

## moonwarmer_modcount()

Returns the total amount of Moonwarmer mods installed. Example use:

```gml
if (moonwarmer_modcount() >= 5)
   show_debug_message("wow, that sure is a lot of mods.")
```

## moonwarmer_get_all_mod_ids()

This function returns an array of all installed Moonwarmer mods in the data.win file.

Each array entry contains the mod's `packageID`

> [!IMPORTANT]
> The array is sorted from most recently imported -> least recently imported mods.

Example use:

```gml
var mods = moonwarmer_get_all_mod_ids()
var modcount = moonwarmer_modcount()

// Print all mod names backwards. So the order is least recently imported -> most recently imported mods
for (var i = modcount - 1; i >= 0; i--)
{
    var mod_json = moonwarmer_get_mod_json(mods[i])
    show_debug_message(mod_json.metadata.name)
}
```

## moonwarmer_mod_version_atleast(mod_id, version)

`mod_id` should be the `packageID` of the mod you want to check.

Returns if the mod's version is greater than or equal to the `version` string. Example use:

```gml
if (moonwarmer_mod_version_atleast("github.shaderexample.thej01", "v0")
   show_debug_message("This mod's id is atleast v0! Incredible.")
```

## moonwarmer_mod_deltarune_version_atleast(mod_id, version)

`mod_id` should be the `packageID` of the mod you want to check.

Returns if the mod's `deltaruneVersion` field is greater than or equal to the `version` string. 

Will also return `false` if `deltaruneVersion` is undefined in the `_moonwarmer.json` of the mod.

Example use:

```gml
if (moonwarmer_mod_deltarune_version_atleast("github.shaderexample.thej01", "1.04"))
   show_debug_message("This mod should be fully compatible with this version of DELTARUNE!")
```

# Helper Functions
These are Moonwarmer functions that do common tasks related to Moonwarmer mods

## moonwarmer_mod_split_id_array(mod_id)

Returns the `packageID` split by each period in an array. (This is literally just a basic `string_split` call.)

Example use:

```gml
var mods = moonwarmer_get_all_mod_ids()
var modcount = moonwarmer_modcount()
for (var i = 0; i < modcount; i++)
{
    var mod_array = moonwarmer_mod_split_id_array(mods[i])
    show_debug_message("mod website: " + mod_array[0] + " mod nameid: " + mod_array[1] + " mod author: " + mod_array[2])
}
```

## moonwarmer_mod_split_id_struct(mod_id)

Returns a struct where each section of the `packageID` is split into a field.

Heres what the struct will look like if the `packageID` was "github.exampleid.thej01`:

```gml
{
   hosted_url: "github",
   mod_name: "exampleid",
   mod_author: "thej01",
}
```

Example use:

```gml
var mods = moonwarmer_get_all_mod_ids()
var modcount = moonwarmer_modcount()
for (var i = 0; i < modcount; i++)
{
    var mod_struct = moonwarmer_mod_split_id_struct(mods[i])
    show_debug_message("This mod is hosted on the " + mod_struct.hosted_url + " website")
    show_debug_message("Its name is " + mod_struct.mod_name)
    show_debug_message("And it was made by " + mod_struct.mod_author)
}
```

## moonwarmer_timestring_split_array(timestring)

Splits a timestring from a mod's `_manifest` field into an array (again this is just `string_split`)

```gml
var mod_json = moonwarmer_get_mod_json("github.shaderexample.thej01`)
var split = moonwarmer_timestring_split_array(mod_json._manifest.timeString)

show_debug_message("Year: " + split[0])
show_debug_message("Month: " + split[1])
show_debug_message("Day: " + split[2])
show_debug_message("Hour: " + split[3])
show_debug_message("Minute: " + split[4])
show_debug_message("Second: " + split[5])
show_debug_message("Millisecond: " + split[6])
```

## moonwarmer_timestring_split_struct(timestring)

Splits a timestring from a mod's `_manifest` field into a struct.

Here's how the struct would look for a timeString `2025-02-15-06-42-53-562`

```gml
{
   year: "2025",
   month: "02",
   day: "15",
   hour: "06",
   minute: "42",
   second: "53",
   millisecond: "562",
}
```

Example use:

```gml
var mod_json = moonwarmer_get_mod_json("github.shaderexample.thej01`)
var split_struct = moonwarmer_timestring_split_struct(mod_json._manifest.timeString)

show_debug_message("Year: " + split_struct.year)
show_debug_message("Month: " + split_struct.month)
show_debug_message("Day: " + split_struct.day)
show_debug_message("Hour: " + split_struct.hour)
show_debug_message("Minute: " + split_struct.minute)
show_debug_message("Second: " + split_struct.second)
show_debug_message("Millisecond: " + split_struct.millisecond)
```