This page documents proposed versions of certain PAMELA test files with colons
removed in fields and modes. _NOTE:_ transitions are still composite keywords `: FROM-MODE : TO-MODE`.

_NOTE:_ in the circuit2 example psw field pwr takes precedence over the pclass arg (except to initialize TP2)  
_This is a good example in making the precedence ordering clear._

* [[circuit2.pamela|https://github.com/tmarble/pamela/blob/issue-86/test/pamela/pending/circuit2.pamela]]
* [[quadcopter2.pamela|https://github.com/tmarble/pamela/blob/issue-86/test/pamela/pending/quadcopter2.pamela ]]
* [[isr-htn2.pamela|https://github.com/tmarble/pamela/blob/issue-86/test/pamela/pending/isr-htn2.pamela ]]
* [[issue-81-nocolons.pamela|https://github.com/tmarble/pamela/blob/issue-86/test/pamela/pending/issue-81-nocolons.pamela ]]

While these examples show how we've changed the syntax for fields from keywords (symbols prefixed with a colon) to symbols, it makes the same syntax change for modes, which is beyond what I originally proposed.  Although I have less confidence in my understanding of how modes will be used in Pamela, it seems clearer to designate modes as keywords since:

* They are inherently self-evaluating (albeit with an implicit wrapper of `(mode-of <pclassName> <mode>)`.  
* Drawing inspiration from Lisp, keywords are self-evaluating
* In contrast, fields have values, so are references that are evaluated (dereferenced) to some value
* Keeping modes as keywords has the advantage that modes are visually clearly different from field symbols

After discussing this with Paul and Prakash, we agree that while field names should indeed be changed to non-keyword symbols, modes should be unchanged. 