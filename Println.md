## Argumentos a la macro println!

A la macro println! se le pueden pasar argumentos para imprimirlos en la salida estandar, pueden ser variables o los propios argumentos que le mandemos

* Pasandole los arguentos directamente

```rust
fn main(){
    println!("Aprendiendo {}", "Rust")
}
```

Salida: 

```
Aprendiendo Rust
```

* Pasandole variables al println!

```rust
fn main(){
    let lenguaje = "Rust";
    println!("Aprendiendo {}", lenguaje);
    // También podrías hacer 
    //println!("Aprendiendo {lenguaje}");
}
```

salida:

```
Aprendiendo Rust
```