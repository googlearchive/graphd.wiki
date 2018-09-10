# Code cleanups


https://github.com/google/graphd/issues/8

These all need to be investigated - if you'd like to resolve any of these issues, it would be helpful to produce evidence either for or against these issues.

### Completion of error handling

Add more error handling for return values from functions like the following?
- [fputs](http://pubs.opengroup.org/onlinepubs/9699919799/functions/fputs.html "Put a string on a stream.") ⇒ [gdp_token_printf](https://github.com/google/graphd/blob/22f110c328acab9cb79c0972c78ff52eb8ef25c2/libgdp/gdp-token.c#L211)
- [graphd_value_text_strdup](https://github.com/google/graphd/blob/22f110c328acab9cb79c0972c78ff52eb8ef25c2/graphd/graphd-value.c#L390 "Duplicate a piece of text.") ⇒ [graphd_smp_status_append_to_list](https://github.com/google/graphd/blob/22f110c328acab9cb79c0972c78ff52eb8ef25c2/graphd/graphd-smp-forward.c#L180)


### Reserved Identifier violation

Identifiers like “[`_ADDB_ACCESS_H`](https://github.com/google/graphd/blob/22f110c328acab9cb79c0972c78ff52eb8ef25c2/libaddb/addb-gmap-access.h#L13 "Update candidate")” and “[`__GRAPHD_AST__`](https://github.com/google/graphd/blob/e1225372d8460c42cb5066c30c01061e9ae75e40/graphd/graphd-ast.h#L13 "Another update candidate")” [do not fit](https://www.securecoding.cert.org/confluence/display/c/DCL37-C.+Do+not+declare+or+define+a+reserved+identifier#DCL37-C.Donotdeclareordefineareservedidentifier-NoncompliantCodeExample%28IncludeGuard%29 "Do not use identifiers which are reserved for the compiler implementation.") to the expected naming convention of the C language standard.


### Unnecessary Null Pointer Checks
[Extra null pointer checks are not needed in functions](https://stackoverflow.com/questions/18775608/free-a-null-pointer-anyway-or-check-first "Free a null pointer anyway or check first?") like the following.

* https://github.com/google/graphd/blob/22f110c328acab9cb79c0972c78ff52eb8ef25c2/graphd/graphd-constraint.c#L167
* https://github.com/google/graphd/blob/22f110c328acab9cb79c0972c78ff52eb8ef25c2/libcl/cl-destroy.c#L39