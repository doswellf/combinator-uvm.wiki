
Welcome to the combinator-uvm wiki!

Sorry this has been inactive for a while - I had to take work literally outside for a while.

One thing really bothers me about the education system now - they try to make post-secondary education easier
when students complain about their marks. This is completely backwards - University is supposed to be brutal.
Unfair, just like playing Left4Dead2 Realism on the hardest setting. 

Except you can actually make it through at university or college. 

I am an older university- and college- educated nerd who has had to work on farms, 
landscaping, warehouse, northern Canada, excavating, and been married for 30 years. 
My nephew got my sons and I into heavy lifting (500 and 900 pound tires,
300 pound rocks, farmers carry, etc). You do not have to sit at a desk inside all the time 
Just because you are a nerd. Go snowboarding and hit the 3m kickers, go mountain biking.

!!! Your productivity will go way up if you take your breaks!!!

Also: if life gets hard dig in. When the going gets tough, the tough get going.


				On To The Coding Part Of Life...


Meanwhile, UVM and OVM Multilanguage have had muliple releases since they were created.


[Accellera UVM Page](http://accellera.org/downloads/standards/uvm/ "Accellera UVM Access")


This code base is meant to build on UVM Multilanguage and provide a Haskell-Based UVM implementation.
Inspired by ForSyDe, this project may get built on OSCI SystemC with TLM first. 
Then the understanding of the project structure will make it easier to design Haskell code.

The code from the combinator-sysver and combinator-sysc projects will be combined with uvm multi-language to produce a complete testbench and some tests to drive the generic uvm testbench. This suite of tests will grow as the depth of implementation of the hsq/combinator project increases over time.

A companion project combinator-ovm will likely be completed first, since free and complete SystemVerilog tools are rare at this time. Some of the webpack-type vendor offerings are improving, and open source projects are starting to implement some of the language features. 

Yet another companion project sysver_sysc is my attempt to enhance uvm_ml with systemc classes that are direct equivalents of systemverilog classes. This project may then be used as the starting point of a translator in the nature of icarus verilog.

All this will take time, so keep an eye out for newer SystemVerilog tools, both free and low-cost.

Sorry to be so slow with this - have had to take on outdoor work to pay the bills and keep a roof over my head. Will be returning to this once I sort out some build issues with haskell. Somehow building the happy parser and getting haskell-src-exts built is being a major pain. 

My plan was to use the eclipsefp2 tools but the build system will not compile without happy and haskell-src-exts in place, so that has to be debugged first, then I can proceed with the actual work again.

Eclipse and EclipseFP2 are running better now - as are the Eclipse CDT (C Development Tools).

The Eclipse CDT are handy for working with the OSCI SystemC Distribution.
You can either generate a decent Skeleton Gnu Autotools project or generate an Autotools project from 
an existing code base. 

It takes a bit of practice, but you can use the SystemC examples and many web tutorials to get you going.
Eventually some of these projects will be posted in a Sample Projects repository.
