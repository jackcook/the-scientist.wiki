# Intent

The scientist should be able to answer a wide variety of physics-related questions. It needs to be able to independently figure out what the user is asking for and act accordingly.

## Informational

Informational questions are relatively vague questions asking about generic physics information. These questions will be responded to with the contents of a markdown file.

> e.g. What is a scalar? / What is a vector?

There are fairly few ways to word these questions, so they will be matched by a list of regexes.

## Knowledge-based

Knowledge questions are asking for a piece of information that has a one-line answer.

> e.g. What equations can I use to solve for the magnitude of a vector?

## Test

Test questions are extremely specific questions that are looking for one concrete answer. These will be seen at the end of a review book chapter, or on a worksheet or test.

> e.g. A vector is given by its components, A(x) = 2.5 and A(y) = 7.5. What angle does vector A make with the positive x-axis?