# Naming Conventions 
## Names

Names (variables, functions)  should be meaningful
\
Should reveal intent: what is it used for?
\
Do not use abbreviations unless they are well-known (Ip, Url, Http)
\
Use the domain names
\
Names should be consistent

## Functions

Function names should be good (See above).
\
Functions should be short. They should do one thing. 
\
Don’t be afraid to split a function into several private functions
\
If you have more than a few layers of indenting, your function is probably too big.
\
Don’t repeat yourself.

# Comments

Explain yourself in comments please.
\
If you change some code, change the comment too. (Don’t leave comments hanging if you change the code!)

# Style Guide

We will attempt to follow the [Kotlin style guide](https://developer.android.com/kotlin/style-guide) from the Android Developers site.
\
See below for some highlights from this document.

### Braces

* No line break before the opening brace.
* Line break after the opening brace.
* Line break before the closing brace.

For example:

```kotlin
// Wrong
if (condition)
{
    // Statements.
}

// Right
if (condition) {
    // Statements.
}
```

### Indentation

* Indentation with four spaces.

### Spacing

Add one space
* After commas.
* Before opening braces.
* On each side of binary operators.

For example:
```kotlin
// Wrong
val list = listOf(1,2)

// Right
val list = listOf(1, 2)



// Wrong
class Map{ /*...*/ }

// Right
class Map { /*...*/ }



// Wrong
val four = 2+2

// Right
val four = 2 + 2
```