## The win32-sound gem

The win32-sound gem interfaces with the sound API on MS Windows.

### Synopsis
```
require 'win32/sound' # Or, require 'win32-sound'
include Win32

# Play a wav file
Sound.play("somefile.wav")

# Play a system sound
Sound.play("SystemAsterisk",Sound::ALIAS)

# Get the current volume of the waveform-audio output device.
p Sound.volume.join(", ") # left channel, right channel
```


