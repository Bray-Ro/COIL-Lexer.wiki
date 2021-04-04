# Documentation

***

## Introduction
Before we start getting into setting up the COIL lexer library and writing some code, We first have to ask ourselves, "What is the COIL lexer library?". 


The COIL Lexer library is a part of the COIL framework, A framework that allows for easier development of Compilers and Interpreters. 
The COIL framework is split into multiple, modular libraries that may be used separately, but are designed to work extremely well with each other. The main parts of COIL are:
<br>
</br> 
- The Lexer, or Lexical analyser 
- The Parser
***
Today, We will be looking at the Lexer, This part of the COIL framework splits a program into a series of "Tokens". These tokens can then be used to help make sense of the program and will allow the Parser to generate a thing called an "AST", Or Abstract Syntax Tree; We will cover this step in more detail in the Parser documentation. 

<br>
</br>
<p><b>Below is a Schema that outlines the basic operation of the lexer</b></p>
<img src="https://github.com/Commander-Business-Machines/COIL-Lexer/blob/main/docs/images/diagram-1.png" alt="A schema that outlines the basic operation of the lexer" width="366" height="643" />
<br>
</br>
Now, What exactly is this doing?

- The Lexer is given a simple program to create a function called "main"
- The Lexer splits the program up into smaller pieces called "Tokens"
<br>
</br>
These tokens contain information such as, 

- The series of characters or string that make up the token
- The type. This is a variable that can be set to one of 8 types. 
- The ID of the token, An integer that represents the token. 
<br>
</br>
Don't worry too much about remembering all this at the moment, as we will go through all of this in more depth later on. 


***

## Table of contents
- [Setup and installation ](https://github.com/Commander-Business-Machines/COIL-Lexer/wiki/Setting-up-the-COIL-Lexer)
