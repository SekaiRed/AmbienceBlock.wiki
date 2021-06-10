Fusing is available when the sound type is set to music, this allow blocks with the same musics (intros and outros included) to transfer ownership between them instead of playing over each other.<br />
Most of the sound options are adopted from the closest block, if they're equally close it's just the internal order.<br />
The only data unaffected by this is the sound's volume and pitch, volume is summed between all fusable blocks while pitch is averaged.<br />
_Coming later : some other pieces of data will be preserved like priority to allow for more fancy setups._
## Usage
This can be used to play a music over a distance longer than what render distance could allow without stopping the sound.<br />
It also allows for some [advanced uses](https://github.com/SekaiRed/AmbienceBlock/wiki/Seamless-Music).