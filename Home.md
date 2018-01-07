# Min Virtual Machine Specification ![VM Language](https://img.shields.io/badge/Platform-Java-brown.svg?style=flat-square)

MinVM is a [Virtual Machine](https://en.wikipedia.org/wiki/Virtual_machine) for [Min Programming Language](https://github.com/minized-lang) (which is still developing now)

~~that runs blazingly fast, prevents segfaults, and guarantees thread safety~~

that runs extreme slow, generate Exceptions, and ~~has no multi-threading API~~ not thread safe

and gives you extreme-small runtime for Min Programs(or other language that compiles to MinVM Assembly)

MinVM is a register-based __High Level Language Virtual Machine (HLLVM),__ like [ParrotVM](http://www.parrot.org/), [BeamVM](https://stackoverflow.com/questions/16779162/what-kind-of-virtual-machine-is-beam-the-erlang-vm), and what MinVM depends on, the [JVM](http://www.oracle.com/technetwork/java/javase/overview/index.html).

## Basic design 📓 
MinVM has _4_ registers and _1_ stack (for passing arguments) and _2_ internal stack.
MinVM also has a global ENV(_Hashtable<int, Object>_) to store Objects.

#### registers
+ ax: _A Register_ \<Object\>
+ bx: _B Register_ \<Object\>
+ cx: _C Register_ \<Object\>
+ rx: _FFI Call Result Register_ \<Object\>
+ ex: _Exception Register_ \<Exception\>

##### internal registers
+ pc: _Program Counter_ \<Integer\>
+ asp: _Argument Stack Pointer_ \<Integer\>
+ csp: _Call Stack Pointer_ \<Integer\>
+ esp: _Scope Stack Pointer_ \<Integer\>

#### stacks
+ as: _Argument Stack_ \<Array\<Object\>\>
+ cs: _Call Stack_ \<Array\<Integer\>\>
+ es: _Scope Stack_ \<Array\<Scope\>\>

## Features ⭐️ 
+ Small! Excited Runtime Size < 100k (smaller than Lua5.3)
+ Excited! One Compiler (maybe) for __all VM/Language APIs__
+ Runtime written in Java, Ruby, C#, C(JNI) and _(maybe)_ in Min (meta-circular)
+ AOT Compiler(to Java _.class_) and _(maybe) (with less feature) (much much later)_ to LLVM IR
+ Excited Performance (`[Lmin/vm/internal/OpCode and [I` interpreted) _(maybe)_
+ Excited support for languages like [Lice](https://github.com/lice-lang/lice)
+ Excited support for the reflect API
+ Focus on running small utilitie programs, small Android Apps

## Other resources 🎁 
See [wiki](https://github.com/minized-lang/MVM/wiki)

## License ⚠️ 
>minized-lang/MVM is licensed under the
GNU General Public License v3.0

[LICENSE](https://raw.githubusercontent.com/minized-lang/MVM/master/LICENSE)

##### (Not a serious VM spec. (and VM) just for fun 🌚 )