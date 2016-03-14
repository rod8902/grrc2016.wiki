bzr branch lp:~psyke83/+junk/pulseaudio-equalizer

버그1
환경변수잡아서 pulseaudio-equalizer/usr/bin/pulseaudio-equalizer 그냥 실행되게
$ export PATH=$PATH:<install-path>/pulseaudio-equalizer/usr/bin <br/>
버그2
아이콘버그 아이콘 아무거나 만들어서 바꿔치기     

실행순서                 
1. pulseaudio 실행 hyunju1@ubuntu:~$ pulseaudio -C             
2. hyunju1@ubuntu:~$ pulseaudio-equalizer enable                
3. python pulseaudio-equalizer.py              


ladspa plugin       
http://askubuntu.com/questions/43950/how-can-i-apply-a-ladspa-plugin-to-a-pulseaudio-stream                 
http://tap-plugins.sourceforge.net/               
https://www.ab9il.net/software-defined-radio/software-audio-processing.html                  
http://users.suse.com/~mana/alsa090_howto.html                

ladspa plugin tap_pitch                           
git clone https://github.com/tomszilagyi/tap-plugins.git          
README 보고 하면 됌ㅇㅅㅇ 매우 간단   