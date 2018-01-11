# Optimized OpCodes

MinVM uses some excited __duplicated OpCodes__ to increase the __f**king performance__ ~~not truly~~
🌚 🌝

## List
+ load*Bx `~ load$1 + moveBx`
+ axUserDef
+ cxInvoke
+ procBx
+ yieldBx
+ yiedlAsyncBx
+ axCall
+ axRescueCall
+ axStaticCall
+ axRescueStaticCall
+ getStdin 		
+ putStdout 		
+ putStderr 		
+ toString
+ *If
+ *IfNot
+ opWarn (quick Exception cons)
+ stackPushInt (use operand) `~ loadInt + stackPush`
+ stackDup `~ stackPop + stackPush + stackPush`
+ swapAB swapAC

> Cx aka 'object register'

+ table * Cx
+ stringGsub stringStartsWith stringEndsWith stringInclude