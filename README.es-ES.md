

# jdn

Notación de datos de Janet. Un conjunto de envoltorios de conveniencia alrededor de la API del analizador de Janet.

# Ejemplos rápidos

```
(import jdn)

(jdn/encode @[1 nil 2])
"@[1 nil 2]"
(jdn/decode-values "")
@[]
(jdn/decode-values "a b c")
@[a b c]
(jdn/decode "a b")
a
(jdn/decode "nil")
nil
```
