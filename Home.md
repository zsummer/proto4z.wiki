Welcome to the proto4z wiki!  
# Introduction:    

proto4z  is an efficient serialization library for C++ and lua, and will support C# in the near future , It's like Google protocol buffers, but much faster.  

The design is simple. It can be easily integrate to the C++ servers, or  quick-cocos2dx.  

#example  

##lua code
_-- make a struct_  
  
`Protoz.AuthInfo = {}`  
`Protoz.AuthInfo.__getName = "AuthInfo" `  
`Protoz.AuthInfo[1] = {name="user", type="string"}  `  
`Protoz.AuthInfo[2] = {name="pwd", type="string"}  `  
`Protoz.AuthInfo[3] = {name="accID", type="ui32"} `    
``  
  
_-- make a protocol pack desc _  
``  
`Protoz.register(30000,"XS2OS_ServerInitNotify")Protoz.XS2OS_ServerInitNotify = {} `  
`Protoz.XS2OS_ServerInitNotify.__getID = 30000 `  
`Protoz.XS2OS_ServerInitNotify.__getName = "XS2OS_ServerInitNotify" `  
`Protoz.XS2OS_ServerInitNotify[1] = {name="serverID", type="i16"}  `  
`Protoz.XS2OS_ServerInitNotify[2] = {name="info", type="AuthInfo"}  `  
``  
  
_--fill data _   
`local notify = {serverID = 100, info = {user="user", pwd="pwd", accID=200}}`  
  
_--encode protocol to a binary data_  
`local data = Protoz.encode(notify, "XS2OS_ServerInitNotify")`  
  
_--decode protocol from a binary data_  
`local dr = Protoz.decode(data, Protoz.XS2OS_ServerInitNotify.__getID)`  
  
_-- show binary data _  
`Protoz.putbin(data)`  
  
_--show decoded data_  
`Protoz.dump(dr)`  
``  
## lua output  
`[len:17]64 00 04 00 75 73 65 72 03 00 70 77 64 c8 00 00 00`  
`dump from: main.lua:101: in main chunk`  
`- "<var>" = {`  
`-     "info" = {`  
`-         "accID" = 200`  
`-         "pwd"   = "pwd"`  
`-         "user"  = "user"`  
`-     }`  
`-     "serverID" = 100`  
`- }`  

#About The Author  
Auther: YaweiZhang  
Mail: yawei_zhang@foxmail.com  
GitHub: https://github.com/zsummer  