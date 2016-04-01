###설치

참조사이트                    
https://github.com/overtone/overtone/wiki/Installing-and-starting-jack                   

sudo apt-get install jack-tools ant openjdk-6-jdk fftw3 qjackctl

###realtime 설정                 
https://jonghyunkim816.wordpress.com/2014/09/26/ubuntu-14-04-jack-audio-%EC%84%A4%EC%A0%95/                  
/etc/security/limits.conf, /etc/security/limits.d/audio.conf 파일 수정정

###pulseaudio 대신 jack 실행하게 설정                 
https://www.youtube.com/watch?v=6J-RQudJx30                      

###실행                
qjackctl                


###XRun 오류는 Frames/Period, Sample Rate 등을 조정

