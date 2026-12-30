# hxyulin

I write Rust, mostly the parts underneath other software: filesystems, compilers, GPU kernels and UI toolkits. Then I build things on top of them.

<img src="projects.svg" alt="hadris is used by quon and hadron, and quon builds hadron. keel is used by flux and tern. laminar is used by siphon and laminar-lm. rxui is used by verlet and velk." width="100%">

<sub>An arrow means "is used by". Drawn with <a href="https://github.com/hxyulin/layup">layup</a>, which is also mine.</sub>

**[hadris](https://github.com/hxyulin/hadris)** reads and writes filesystems and disk images, with or without `std`. [quon](https://github.com/hxyulin/quon) is a build system that uses it, and [hadron](https://github.com/asterism-labs/hadron) is a kernel that uses both.

**[keel](https://github.com/hxyulin/keel)** is a C toolchain with no Clang or LLVM in it. It builds Lua, SQLite and the core of a small Linux kernel that boots. It is also the backend for [flux](https://github.com/hxyulin/flux-lang), a Rust compiler, and [tern](https://github.com/hxyulin/tern-lang), a language I'm still designing.

**[laminar](https://github.com/hxyulin/laminar)** compiles one kernel language to CUDA, Metal, Vulkan and CPU. [siphon](https://github.com/hxyulin/siphon-engine) runs LLMs with it, and [laminar-lm](https://github.com/hxyulin/laminar-lm) trains them. There is a [demo that runs in your browser](https://hxyulin.github.io/laminar-lm/).

**[rxui](https://github.com/hxyulin/rxui)** is a UI framework for desktop and web. [verlet](https://github.com/hxyulin/verlet) uses it to plot and tune live firmware ([demo](https://hxyulin.github.io/verlet/app/#example)), and [velk](https://github.com/hxyulin/velk) is a code editor for Vim users.

I also build tools for my university's RoboMaster team, including [a simulator of the competition field](https://github.com/trident-rm/rm-simulator).

For fun: [Bad Apple!! as a C++ compiler error](https://github.com/hxyulin/bad-apple-static-assert).

hxyulin@proton.me
