The following will show you how to go about solving the Exclusive Or (aka Xor) Gate using a Canonical strategy. 

## Canonical Representation
#### Mux (Multiplexor) Truth Table
    a  b sel | out
    0  0  0  | 0
    0  1  0  | 1 *
    1  0  0  | 1 *
    1  1  0  | 0 

#### Truth Table to Canonical Representation
From the Xor truth table above we see that there are two instances where the output is equal to 1:

    a  b  
    0  1
    1  0

We can then start setting up the canonical representation of these:

    01 OR 10

Which then gets translated into the following:

    'ab OR a'b   // 01 becomes 'ab, 10 becomes a'b
    'ab + a'b   // replace OR with a plus sign

* a for a, b for b
* ' (single quote) in front of a letter to denote NOT
* \+ to denote OR

#### Change to Not, And, Or
We can then group them together and start to simplify them:

    'ab + a'b
    Not(a)b + aNot(b)
    And(Not(a),b) + And(a,Not(b))
    Or( And(Not(a),b) , And(a,Not(b)) ) // Final simplification

### HDL code
From the last line in the last section (Final Simplification) we see that we'll need:

    Not(a) = nota
    Not(b) = notb
    And(nota,b) = and1
    And(a,notb) = and2
    Or(and1,and2) = out

So we can construct it as follow:

    CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
        Not(in=a,out=nota);
        Not(in=b,out=notb);
        And(a=nota,b=b,out=and1);
        And(a=a,b=notb,out=and2);
        Or(a=and1,b=and2,out=out);
    }