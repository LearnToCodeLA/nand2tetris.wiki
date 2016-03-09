## Truth Table Observation
Let's look at the DMux Truth Table:

    in sel | a   b
     0  0  | 0   0
     0  1  | 0   0
     1  0  | 1*  0 
     1  1  | 0   1*

### Determining B
If you look at the **in** and **sel** and focus on output **b**, you'll notice that it's the same output as the **AND** truth table. 

    in sel |  b
     0  0  |  0
     0  1  |  0
     1  0  |  0 
     1  1  |  1

So we could say, to get b, we could use:

    in AND sel = b          //Final Simplification

### Determining A
A good reference to determining A would be to look at Chapter 1's Lecture Slide #3. You'll see that **x And Not y**'s truth table looks like what we're trying to get for **a**.

    in sel | a 
     0  0  | 0
     0  1  | 0
     1  0  | 1 
     1  1  | 0 

So we can say:

    in AND NOT(sel) = a

Which breaks down to:

    Not(sel) = nsel     //Final Simplification
    And(in,nsel) = a    //Final Simplification

### HDL code
From the last line in the last section (Final Simplification) we see that we'll need:

    Not(sel) = nsel
    And(in,nsel) = a
    And(in,sel) = b

So we can construct it as follow:

    CHIP And {
    IN in, sel;
    OUT a, b;

    PARTS:
        Not(in=sel,out=nsel);
        And(a=in,b=nsel,out=a);
        And(a=in,b=sel,out=b);
    }

### Reference

* http://www.nand2tetris.org/lectures/PDF/lecture%2001%20Boolean%20logic.pdf