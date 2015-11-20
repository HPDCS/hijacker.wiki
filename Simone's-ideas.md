# Simone/ideas (Work In Progress)

## High-level overview

The high-level functioning of Hijacker can be described as split into four different steps:

1. Hijacker loads an input OF (_Object File_), then provides an IBR (_Intermediate Binary Representation_) made of:
   
   - _Sections_: Coarse-grained containers for semantically-related pieces of information
   - _Symbols_: Represent data in a section that can be explicitly referred to in the OF
   - _References_: Hold links to symbols in the OF
   
2. The list of sections is scanned, and for each known section type the appropriate section driver is launched:
   
   - _Text driver_: Disassembler, binary translator, IRs, etc.
   - _Data driver_: Endianness conversion, alignment, data formats conversion, etc.
   - _Debug driver_: Additional symbols and meta-data management
   
3. Instrumentation occurs on the IBR directly, therefore the in-memory representation for the input OF is subject to the desired manipulations.

4. Hijacker writes back a modified OF on the basis of the existing sections, symbols and references in the IBR and by relying on the appropriate drivers for each section type.

## Issues

### 1. Supporting multiple OFFs

#### libbfd

[`libbfd`](https://sourceware.org/binutils/docs-2.25/bfd/index.html) is a GNU library licensed with GPL2 that is extensively used in the GNU toolchain to manipulate and create object files. It supports a wide range of formats × architectures, included some peculiary sub-formats (e.g. debugging formats like DWARF).

BFD makes it relatives easy to read and write OF, although it is more oriented toward reading than writing. As an example, symbols and relocations aren't read by default upon loading an OF. They materialize into the abstract BFD view upon request, as fixed-size arrays. Updating an OF by appending new symbols and/or relocations therefore involves copying the old arrays into 
bigger ones and inserting the new entires at the correct indexes.

Note that `libbfd` has been subject to many criticisms due to its unstable API:

> In general I would have to recommend against using BFD as a general
  purpose library.
  
Source: https://sourceware.org/ml/binutils/2007-10/msg00282.html

> It is impossible to apply logic to bfd_install_relocation.  It does
  what it does.  It can't be changed because every port would break, or
  at least might break.  it was a mistake to add it in the first place,
  a mistake I must take some blame for since I suggested it.
  
Source: https://sourceware.org/ml/binutils/2013-04/msg00329.html

> It's not a dumb question.  One answer is that the API probably does
  change on each binutils release.  Another answer is that the BFD
  maintainers aren't interested in maintaining a stable API: it's easier
  to change the SONAME each time than it is to try to figure out whether
  the API changed or not.
> 
> [...]
> 
> The basic issue is that the binutils are tied very closely to the
  implementation of BFD (gdb is less closely tied).  Many binutils
  changes require changes to the BFD API.  There is very little
  advantage to trying to maintain a stable API.
  
Source: https://www.sourceware.org/ml/binutils/2003-09/msg00216.html

> What's the advantage to shipping shared libraries for binutils if we don't
  want people to link against them?
  
Source: https://lists.fedoraproject.org/pipermail/packaging/2010-June/007154.html
  
> Because libbfd does not have a stable ABI suitable for public use, nor is
  there currently a way to express a dependency on this library without
  things breaking (you can't depend on "binutils" and have any guarantee of
  getting the correct lib).
  
Source: https://lists.debian.org/debian-devel/2005/05/msg01086.html

Pros                                                                 | Cons
----                                                                 | ----
Support for a wide range of OFFs                                     | Unstable API
The only existing free & public library for OF handling              | Scarce and confusing documentation
Oriented toward reading/linking tasks                                | API closely related to the `binutils` suite

### 2. Supporting multiple ISAs

#### ASM to LLVM-IR translator

Using LLVM would provide Hijacker with a set of tools and services that would relieve us from re-inventing the wheel in terms of program analysis and handling of certain low-level tasks. This would also be useful in sight of research conducted in the field of Heterogenous Systems, given the LLVM support for special-purpose ISAs (e.g. [NVPTX](http://llvm.org/docs/NVPTXUsage.html)) and JIT features.

When it comes to disassembly and/or binary translation, it [looks like](http://stackoverflow.com/a/4636583/904794) there's no full-fledged LLVM module to convert Assembly into LLVM IR. Indeed, LLVM by default is only able to convert from high-level languages into the LLVM IR, a task which is apparently as easier as the source language is more expressive in terms of flow constructs and data types.

Projects like [RevGen](http://dslab.epfl.ch/pubs/revgen.pdf), [Dagger](http://dagger.repzret.org/) (see also [slides](https://llvm.org/devmtg/2013-04/bougacha-slides.pdf)) and [Fracture](https://github.com/draperlaboratory/fracture) attempt to perform ASM-to-LLVM-IR translation, but in practice are limited in terms of stability or ISAs support.

Tool     | ISA support
-------- | -----------
Revgen   | x86
Dagger   | Any (but incomplete)
Fracture | x86, ARM

An interesting research attempts to [use QEMU](http://infoscience.epfl.ch/record/149975/files/x86-llvm-translator-chipounov_2.pdf) to convert any ISA into x86(-64), then translating the latter into a LLVM IR.

Another hurdle is that LLVM IR is actually not target-independent (see [slides](http://llvm.org/devmtg/2011-09-16/EuroLLVM2011-MoreTargetIndependentLLVMBitcode.pdf)), meaning that source code is converted into different IRs depending on features like an architecture's endianness, alignment and data formats. Also... [is LLVM IR really better than Assembly](https://www.reddit.com/r/programming/comments/1iynuo/llvm_ir_is_better_than_assembly/)?

Pros                                               | Cons
----                                               | ----
Allows to use other LLVM modules and services      | Requires an Assembly to LLVM-IR translator
Useful for future research in HS                   | Requires a target-independent LLVM IR

Other useful links:

- [LLVM Introduction](http://www.aosabook.org/en/llvm.html)
- [How to get started with the LLVM C API](https://pauladamsmith.com/blog/2015/01/how-to-get-started-with-llvm-c-api.html)
- [Polly - GPGPU Code Generation](http://polly.llvm.org/documentation/gpgpucodegen.html)
- [Tutorial: Creating an LLVM Backend for the Cpu0 Architecture](https://jonathan2251.github.io/lbd/index.html)
- [MC-Semantics](https://github.com/trailofbits/mcsema)

#### Other IRs

- [mao](https://code.google.com/p/mao/)
- [REIL](http://zynamics.com/downloads/csw09.pdf)
- [Automatic Generation of Assembly to IR Translators Using Compilers](https://seclab.cs.sunysb.edu/seclab/pubs/amasbt15.pdf)
- [libbeauty](https://github.com/jcdutton/libbeauty)
- [Retargetable Decompiler](https://retdec.com/publications/)

