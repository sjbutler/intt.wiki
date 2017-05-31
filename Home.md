# INTT &mdash; Identifier Name Tokenisation Tool

## Introduction
INTT is a library for tokenising identifier names. Written in Java INTT attempts to solve a number of problems concerning the tokenisation of identifier names. Identifier names can be tokenised relying on typographical boundaries, so, for example, ```anIdentifierName``` and ```an_identifier_name``` will both yield the list of tokens: ```{an, identifier, name}```. All developers will have created identifier names with ambiguous token boundaries, quite probably without having realised. The problem is that for software to check identifier name structure in an IDE, or to split names to support code search, concept location, automated code reuse, the ability to identify the tokens present in a name improves the quality of the program output. 

So, what are ambiguous token boundaries? 


## Future Plans


