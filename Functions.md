*TODO - Explain functions*

# Audio functions
### isPlaying()
`function isPlaying(){ 
  if(audio.duration > 0 && !audio.paused)
  return;
}
`
### play(clicked_id)
`
async function play(clicked_id) {
  isPlaying();
  setAudioDevice();
  audio.src = "../../../audio/" + clicked_id
  audio.play();
}
`
### stop()
`
function stop() {
  audio.pause();
  audio.currentTime = 0;
}`
## Set custom audio output
### getAudioDevices()
Function uses WebAPI for reading available user audio devices and filters to only include audio output.

### 

# JSON files
## Loading JSON files

## Saving JSON files

# Generating HTML
## Generation for buttons
## Generation for settings
## Generation for editing buttons
### Add new category
### Add new sound
