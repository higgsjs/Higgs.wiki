### Why did you choose D for Higgs?

I chose [the D programming language](http://dlang.org/) because it fulfilled my requirements for a systems language very well, while also providing the convenience of a powerful template engine and a modern build system. What I wanted was largely a "better C++", and I've found that D fulfills that role very well. I touched on more reasons behind this choice in my presentation [at DConf 2013](http://www.youtube.com/watch?v=hJUNHX0vakI&feature=youtu.be&t=20m12s). I should also mention that Higgs is not entirely written in D. Some parts, such as the [runtime library](https://github.com/maximecb/Higgs/wiki/Libraries-Provided-by-Higgs#runtime-library), are written in extended JavaScript.

### What is basic block versioning?

Basic block versioning is a technique used by the Higgs backend to specialize code on-the-fly by generating multiple type-specialized versions of basic blocks. It is described in detail in [this paper](http://arxiv.org/abs/1401.3041) and summarized in Maxime's Strange Loop 2013 [talk](http://www.infoq.com/presentations/dynamic-performance).

### Why the name Higgs?

Higgs is the successor to another compiler I had named [Tachyon](https://github.com/Tachyon-Team/Tachyon). I decided to follow the particle theme and go with Higgs, like the Higgs boson. It sounded cool enough for my taste.