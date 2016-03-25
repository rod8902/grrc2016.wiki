After run pacmd ... <br/>
## Command
list-modules <br/>
unload_module [index_module]

## Format
**load-module module-ladspa-sink sink_name=<yourname> master=<sinkname> plugin=<plugin> label=<label> control=<option1>,<option2>,[...]**

How to know <sink_name>?
list-sinks 


## Examples 
load-module module-ladspa-sink sink_name=ladspa_out master=alsa_output.pci-0000_00_1b.0.analog-stereo plugin=tap_pitch label=tap_pitch control=-12,-50,-90,0
<br/><br/>
load-module module-ladspa-sink sink_name=ladspa_out master=alsa_output.pci-0000_00_1b.0.analog-stereo plugin=tap_vibrato label=tap_vibrato control=0,0,-90,-90
<br/><br/>
load-module module-ladspa-sink sink_name=ladspa_out master=alsa_output.pci-0000_00_1b.0.analog-stereo plugin=tap_vibrato label=tap_vibrato control=30,20,20,20
<br/><br/>
load-module module-ladspa-sink sink_name=ladspa_out master=alsa_output.pci-0000_00_1b.0.analog-stereo plugin=tap_firlpf label=tap_firlpf control=500
<br/><br/>
pacmd load-module module-ladspa-sink sink_name=ladspa_low_pass master=alsa_output.pci-0000_00_1b.0.analog-stereo  plugin=cmt label=lpf control=500
## Log          
cat /var/log/syslog* | grep -i pulse
