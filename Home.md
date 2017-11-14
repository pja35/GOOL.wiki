GOOL is a free object-oriented code translation software under the terms of the GNU General Public License (v3).

You may find further informations about the copyright terms on the license page:
[[License]]

The project has lead to an academic publication: see the paper `The GOOL system: a lightweight object-oriented programming language translator` ([DL ACM](http://dl.acm.org/citation.cfm?id=2633301.2633306&coll=DL&dl=GUIDE&CFID=399680425&CFTOKEN=73260069) or [ICOOOLPS](http://dl.acm.org/citation.cfm?id=2633301.2633306&coll=DL&dl=GUIDE&CFID=399680425&CFTOKEN=73260069) )and the slides ([ICOOOLPS 14 Slides](https://www.dropbox.com/s/5xsrnu39w69rfmv/gool_icooolps.pdf)).

# Overview

The most widely used Object-Oriented Programming languages (Java, C++, C#, Python, Objective C) are all roughly the same; so long as one does not enter device-dependent programming (GUI, H/W, ...). The core constructs of these languages can be translated into one another.

GOOL stands for General Object-Oriented Language. It is not yet another concrete language, but rather, an abstract intermediate language which stands for whatever is common in all these Object-Oriented Programming (OOP) languages. At the moment the GOOL system takes a Java or C++ input and produces a Java, C++, C# or Python output. Thus, as it stands, the GOOL program is a lightweight core-Java (or core-C++) to core- C++, C#, Java, Python translator generating clean, readable code.

However, everything is done so that, in the future, the GOOL program takes other OOP languages as inputs, and produces other OOP languages as outputs. Indeed, the structure of the project is so that more input/output languages can be added, and more primitives be recognized/generated.

Still, the final objective is not to reach a comprehensive translator. The aim is to provide a tool that lets you write device-independent pieces of programs for many output languages, in one go. The device-dependent pieces of program do not prevent you from using GOOL; although they will not be implemented into the output language, they will still be translated in a generic, syntactic manner.

# User

* [[Installation]]
* [[Usage]]
* [[Scope/specifications|Scope and specifications]]
* [[Libraries support]]

# Developer

* [[What to do next?]]
* [[How does it work?]]
 * [[The library manager]]
* [[Workflow]]

# About

* [[Credits]]
* [[License]]