## Introduction
State options have been added in MCM 2.0 to provide a better method of organizing the event handler code.

However, due to the fact that mod authors are already used to the classic API, or made huge menus that would take a long time to convert, state options will not replace the default API. But if you are interested in writing better code, or if you're facing scalability issues, consider using them.

## Motivation
As explained in the other guides, the original method of identifying single options is by option ID.

A generic example:
```
int aOID
int bOID
int cOID

event OnPageReset(string page)
	aOID = AddToggleOption("A", true)
	bOID = AddToggleOption("B", true)
	cOID = AddToggleOption("C", true)
endEvent

event OnOptionSelect(int option)
	if (option == aOID) ; ... handle A
	elseIf (option == bOID) ; ... handle B
	elseIf (option == cOID) ; ... handle C
	endIf
endEvent

event OnOptionDefault(int option)
	if (option == aOID) ; ... handle A
	elseIf (option == bOID) ; ... handle B
	elseIf (option == cOID) ; ... handle C
	endIf
endEvent

event OnOptionHighlight(int option)
	if (option == aOID) ; ... handle A
	elseIf (option == bOID) ; ... handle B
	elseIf (option == cOID) ; ... handle C
	endIf
endEvent
```