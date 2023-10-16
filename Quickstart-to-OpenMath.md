> This page is a summary of the official documentation linked in the [References](#references) section.

## Introduction

Let's say you want to represent an ecuation. You can use encodings like Presentation MathML or LaTeX and you would get it nicely rendered, like:

$ey + 2 = sin(A)$

Now imagine you need an algorithm to manipulate this expression (for example, to normalize or evaluate it). You need to parse it and some questions arise: is $ey$ the product of $e$ and $y$ or a single variable? Is $e$ the Euler constant and $sin$ the sine function? We can't know, because there is no semantic information in this encoding!

**OpenMath** is a standard to represent mathematical objects with their semantics. Each symbol in a mathematical object has a prestablished definition, so an algorithm always has enough context to tell them apart.

For this, OpenMath uses two concepts:

- **OpenMath object**: encoding to represent mathematical objects themselves.
- **Content Dictionaries** (CDs): collection of definitions of mathematical symbols that compose OpenMath objects.

An application will use a set of CDs, which tell other applications what symbols it is able to understand, and thus, what objects it is intended to manipulate. The OpenMath society manage a set of basic dictionaries, but any programmer can elaborate their own.

For example, the following OpenMath object (encoded in XML), represents $2+5$:

```XML
<OMOBJ cdbase="http://www.openmath.org/cd">
    <OMA>
        <OMS cd="arith1" name="plus">
        <OMI>2</OMI>
        <OMI>5</OMI>
    </OMA>
</OMOBJ>
```
Any application that understands the CD named `arith1`, located in `http://www.openmath.org/cd`, should be able to understand this object.

## Mathematical objects

WIP

## Content Dictionaries

WIP

## References
- [OpenMath, A Technical Overview](https://openmath.org/technical/) - *openmath.org*
- [The OpenMath Standard](https://openmath.org/standard/om20-2019-07-01/omstd20.html) (version 2.0r2) - *openmath.org*