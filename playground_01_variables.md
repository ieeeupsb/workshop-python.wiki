# Playground 01 - Variables

## Numbers

```python

anInt = 3
alsoAnInt = int(3.0)
yetAnotherInt = int("3")

aFloat = 3.0
alsoAFloat = float(3)

a, b = 3, 4.1

#print(a/b) # division operator always returns floats
#print(a//b) #floor division


#print(b**a) # 4.1 to the 3rd power

unicorn = 1 + 2j #python has in-built complex numbers :D

#print(unicorn.real)
#print(unicorn.imag)

#most built-in operators support complex numbers
```

## Strings

```python

aChar = "3" #this is actually just a one character long string
aString = "333333"
alsoAString = '3333333'


normalString="C:\numbers"
#raw strings
rawString = r"C:\numbers" #notice the r before the string

tripleQuotedString="""\
This kind of string can span multiple

lines
        and keeps its
            formatting!
"""

coolString = "The quick brown fox jumped over the lazy dog"

index0 = coolString[0]
index5 = coolString[5]

lastChar = coolString[len(coolString)-1]
alsoLastChar = coolString[-1]

secondToLastChar = coolString[-2]

firstChar = coolString[-len(coolString)]

coolSlice = coolString[4:23]

coolSliceFromBeginning = coolString[:23]

coolSliceToEnd = coolString[4:]

pointlessSlice = coolString[::]

jumpingSlice = coolString[4:23:2]

gnirtSlooc = coolString[::-1]

gnirtSloocSlice = coolString[0: 23][::-2] #negative steps need to on an extra slicing operation

pp = "pen pineapple"
ap = "apple pen"

concatenation = pp + ap

repeatedString = "3" * 3

mixedTypeConcatenation = str(3) + "3"

#coolString[0] = "l" can't do this because strings in python are immutable (though you can just as easily create a new string)


```


"""Lists"""

aList = [0, 3.0, "totally a number", 1+2j, [1, 2]]
anotherList = [1, 2, 3, 4, 5]
yetAnotherList = [6, 6, 6] * 6 + [1, 1, 1]

fusionList = (aList + anotherList)

nestedList = aList[-1]

elementOfNestedList = aList[-1][0] # same as nestedList[0]

anotherList[0] = "zero" #lists, contrary to strings, are mutable
del anotherList[1:3]
#print(anotherList)

evenNumberList = list(range(0, 201, 2))
oddNumberList = list(range(201, 0, -2))[::-1]



"""End of Lists"""
