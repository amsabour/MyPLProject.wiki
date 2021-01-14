**Define variables:**  
```
(define var-name expr)
```

**Define functions:**
```
(define (function-name param-1 param-2 ...) expr)
``` 

**If:** 
```
(if test-expr then-expr else-expr)
(when test-expr then-expr)
```  

**and & or:** 
```
(and expr-1 expr-2 expr-3 ...)` `(or expr-1 expr-2 expr-3 ...)
```  

**Cond:** 
```
(cond 
  [cond-expr-1 result-expr-1]
  [cond-expr-2 result-expr-2]
  [cond-expr-3 result-expr-3]
  [else else-expr]
)
```

**Case:**
```
(case key
  [(expr-1 expr-2 ...) result-expr-1]
  [(expr-3 expr-4 ...) result-expr-2]
  [(expr-5 expr-6 ...) result-expr-3]
  [else else-expr]
)
```

**Sequencing (Multi line code):**
```
(begin
 arg-1
 arg-2
 arg-3
 ...
)
```

**Create list:**
```
(cons 'a (cons 'b (cons 'c '())))
'(a b c)
(list 'a 'b 'c)
```

**List manipulation:**
```
(car '(a b c))   -> 'a
(cdr '(a b c))   -> '(b c)
(cadr '(a b c))  -> 'b
(cddr '(a b c))  -> '(c)
(caddr '(a b c)) -> 'c
```

**List functions:**
```
(null? L) ----- Is empty or not
(list? L) ----- Is list or not
```

**Map one list to another:**
```
(map f L) ----- returns a new list by applying f to each element of L
```

**Lambda Expressions (Functions without names):**
```
(lambda (arg-1 arg-2 ...) expr)
```

**Change value:**
```
(set! var value)
(set-car! list-name value)
(set-cdr! list-name new-list)
```

**Do loops:**
```
(do 
  ((var1 init1 update1)
   (var2 init2 update2)
   ....)
  
  (termination-cond return-val)
  
  loop-body
)
```



