## Nand Inverse
One way to solve this the And gate is to use the given Nand chip. Nand means Not And. So what if we simply removed the Not by double negation? We could say:

    Nand(a,b)             // Nand - essentially: Not( And(a,b) )
    Not( Nand(a,b) )      // Double Negation, Final simplification

So we would need one Not gate and 1 Nand gate. You can see the rest of the solution in the **[HDL Code](#hdl-code)** section of this page.
    
## Canonical Representation
The following will show you how to go about solving the And Gate using a Canonical strategy. 

#### And Truth Table
    a  b  | out
    0  0  |  0
    0  1  |  0
    1  0  |  0
    1  1  |  1

#### Truth Table to Canonical Representation
From the And truth table above we see that there are one instance where the output is equal to 1:

    a  b  
    1  1

We can then start setting up the canonical representation of these:

    1 AND 1

Which then gets translated into the following:

    a AND b   // 01 becomes 'ab, 10 becomes a'b
    ab        // AND denoted by putting side by side
    
* a for a, b for b
* ' (single quote) in front of a letter to denote NOT

#### Change to Not, Nand (Not And)
We can then group them together and start to simplify them:

    ab
    '('a'b)                    // Double Negation
    Not(Not(a)) + Not(Not(b))  // Double Negation Alternative
    Not( Not(a) + Not(b) )     // Distributive Property
    Not( Nand(a,b) )           // Convert to Nand, Final simplification

### HDL code
From the last line in the last section (Final Simplification) we see that we'll need:

    Nand(a,b) = nout
    Not(nout) = out

So we can construct it as follow:

    CHIP And {
    IN a, b;
    OUT out;

    PARTS:
        Nand(a=a,b=b,out=nout);
        Not(in=nout,out=out);
    }

### Reference

* http://www.purplemath.com/modules/numbprop.htm (Distributive Property)