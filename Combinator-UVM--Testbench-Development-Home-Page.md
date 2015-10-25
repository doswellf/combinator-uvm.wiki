Welcome to the combinator-uvm wiki!

The code from the combinator-sysver and combinator-sysc projects will be combined with uvm multi-language to produce a complete testbench and some tests to drive the generic uvm testbench. This suite of tests will grow as the depth of implementation of the hsq/combinator project increases over time.

A companion project combinator-ovm will likely be completed first, since free and complete SystemVerilog tools are rare at this time. Some of the webpack-type vendor offerings are improving, and open source projects are starting to implement some of the language features. 

Yet another companion project sysver_sysc is my attempt to enhance uvm_ml with systemc classes that are direct equivalents of systemverilog classes. This project may then be used as the starting point of a translator in the nature of icarus verilog.

All this will take time, so keep an eye out for newer SystemVerilog tools, both free and low-cost.

Sorry to be so slow with this - have had to take on outdoor work to pay the bills and keep a roof over my head. Will be returning to this once I sort out some build issues with haskell. Somehow building the happy parser and getting haskell-src-exts built is being a major pain. 

My plan was to use the eclipsefp2 tools but the build system won't compile without happy and haskell-src-exts in place, so that has to be debugged first, then I can proceed with the actual work again.

Don't you just love technology?
