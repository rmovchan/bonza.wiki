# Bonza Framework

## Introduction

Bonza Framework is designed to simplify writing and maintaining web applications by implementing a declarative, XML-based, language for defining _applets_ - objects that have visual representation and behavior. An applet is attached to an element on a web page and determines its content and reaction to events. Applets can be nested to create a web page of an arbitrary complexity.

## The Bonza language

The design of the Bonza language is based on the following principles:
* declarative paradigm
* static typing
* loose coupling

### Applets

An applet is defined as an XML element with the following structure:

     <applet name="name">
         header
         state section
         init section
         view section
         handle section
         receive section
     </applet>

### Libraries
