## Overview
- HyLaGI is an implementation of HydLa.
- HyLaGI features
    - error-free simulation,
    - symbolic execution,
    - automatic case analysis, and
    - bounded model checking.

## How to use HyLaGI
1. HyLaGI requires Mathematica or Free Wolfram Engine separately installed.
1. Download HyLaGI from https://github.com/HydLa/HyLaGI/wiki/HyLaGI/.
1. Follow the instructions in READM.md *closely*.
1. Execute a HydLa program by typing the following command:

        hylagi <program_path> [<options>] 

    - For example, you can simulate examples/bouncing_particle.hydla (included in the HyLaGI archive) by:

          hylagi examples/bouncing_particle.hydla -t 10 -p 20 --fnd

    - "-t" stands for the time limit.
    - "-p" stands for the number of phases to simulate.
    - "--fnd" stands for the nondeterministic mode.   
   If you want to simulate only one case, you can remove this option
   (in fact, the option has no effect for this example program).
    - Further options of HyLaGI can be viewed by typing:

          hylagi -h

## ASSERT statement
- HyLaGI features bounded model checking of HydLa programs.
- We can specify the condition to be checked by adding a line of an $\texttt{ASSERT}$ statement to a HydLa program.
    - An $\texttt{ASSERT}$ statement should be in the following form:

      $$\texttt{ASSERT}(condition).$$

    - The $condition$ part allows a constraint that is available as a guard, like $x = y$.
