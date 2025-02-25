This document describes the modifications to **LLVM** that are necessary to
support code generation for **SML/NJ**.  We have extended **LLVM** with
a new calling convention, called "Jump with Arguments" (**JWA**), that
allows for the continuation-passing, closure-passing style used in the
**SML/NJ** backend.  The **JWA** calling convention was originally developed
for [**Manticore**](http://manticore.cs.uchicago.edu) and was described in
the 2018 EPTCS paper [*Compiling with Continuations and LLVM*](https://doi.org/10.4204/EPTCS.285.5)).
There is also an [IFL 2020](https://dl.acm.org/doi/10.1145/3462172.3462191)
paper that describes the design and implementation of the LLVM code generator.

This document supersedes [[Notes on using LLVM for code generation in SML/NJ|LLVM-Notes]].

## Patching LLVM

**LLVM** needs to be modified to support the **JWA** calling convention
that we use.  The modifications are fairly simple, and are
described below, where `$LLVM` denotes the root of
the **LLVM** source tree.

There is some documentation about how to specify calling conventions in
["Writing an LLVM Backend"](https://llvm.org/docs/WritingAnLLVMBackend.html)

### `CallingConv.h`

The file `$LLVM/include/llvm/IR/CallingConv.h` assigns integer codes for
the various calling conventions.  In **LLVM** 14.0.x (and later), the last
number assigned is `20`, so we use `21` for **JWA**.  Add the following
code to the file just before the first target-specific code (which will be `64`).

``` c++
    /// JWA - "Jump With Arguments" is a calling convention that requires the
    /// use of registers for parameter passing. It is designed for language
    /// implementations that do not use a stack, however, it will not warn
    /// if there are not enough registers for a given function. The lack of
    /// warning is needed in order to properly utilize musttail calls as
    /// jumps because they are picky about parameters.
    JWA = 21,
```

### Supporting `jwacc` in LLVM Assembler

To support using the symbolic name `jwacc` for the calling convention
in LLVM assembler (useful for debugging the code generator, but not
required for the *SML/NJ* compiler), we must modify the parser and
pretty printer for LLVM assembly code.

#### `AsmParser/LLTToken.h`

Add `kw_jwacc` as a token in `$LLVM/include/llvm/AsmParser/LLTToken.h`
(I added it following `kw_swifttailcc`).

#### `AsmParser/LLLexer.cpp`

Add the following keyword definition

``` c++
  KEYWORD(jwacc);
```

to the file `$LLVM/lib/AsmParser/LLLexer.cpp`.

#### `AsmParser/LLParser.cpp`

Add the following case

``` c++
  case lltok::kw_jwacc:          CC = CallingConv::JWA; break;
```

to the function `LLParser::parseOptionalCallingConv`
in the file `$LLVM/lib/AsmParser/LLLexer.cpp`.
I also add a comment line to the header comment for
`parseOptionalCallingConv`
``` c++
///   ::= 'jwacc'
```

#### `IR/AsmWriter.cpp`

The file `$LLVM/lib/IR/AsmWriter.cpp` implements printing of the
LLVM assembly code.  Modify it by adding the case

``` c++
  case CallingConv::JWA:           Out << "jwacc"; break;
```

to the function `PrintCallingConv`.

### `Target-Independent Changes`

The **JWA** calling convention does not allocate/deallocate per-function
stack frames.  Thus, we omit generation of function prologues and epilogues.
Note that in previous implementations, we used the `naked` attribute to
force this behavior, but that approach did not work for the AArch64 target.
We now modify the prologue-epilog-insertion pass to be aware of the **JWA**
calling convention.

#### `CodeGen/PrologEpilogInserter.cpp`

In the file `$LLVM/lib/CodeGen/PrologEpilogInserter.cpp` we add the
following code at the beginning of the `PEI::insertPrologEpilogCode` method:

``` c++
  // In the JWA calling convention, functions have no prologue/epilogue.
  if (MF.getFunction().getCallingConv() == CallingConv::JWA)
    return;
```

### `Target/X86`

To support the **JWA** convention on the `X86`, we need to modify a number
of files in the directory `$LLVM/lib/Target/X86/`.

#### `X86CallingConv.td`

The file `$LLVM/lib/Target/X86/X86CallingConv.td` describes the calling
conventions for the *x86* and *x86-64* (aka *amd64*) architectures
using **LLVM**'s [**TabgeGen**](https://llvm.org/docs/TableGen/) language.
We need to add several chunks of code to the file.  I added the first
just before the definition for `RetCC_X86_32`.

```
// The JWA calling convention for x86_64. Note that this is
// also used as the return convention in order to implement call/cc.
// True returns are not the norm. We _never_ use the stack.
def CC_X86_64_JWA : CallingConv<[

  // Promote i8/i16/i32 arguments to i64.
  CCIfType<[i8, i16, i32], CCPromoteToType<i64>>,

  // The only registers we skip are RAX and RSP.

  // registers are ordered according to SML/NJ convention as follows:
  // alloc, limit, store, link, clos, cont, misc0, ..., misc3, arg, ... misc6
  CCIfType<[i64],
    CCAssignToReg<[
        RDI, R14, R15,  // ALLOC, LIMIT, STORE
        R8, R9, RSI,    // LINK, CLOS, CONT
        RBX, RCX, RDX,  // MISC01-MISC2 (CALLEE SAVES)
        RBP, R10, R11,  // ARG, MISC3, MISC4,
        R12, R13        // MISC5, MISC6
    ]>>,

  // Use as many vector registers as possible!
  // NOTE: we are assuming that SSE is never disabled for JWA, since it
  // would break upstream assumptions in the SML/NJ compiler.
  CCIfType<[f32, f64, v16i8, v8i16, v4i32, v2i64, v4f32, v2f64],
    CCAssignToReg<[
      XMM0, XMM1, XMM2, XMM3, XMM4, XMM5, XMM6, XMM7,
      XMM8, XMM9, XMM10, XMM11, XMM12, XMM13, XMM14, XMM15]>>,

  // AVX (256-bit) vector registers
  CCIfType<[v32i8, v16i16, v8i32, v4i64, v8f32, v4f64],
    CCIfSubtarget<"hasAVX()",
      CCAssignToReg<[
	YMM0, YMM1, YMM2, YMM3, YMM4, YMM5, YMM6, YMM7,
	YMM8, YMM9, YMM10, YMM11, YMM12, YMM13, YMM14, YMM15]>>>,

  // AVX-512 (512-bit) vector registers
  CCIfType<[v64i8, v32i16, v16i32, v8i64, v16f32, v8f64],
    CCIfSubtarget<"hasAVX512()",
      CCAssignToReg<[
	ZMM0, ZMM1, ZMM2, ZMM3, ZMM4, ZMM5, ZMM6, ZMM7,
	ZMM8, ZMM9, ZMM10, ZMM11, ZMM12, ZMM13, ZMM14, ZMM15,
	ZMM16, ZMM17, ZMM18, ZMM19, ZMM20, ZMM21, ZMM22, ZMM23,
	ZMM24, ZMM25, ZMM26, ZMM27, ZMM28, ZMM29, ZMM30, ZMM31]>>>

]>;
```

The convention definition above specifies the decision procedure for assigning
each argument of a function, from left-to-right, based on the type of the
argument.  The first directive says to treat all `i8`/`i16`/`i32` values
as `i64`, since x86-64 general-purpose registers can handle any of these
values via their narrower aliases.  Then, the next directive says if the
argument can be treated as an i64, use the first available register from
the given list.  For calls that do not make use of, say, the standard
return-continuation register, an **LLVM** `undef` value can be passed in to
that argument position in the **LLVM** IR in order to effectively skip-over
that register during this convention decision procedure.

Because the JWA convention does not really return (instead, we use **JWA**
to invoke a return continuation), we delegate the return convention to
the calling convention.  The following lines need to be added to the
definition of the "root return-value convention for the X86-64 backend"
(`RetCC_X86_64`):

```
  // Handle JWA calls.
  CCIfCC<"CallingConv::JWA", CCDelegateTo<CC_X86_64_JWA>>,
```

The following line needs to be added to the definition of the
"root argument convention for the X86-64 backend" (`CC_X86_64`):

```
CCIfCC<"CallingConv::JWA", CCDelegateTo<CC_X86_64_JWA>>,
```

#### `X86FastISel.cpp`

In the file `$LLVM/lib/Target/X86/X86FastISel.cpp`, the function
`computeBytesPoppedByCalleeForSRet` needs to be modified to
recognize the **JWA** convention.

We a test for **JWA** (`CC == CallingConv::JWA`).
``` c++
  if (CC == CallingConv::Fast || CC == CallingConv::GHC ||
      CC == CallingConv::HiPE || CC == CallingConv::Tail ||
      CC == CallingConv::SwiftTail || CC == CallingConv::JWA)
    return 0;
```

#### `X86ISelLowering.cpp`

In the file `$LLVM/lib/Target/X86/X86ISelLowering.cpp`, we need to add
a check for **JWA** to the function `canGuaranteeTCO`.

``` c++
  return (CC == CallingConv::Fast || CC == CallingConv::GHC ||
          CC == CallingConv::X86_RegCall || CC == CallingConv::HiPE ||
          CC == CallingConv::Tail || CC == CallingConv::SwiftTail ||
          CC == CallingConv::JWA);
```

#### `X86RegisterInfo.cpp`

In the file `$LLVM/lib/Target/X86/X86RegisterInfo.cpp`, we need to add
cases for **JWA** to the method `getCalleeSavedRegs`:
``` c++
  case CallingConv::GHC:
  case CallingConv::HiPE:
  case CallingConv::JWA:
    return CSR_NoRegs_SaveList;
```
and to the method `getCallPreservedMask`
``` c++
  case CallingConv::GHC:
  case CallingConv::HiPE:
  case CallingConv::JWA:
    return CSR_NoRegs_RegMask;
```

### `Target/AArch64`

The basic approach to supporting the **AArch64** (aka **arm64**) target is similar
to the **X86**, but the details are different.  Both because of differences in
the number of target registers and because the **LLVM** code for the ``AArch64``
is writting in a different style (*e.g.*, conditionals instead of `switch`
statements for testing calling conventions).  As before, we need to modify a number
of files in the directory `$LLVM/lib/Target/AArch64/`.

#### `AArch64CallingConvention.td`

At the end of the file, add the following code:

```
//===----------------------------------------------------------------------===//
// JWA Calling Convention
//===----------------------------------------------------------------------===//

// The "Jump With Arguments" calling convention is designed to support the
// "continuation-passing, closure-passing" model used by SML/NJ and the
// Manticore compiler.  The convention is described in the paper "Compiling
// with Continuations and LLVM" (https://arxiv.org/abs/1805.08842v1).
//
let Entry = 1 in
def CC_AArch64_JWA : CallingConv<[
  CCIfType<[iPTR], CCBitConvertToType<i64>>,
  CCIfType<[i1, i8, i16, i32], CCPromoteToType<i64>>,
  //
  // SML/NJ argument order:
  //	alloc, limit, store, exn, var, link, clos, cont,
  //    misc0, ..., misc3, arg, misc4, .., misc17
  CCIfType<[i64],
    CCAssignToReg<[
        X24, X25, X26, X27, X28,	// ALLOC, LIMIT, STORE, EXN, VAR
        X3, X2, X1,			// LINK, CLOS, CONT
        X4, X5, X6,			// MISC0-MISC2 (aka, CS0-CS2)
        X0, X7, X8, X9, X10, X11, X12,	// ARG, MISC3-MISC8
        X13, X14, X15, X16, X19, X20,	// MISC9-MISC14
        X21, X22, X23			// MISC15-MISC17
      ]>>,
  // we make all 32 float/vector registers available for parameter passing;
  // Note that registers 8-15 are the standard callee-save floating-point registers
  CCIfType<[f32], CCAssignToReg<[
      S0, S1, S2, S3, S4, S5, S6, S7,
      S8, S9, S10, S11, S12, S13, S14, S15,
      S16, S17, S18, S19, S20, S21, S22, S23,
      S24, S25, S26, S27, S28, S29, S30, S31
    ]>>,
  CCIfType<[f64], CCAssignToReg<[
      D0, D1, D2, D3, D4, D5, D6, D7,
      D8, D9, D10, D11, D12, D13, D14, D15,
      D16, D17, D18, D19, D20, D21, D22, D23,
      D24, D25, D26, D27, D28, D29, D30, D31
    ]>>
]>;

// use the same convention for returns
let Entry = 1 in
def RetCC_AArch64_JWA : CallingConv<[
  CCDelegateTo<CC_AArch64_JWA>
]>;
```

Note that the `let Entry = 1` is necessary to make the function visible in the `llvm`
namespace; otherwise it will be marked as a `static` function.

We also may need to use the `CCAssignToRegWithShadow` command to deal
with floating-point register aliasing (*e.g.*, `f32` vs. `f64`), but other
calling conventions seem to get away with just using `CCAssignToReg`.

#### `AArch64CallingConvention.h`

Add the following function prototypes:

``` c++
bool CC_AArch64_JWA(unsigned ValNo, MVT ValVT, MVT LocVT,
                    CCValAssign::LocInfo LocInfo, ISD::ArgFlagsTy ArgFlags,
                    CCState &State);
bool RetCC_AArch64_JWA(unsigned ValNo, MVT ValVT, MVT LocVT,
                         CCValAssign::LocInfo LocInfo, ISD::ArgFlagsTy ArgFlags,
                         CCState &State);
```

#### `AArch64FastISel.cpp`

In the method `AArch64FastISel::CCAssignFnForCall`, we add the following statement
before the final return:

``` c++
  if (CC == CallingConv::JWA)
    return CC_AArch64_JWA;
```

In the function `AArch64FastISel::selectRet`, replace the statement
``` c++
    CCInfo.AnalyzeReturn(Outs, RetCC_AArch64_AAPCS);
```
with
``` c++
    if (CC == CallingConv::JWA) {
        CCInfo.AnalyzeReturn(Outs, RetCC_AArch64_JWA);
    } else {
        CCInfo.AnalyzeReturn(Outs, RetCC_AArch64_AAPCS);
    }
```

#### `AArch64FrameLowering.cpp`

In the file `$LLVM/lib/Target/AArch64/AArch64FrameLowering.cpp`, add
the following code to the `AArch64FrameLowering::determineCalleeSaves`
method (following the similar code for the GHC convention):

``` c++
  // All calls are tail calls in JWA calling conv, and functions have no
  // prologue/epilogue.
  if (MF.getFunction().getCallingConv() == CallingConv::JWA)
    return;
```

**NOTE**: it might be better to merge the `GHC` and `JWA` cases into a single
conditional.

#### `AArch64ISelLowering.cpp`

There are several changes to the `$LLVM/lib/Target/AArch64/AArch64ISelLowering.cpp`
file.  In the method `AArch64TargetLowering::CCAssignFnForCall`, add the case
``` c++
  case CallingConv::JWA:
    return CC_AArch64_JWA;
```

In the method `AArch64TargetLowering::CCAssignFnForReturn`, add the case
``` c++
  case CallingConv::JWA:
    return RetCC_AArch64_JWA;
```

Lastly, change the function `canGuaranteeTCO` to the following:
``` c++
static bool canGuaranteeTCO(CallingConv::ID CC, bool GuaranteeTailCalls) {
  return (CC == CallingConv::Fast && GuaranteeTailCalls) ||
         CC == CallingConv::Tail || CC == CallingConv::SwiftTail ||
         CC == CallingConv::JWA;
}
```

#### `AArch64RegisterInfo.cpp`

In the method `AArch64RegisterInfo::getCalleeSavedRegs`, add the following test
following the similar code for the `GHC` convention.
``` c++
  if (MF->getFunction().getCallingConv() == CallingConv::JWA)
    // no callee-saves for JWA
    return CSR_AArch64_NoRegs_SaveList;
```

**NOTE**: it might be better to merge the `GHC` and `JWA` cases into a single
conditional.

In `AArch64RegisterInfo::getCallPreservedMask` method, change the `GHC` test to
the following statement:
``` c++
  if ((CC == CallingConv::GHC) || (CC == CallingConv::JWA))
    // This is academic because all GHC/JWA calls are (supposed to be) tail calls
    return SCS ? CSR_AArch64_NoRegs_SCS_RegMask : CSR_AArch64_NoRegs_RegMask;
```

Add the following assertion to the `AArch64RegisterInfo::getThisReturnPreservedMask`
method:

``` c++
  assert(CC != CallingConv::JWA && "should not be JWA calling convention.");
```

Add the following case to the method `AArch64RegisterInfo::isArgumentRegister`:

``` c++
  case CallingConv::JWA:
    return HasReg(CC_AArch64_JWA_ArgRegs, Reg);
```

## Building LLVM

The **LLVM** source tree with **JWA** support is a separate GitHub repository
(*e.g., <https://github.com/smlnj/smlnj-llvm-18.1>) that is included in the
**SML/NJ** source tree as a sub-module.  The build script
for the **SML/NJ** tree normally takes care of configuring and compiling the
**LLVM** libraries.  There is also a build script (`build-llvm.sh`) in the
the **LLVM** repository that can be used to compile it for testing purposes.

The build scripts package up the various steps needed to build and install
**LLVM**, but we outline the build process here.

There are three directories involved:

  * The LLVM source directory (`$LLVM_SRC`)

  * A fresh build directory, (`$LLVM_BUILD`)

  * A fresh installation directory (`$LLVM_INSTALL`)

We also need to decide on the build type (`$BUILD_TYPE`), which can be either
`Release` or `Debug`. The latter is significantly larger, slower, and takes much
longer to build, but it is useful for development purposes.

We start by creating the build directory:

``` sh
mkdir $LLVM_BUILD
cd $LLVM_BUILD
```

Then we need to configure the build.  We use a bunch of options to try to reduce the
time it takes to build LLVM.  We specify most of these in the `CMakePresets.json`
file found in the root of the LLVM sub-module.

On **Linux** systems, you should add the option `-DLLVM_USE_LINKER=gold` to
the `CMAKE_DEFS` definition.

``` sh
cmake -G "Unix Makefiles" "$CMAKE_OPTS" ../llvm-src
```

``` sh
make -j $NPROC install
```

In the future, we may want to add `PowerPC`, `RISCV`, or `Sparc` as targets.
