# Weighted Distribution
The dist operator allows you to create weighted distribution. **dist** is an operator that takes a list of values and weights.
The value which is more weight, the occurrence of that value in randomization is more. The **dist** operator is helpful whenever to have weighted distribution during randomization. 

There are two types of distribution operators.

## 1.  := operator
The  := operator assigns the specified weight to the item or , if the item is a range , specified value to every value in the range. 

**Syntax**

`value := weight`

     packet dist {5 := 10, [8:10] := 20};
 
      for packet == 5 , weight 10

      packet == 8 , weight 20

      packet == 9 , weight 20

      packet == 10 , weight 20

**Lab link**

**lab output link**


## 2. :/ operator

The :/ operator assigns the specified weight to the item or,  if the item is a range,  to the range as a whole. If there are n values in the range, the weight of each value is range_weight / n

For range of value ([ range1 : range2]);

assign weight/ (num of value) to each value in that range.

**Syntax**

` value :/ weight`

        var dist { 5 :/ 10, [10:12] :/ 8 };

        for var == 5, weight 10

        var == 8, weight 8/3

        var ==9 , weight 8/3

        var == 10, weight 8/3

**Lab link**

**lab output link**


# Implication Constraint

The implication operator is used to declare the conditional relations between two variables. The implication operator is placed between the expression and constraint

implication operator is denoted by Implication operator is denoted by the symbol **->**   

## Implication operator 

The implication operator **->** is used in a constraint expression to show conditional relationship between two variables . The implication operator is placed between the expression and constraint.

If the expression on the LHS of implication operator **->** is true , then the constraint expression on the RHS will be satisfied. If the LHS is not true, then RHS expression is not considered.

**Lab link**

**lab output link**


## if-else Constraint
 The **if-else**  block allows conditional execution of constraint . If the expression is true, all the constraints in the first constraint-block must be satisfied, otherwise all the constraints in the optional else constraint must be satisfied.  


**Lab link**

**lab output link**





























# Inside constraint
 The inside keyword is used to check if a given value is lies within the range.
The values contain by the inside block can be variable, constant or range.
 
In inside block, we write inside keyword followed by curly braces{}

**Syntax**
 
 `constraint const_name { variable inside { values or range };}`

**Lab link**

**lab output link**


# Inverted inside

The inverted inside is opposite of inside operator. It can be achieved by just placing a not symbol **!** before it. 

**Syntax**
` constraint const_name { !(variable inside { values or range });}`

**Lab link**

**lab output link**

### Bidirectional constraint     
Constraints are solved bidirectionally, which means constraints on all random variables will be solved parallel.    
Constraints solve parallelly for all random variables and make sure no constraint fails.




