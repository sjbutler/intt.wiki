# INTT &mdash; Identifier Name Tokenisation Tool

## Introduction
INTT is a library for tokenising identifier names. Written in Java INTT attempts to solve a number of problems concerning the tokenisation of identifier names. Identifier names can be tokenised relying on typographical boundaries, so, for example, ```anIdentifierName``` and ```an_identifier_name``` will both yield the list of tokens: ```{an, identifier, name}```. All developers will have created identifier names with ambiguous token boundaries, quite probably without having realised. The problem is that for software to check identifier name structure in an IDE, or to split names to support code search, concept location, automated code reuse, the ability to identify the tokens present in a name improves the quality of the program output. 

So, what are ambiguous token boundaries? An ambiguous token boundary occurs where the developer thinks or perceives that there is a boundary, but software may struggle to identify the boundary. The idea is perhaps better understood when the conventional typographical boundaries are defined. The separator character, such as an underscore, defines a boundary between two tokens very precisely, and may be identified algorithmically with ease. The exception is, of course, where a developer has deliberately inserted separator characters to divide words, e.g. ```an_iden_ti_fier_na_me```. A human can still read the name, but programmatically it is more difficult to identify the tokens. The other conventional typographical boundary is the transition from lower to upper case as in ```anIdentifierName```, where, unless the developer has been devious, the typographical transition occurs at token boundaries. All other token boundaries are ambiguous as are an absence of token boundaries. A rather strong statement.   


## Future Plans


