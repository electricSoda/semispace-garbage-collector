# Semispace Garbage Collector Writeup

## What is this?

While taking CMU's 15-122 class, I became quite interested in garbage collection, so I decided to build my own semispace garbage collector for an bytecode interpreter I made for the C0 language. I coded it entirely in the C language from scratch using only standard libraries. Unfortunately, due to the nature of the 15-122 class, I cannot publicly post my code, but I can provide a lot of the motivations for it and what I learned.

Useful links: \
https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals \
https://en.wikipedia.org/wiki/Mark%E2%80%93compact_algorithm \
https://www.cs.cmu.edu/~fp/courses/15411-f08/misc/wilson94-gc.pdf \
https://medium.com/@sylvain.tiset/demystifying-garbage-collection-algorithms-8f1ef1061207 

## Preliminary research
Before getting started on choosing an architecture for my garbage collector, I did quite an extensive literature review on the following:
- Reference counting
   - Can be slow (stop-the-world)
   - Overhead
   - But very consistent and deterministic
   - Watch out for cycles
   - Watch out for multiple pointers to the same thing
   - Deferred reference counting
- Mark sweep
   - Honestly quite slow but very efficient idea
   - Watch out for fragmentation
   - Garbage compactors!
 - Copying GC
   - From-space and a to-space
   - Much cleaner implementation and avoids a lot of edge cases
   - Use forward pointers for multiple pointers to the same thing
   - Cheney algorithm
   - Baker's Read Barrier Algorithm
- Tricolor GC 
- Generational GC

## Proposed Architecture
My initial idea (albeit very ambitious) was to create a generational garbage collector. It would've had the following architecture, with a copying GC for the young generation and a card-based system for the old generation:
<img width="506" height="256" alt="generational-gc" src="https://github.com/user-attachments/assets/373e9cca-4aed-4936-9075-18eea2d0b1de" /> \
(Source: https://v8.dev/blog/orinoco-parallel-scavenger) \

This would've been very cool to see the infant mortality hypothesis in action running on past coding assignments I had made. In addition, generational GC is at the forefront of modern lightning-fast garbage collectors like ZGC and Shenandoah. However, due to time constraints and me not understanding threading well enough in C, I decided to go with a traditional copying semispace garbage collector:
<img width="506" height="256" alt="Two-space-copying-garbage-collection" src="https://github.com/user-attachments/assets/706c2081-5a10-429c-8676-c3b9598af380" /> \
(Source: https://www.researchgate.net/figure/Two-space-copying-garbage-collection_fig1_2617075) \

I first spent a few hours on a whiteboard drawing out and fully getting into the details of the implementation and overarching design of the code:
<img width="4032" height="3024" alt="IMG_9820" src="https://github.com/user-attachments/assets/b9442517-1f93-4295-a6b6-2e05e63ab1c5" /> \

It was really helpful to go through the entire process of a garbage collection cycle and visualize it on a whiteboard. Not only did it help me better abstract all of the garbage collection literature I had been reading, I also felt a lot more confident in my code once I started writing since I had planned everything out. Before writing Cheney's algorithm, I also white boarded and proved some loop invariants in order to ensure that my code was safe:
<img width="4032" height="3024" alt="IMG_9854" src="https://github.com/user-attachments/assets/72efe02c-b2ef-423e-928f-72138326b9ac" />
I was able to run the C0VM on past coding assignments that I coded and it worked! However, as one may expect, there were many, many, hurdles along the way, listed below in no particular order.


## Lessons learned
- I got stuck for quite a bit on deciding how to actually allocate the memory
- Can use mmap, but ultimately settled on xalloc for simplicity 
- Forwarding pointers are a pain, because they take up so much room
- Instead of storing the memory address, just store the new index of the pointer (which is a max of log_2(16000) which is a maximum of 2 bytes)!
    - Further note: this only works on the current constraint of roughly 16000 bytes, but one would need more bytes as the limit increases
- Memcpy effecient enough? It's O(1) basically because I'm copying just ptrs and ints
- Decided to use all 2 bits - one for forwarding pointer, one for denoting the type of the object

- Looking back, I should've accounted for integration into C0VM; I was trying to find the coolest GC, but forgot that I ultimately had to integrate this into the C0VM, and I think reference counting would've been drastically easier to implement. When I was writing my constraints, I didn't fully think through the full picture of constraints, I only looked at what the assignment gave me without looking at implicit contstraints. 
    -  The biggest issue was that I didn't account for structs and arrays, my thing only works for ints and void* pointers which is not ideal
- Definitely learnt to make things extensible from day 1, don't hard code it simply because it's easy, saves time in the long run
    - Make lots of helper functions instead of hard coding!!!
- Still a lot of issues with copying collector in C, reference counting is much simpler
- I had to implement a "backtracking" algorithm in order to update the copied/forwarded pointers after the first pass and sweep of copying
- Also -- CONTRACTS ARE SO IMPORTANT, INCLUDING POST CONDITIONS. I only implemented preconditions because I was lazy, but that led to many stupid offset errors after I changed the data I was encoding

## Things to improve
- No support for tagged pointers right now, nor function pointers
- Currently, we are hardcoding pointers by checking whether its size is `sizeof(void*)` which is 100% suboptimal and incorrect
   - We can add another byte to encode this information (I used to have this, but switched to encoding only the size of objects and omitted the bit marking an object as a pointer/non-pointer)
- Doesn't account for pointers in structs and self-referencing pointers
