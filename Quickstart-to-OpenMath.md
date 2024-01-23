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
The symbol `plus`, defined in the official `arith1` dictionary (located in `http://www.openmath.org/cd`), represents the arithmetic addition. So any application that understands the official `arith1` dictionary, should be able to understand this object.

## Mathematical objects

> There are several encodings for OpenMath objects, but we're gonna stick with XML for the examples. In other sections, additional encodings like JSON or Popcorn will be explained.

The standard groups *basic* objects (the leaves of the object tree) and *compound* objects (the intermediate nodes).

### Basic objects

#### Integers

Integers are encoded using the **`OMI`** element.

```xml
<OMI>42<OMI>
```

#### Floating point

Floating point numbers are encoded using the **`OMF`** element. They have two **mutually exclusive** attributes:


Attribute|Description
--|--
`dec`|Base 10 representation of the floating point value.
`hex`|Base 16 representation of a IEEE double.

```xml
<OMF dec="3.1415"/>
```

#### Character strings

Strings are encoded using the **`OMSTR`** element. The content is interpreted as Unicode.

```xml
<OMSTR>Foo Bar</OMSTR>
```

#### Bytearrays

Bytearrays are encoded using the **`OMB`** element. The content is interpreted as base64.

```xml
<OMB>WW91IGZvdW5kIG1lIQo=</OMB>
```

#### Symbols

Symbols are encoded using the **`OMS`** element. They have three attributes:

Attribute|Description
--|--
`name`|Name of the symbol.
`cd`|Name of the CD that defines the symbol.
`cdbase`| (_Optional_) URI to disambiguate between two content dictionaries with the same name.

```xml
<OMS cdbase="http://openmath.org/cd" cd="arith1" name="plus"/>
```

#### Variables

They are encoded with the **`OMV`** element, in its only attribute `name`.

```xml
<OMV name="x"/>
```

### Compound objects

#### Applications

Applications are encoded with the **`OMA`** element. They use a sequence of one or more mathematical objects. The first one is the function or predicate to apply and the rest are its arguments. When the function is a symbol (OMS element), which usually is, the description in its CD will tell you how the application arguments must be interpreted.

In this example, the `power` symbol from the official `arith1` dictionary, takes two arguments to represent a power: the first argument as the base and the second as the exponent. So $x^2$ is represented as:

```xml
<OMA> 
    <OMS cd="arith1" name="power"/>
    <OMV name="x"/>
    <OMI>2</OMI>
</OMA>
```

#### Bindings

Bindings are encoded within the **`OMB`** element. It contains a list of 

#### Attributions


#### Errors

## Content Dictionaries

WIP

## References
- [OpenMath, A Technical Overview](https://openmath.org/technical/) - *openmath.org*
- [The OpenMath Standard](https://openmath.org/standard/om20-2019-07-01/omstd20.html) (version 2.0r2) - *openmath.org*