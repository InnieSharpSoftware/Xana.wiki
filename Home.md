# Language on Xana?
Yea,here is the code:
**caption Vio**
**color white black**
**[check]**
**exists file main.vio=ck1**
**if ck1 = true start**
**print Not found file "main.vio"!**
**pause**
**exit**
**[start]**
**var ln=0**
**var com1=puts **
**lineslength main.vio len**
**go this**
**[this]**
**readfile main.vio $ln str**
**if str ( $com1 com1**
**if str = pause piz**
**[com1]**
**var str2=$str**
**removechars 0 5=str2**
**print $str2**
**go cont**
**[piz]**
**pause**
**go cont**
**[cont]**
**if ln = $len end**
**math $ln + 1 ln**
**go this**
**[end]**
**exit**
Code in "main.vio":
**puts Hello, World!**
**pause**
**puts Bye!**
**pause**
**t**
Result... Check it out yourself!