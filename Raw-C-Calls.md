This document describes how the `RCC` (Raw-C-Call) operator in the CPS and
CFG representations are implemented.  It is based on comments by Allen Leung
in the CPS code generator.

## C Types

The `CTypes` structure (`ElabData/prim/c-types.sml`) defines a datatype
for specifying the argument and result types of **C** functions.  The
current version of this definition mirrors the source-level names in
the **C** language:

``` sml
datatype c_type
  = C_void
  | C_float
  | C_double
  | C_long_double
  | C_unsigned of c_int
  | C_signed of c_int
  | C_PTR
  | C_ARRAY of (c_type * int)
  | C_STRUCT of c_type list
  | C_UNION of c_type list

and c_int
  = I_char
  | I_short
  | I_int
  | I_long
  | I_long_long
```

The problem with this approach is that the mapping from `c_int` to machine
representations depends on the host ABI.  In the **MLRisc** implementation,
this mapping was handled by ABI-specific code for implementing **C** calls.
We could continue to follow this approach by adding ABI information to the
**C++** code generator.  Alternatively, we could simplify the `c_type`
definition by replacing `c_int` with a size in bits (similarly for the
floating-point types).  Furthermore, we do not need the "signed" vs. "unsigned"
distinction.  The burden of mapping from **C**-language types to the internal
types would be the responsibility of tools, such as NLFFIgen.

``` sml
datatype c_type
  = C_void
  | C_FLOAT of int
  | C_INT of int
  | C_PTR
  | C_ARRAY of (c_type * int)
  | C_STRUCT of c_type list
  | C_UNION of c_type list
```

## Raw C Calls

The `RCC` data constructor has the following specification in the CPS IR:
``` sml
| RCC of bool * string * CTypes.c_proto * value list * (lvar * cty) list * cexp
```
The arguments, in order, are
* reentrant flag
* calling convention
* function prototype
* arguments
* results
* continuation expression

## Reentrant C Calls

For reentrant C call, we need a way of saving/restoring the ML state
to/from the `msp_state` data structure and preserving all live values.
Determining the set of live values is a bit tricky and I handle it
by doing a liveness analysis.

The code for saving/restore live values is quite similar to what
the `InvokeGC` stuff is doing.

### On saving/restoring ML state

The ML state must be threaded into a reentrant C call because the C call
may invoke ML code internally before it returns.   Saving the state means
two things:
1. Making sure all the live values are properly saved and restored
   (and properly tagged so that the gc can find them)
2. Making sure dedicated register such as ml_allocPtr are properly
   single threaded through the calls.

The ML state is defined in the runtime struct ml_state.
For our purposes, the relevant fields are these:

``` c
ml_val_t    *ml_allocPtr;
ml_val_t    *ml_limitPtr;
ml_val_t    ml_arg;
ml_val_t    ml_cont;
ml_val_t    ml_closure;
ml_val_t    ml_linkReg;
ml_val_t    ml_pc;
ml_val_t    ml_exnCont;
ml_val_t    ml_varReg;
ml_val_t    ml_calleeSave[CALLEESAVE];
ml_val_t    ml_storePtr;
ml_val_t    ml_faultExn;
Word_t      ml_faultPC;
ml_val_t    *ml_realLimit;
bool_t      ml_pollPending;
bool_t      ml_inPollHandler;
```

To make a c-call reentrant we flush the following registers back into
the ml_state record:

``` c
ml_allocPtr  --
ml_limitPtr  --
ml_storePtr  --
ml_varReg    --
ml_exnCont   --
```

All all untagged values are packed into a single record
``` c
ml_arg       --
ml_cont      --
```

## The CPS Implementation

> Ideally, the CPS phases should be able to do the liveness part for us,
> but after spending weeks looking at the source and asking questions
> with no one answering, I've decided that I've had enough: I need
> this working NOW so I going to do it the stupid way.  At least this
> way it is completely self-contained and doesn't involve any cps hacking.
> If in the future someone gets the right info it should be redone in the
> right way.

## The CFG Implementation
