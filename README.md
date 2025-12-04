# Saludos en Go

Este paquete proporciona una forma simple de obtener saludos en Go.

## Instalación
Eejcuta el siguiente comando para instalar el paquete:
```bash
go get -u gituhb.com/javierac10/greetings
```

## Uso
Aquí tienes un ejemplo de cómo utilizar el paquete en tu códigoÑ

```go
package main

import (
    "fmt"
    "gituhb.com/javierac10/greetings"
)

func main() {
    message, err := greetings.Hello("Javier")

    if err != nil {
        fmt.Println("Ocurrió un error:", err)
        return
    }
    fmt.Println(message)
}
```
