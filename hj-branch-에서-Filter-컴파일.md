##fatal error: new.h: No such file or directory                             
trouble shooting                                    
1.sudo apt-get install gcc-4.8-multilib g++-4.8-multilib                                 
2.#include<new.h> -> #include<new>                                 

##fatal error: ‘NULL’ was not declared in this scope                                 
trouble shooting                                 
'#'include <cstddef> 추가, c++에서 NULL은 예약어아님!                                 




