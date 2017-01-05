Welcome to the easygui wiki!
# 安装easygui
## step1
## step2
# 运用easygui
## EgStore
## abouteasygui
## boolbox
## buttonbox
## ccbox
## choicebox
## codebox
## diropenbox
## egdemo
## egversion
## enterbox
## exceptionbox
## filesavebox
## integerbox
## msgbox
## multchoicebox
`msg='Pick as many items as you like'
title='password'
choices=['app', 'net','sleep']
multchoicebox=g.multchoicebox(msg=msg, title=title,choices=choices)
print(str(multchoicebox))`
## indexbox
`msg='Shall I continue?'
title='password'
choices=['ok', 'why','yes']
indexbox=g.indexbox(msg=msg, title=title,choices=choices, image=None)
print(choices[int(indexbox)])`

## multenterbox
`msg='Fill in values for the fields.'
title='password'
fields=['name','age','sex','add']
values=[]
multenterbox=g.multenterbox(msg=msg, title=title,  fields=fields, values=values)
if str(multenterbox)==0:
    pass
else:
    print(str(multenterbox))`

## multpasswordbox
`msg='Fill in values for the fields.'
title='password'
fields=['name','age','sex','add']
values=[]
multpasswordbox=g.multpasswordbox(msg=msg, title=title,  fields=fields, values=values)
while 1:
    for i in range(len(fields)):
        print(fields[i]+':'+str(multpasswordbox[i]))`

## passwordbox
`msg='Enter your password.'
title='password'
password='123456'
default=[]
passwordbox=g.passwordbox(msg=msg, title=title, default=default, image=None, root=None)
if str(passwordbox)==password:
    print('right')
else:
    print('error,the number your write:'+str(passwordbox))`

## textbox
`msg='apple or pear?'
title='eat'
text1=[]
text2=[]
codebox=g.codebox(msg='choose a number?', title='game', text=text2)
textbox=g.textbox(msg=msg, title=title, text=text1,codebox=codebox)
print(str(codebox)+'and'+str(textbox))`

## ynbox
`msg='apple or pear?'
title='eat'
choice=['apple','pear']
ynbox=g.ynbox(msg=msg[0], title=title[-1], choices=(choice[0], choice[1]), image='猪.jpg')
if ynbox==1:
    print( msg+":"+choice[0])
else:
    print( msg+":"+choice[1])`
# easygui实操
## 