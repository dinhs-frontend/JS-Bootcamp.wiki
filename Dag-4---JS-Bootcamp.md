# Concept

## Scope
De huidige context. De context zijn waar in de value en expressions zichbaar zijn of kan verwezen worden.

Soorten Scope
* Global scope VS
* Local scope

* Function scope VS
* Block scope

## Hoisting
Laat declarations en variable en function blijven werken ook al staat het boven aan je code. Het staat dus al in zijn geheugen.  het maakt dan niet uit of je in het begin declareerd of daarna.


***
function dogName(name) {
  console.log("My dog name is " + name);
}

DogName("cumcumber")
***
DogName("cumcumber")

function dogName(name) {
  console.log("My dog name is " + name);
}
***
