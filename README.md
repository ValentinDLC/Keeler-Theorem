# Futurama Mind-Switch Puzzle

## Reproducing the Keeler Theorem (The Prisoner of Benda)

### Context
This project is an interactive reproduction of the mathematical problem featured in the Futurama episode *The Prisoner of Benda*.  

In this episode, a machine allows two people to swap minds, but with a critical constraint:  
The same pair of people can never be swapped twice.  

After a series of swaps, all the characters end up completely mixed. The challenge is to restore every mind to its original body.

### The Mathematical Problem
This situation can be modeled as a permutation. We consider:  
- a set of bodies  
- a set of minds  
- a mapping between them (who is in which body)  

The goal is to transform this permutation back into the identity permutation using only valid swaps.

### The Keeler Theorem
This problem was solved by Ken Keeler, a writer for Futurama with a PhD in mathematics.  

**Theorem (Keeler, 2010):**  
Any permutation can be restored using only pairwise swaps,  
even if no pair can be used more than once,  
by introducing at most two additional participants (helpers).

### How It Works
- Each swap exchanges the minds of two bodies  
- Each pair can only be used once  
- When a swap is blocked, helper characters can be introduced  

The system tracks:  
- used pairs  
- current permutation cycles  
- minimum theoretical swaps

### Features
- Interactive puzzle system  
- Multiple difficulty levels  
- Real-time permutation visualization  
- Step-by-step logs of swaps
