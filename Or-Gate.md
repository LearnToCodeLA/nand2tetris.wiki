## Canonical Representation
The following will show you how to go about solving the Or Gate using a Canonical strategy. 

#### Or (Exclusive Or) Truth Table
    a  b  | out
    0  0  |  0
    0  1  |  1 *
    1  0  |  1 *
    1  1  |  1 *

#### Truth Table to Canonical Representation
From the Or truth table above we see that there are two instances where the output is equal to 1:

    a  b  
    0  1
    1  0
    1  1

We can then start setting up the canonical representation of these:

    01 OR 10 OR 11

Which then gets translated into the following:

    'ab OR a'b OR ab   // 01 becomes 'ab, 10 becomes a'b, 11 becomes ab
    'ab + a'b + ab     // replace OR with a plus sign

* a for a, b for b
* ' (single quote) in front of a letter to denote NOT
* \+ to denote OR

#### Change to Not & And
We can then group them together and start to simplify them:

    'ab + a'b + ab
    // TODO: SIMPLIFICATION PROCESS
    Not( And(Not(a),Not(b)) ) // Final simplification

### HDL code
From the last line in the last section (Final Simplification) we see that we'll need:

    Not(a) = nota
    Not(b) = notb
    And(nota,notb) = and1
    Not(and1) = out

So we can construct it as follow:

    CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
	Not(in=a,out=nota);
	Not(in=b,out=notb);
	And(a=nota,b=notb,out=ando);
	Not(in=ando,out=out);
    }