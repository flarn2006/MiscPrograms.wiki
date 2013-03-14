`playnotes.c` is a small program which plays a string of notes given on the command line. The syntax is simple: letters `A` through `G` (uppercase or lowercase) represent notes, `+` and `-` go up and down octaves respectively, and any other character (I typically use `.`) will pause for the length of one note. The length of each note in seconds can be specified in an additional command line parameter. Feel free to add more.

To try these examples, just use the entire string as the command line parameters for `playnotes`:

### _The Elder Scrolls V: Skyrim_ theme song
    fef...fef...feg.f.e.d...dcd...dcd...cde.f.c.d...fef.f.fga.a.a+c-g.g.fed...dcd...dcd...cde.f.c.d 0.15

### Rick Astley - Never Gonna Give You Up ("Rickroll")
    cdfda..a..g.....cdecg..g..f..ed.cdfdf...g.e..dc...c.g...f.......cdfda..a..g.....cdec+c-...e.f..ed.cdfdf...g.e..dc...c.g.f.f 0.125

### Unnamed...sounds like a retro ringtone of some kind

    ++cegecege-fa+c-afa+c-agb+d-gb+dg-b+cccc 0.05

### European siren ;-)

    +ecececec 0.6