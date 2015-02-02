## Introduction

Bonza Framework is designed to simplify writing and maintaining web applications by using a declarative, XML-based, language for defining _applets_ - objects that have visual representation and behavior. An applet is attached to an element on a web page and determines its content and reaction to events. Applets can be nested to create a web page of an arbitrary complexity.

## The Bonza language

The design of the Bonza language is based on the following principles:
* declarative paradigm
* static typing
* loose coupling

### Data Types

* `<integer/>`
* `<number/>`
* `<string/>`
* `<array>` _data-type_ `</array>`
* `<tag name="?">` _data-type_ `</tag>` or `<tag name="?" />`
* `<all>` _members_ `</all>`
* `<any>` _variants_ `</any>`
* `<func>` _argument-type_ _result-type_ `</func>`
* `<action/>`
* `<applet name="?" />`
* `<type name="?" />`

### Expressions

* `<calc value="?">` _statements_ `</calc>`
* `<str text="?">` _statements_ `</str>`
* `<group>` _statements_ `</group>`

### Statements

* `<def name="?">` _expression_ `</def?`
* `<test cond="?">` _statements_ `</test>`
* `<all>` _statements_ `</all>`
* `<any>` _statements_ `</any>`

### Applets

An applet is defined as an XML element with the following structure:

`<applet name="?">`  
_header_  
_state section_  
_init section_  
_view section_  
_handle section_  
_receive section_  
`</applet>`  

where `"?"` (the value of the `name` attribute) is the name of the applet,  
_header_ is a `<doc>` element containing the general information about the applet, such as its title, purpose and author,  
_state section_ is a `<state>` element  
_init section_  
_view section_  
_handle section_  
_receive section_  

### Libraries