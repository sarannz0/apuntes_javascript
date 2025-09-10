Un **objeto** es una colección de pares clave-valor, donde las **claves (keys)** son strings o symbols, y los **valores (values)** pueden ser cualquier tipo de dato: primitivos, funciones u otros objetos.

👉 Es la base de la programación en JavaScript, ya que estructuras como `Array`, `Function`, `Date`, `RegExp`, e incluso `Math`, son objetos.

- Usando object literal (forma más común)
const persona = {
  nombre: "Ana",
  edad: 25,
  saludar: function() {
    return `Hola, soy ${this.nombre}`;
  }
};

console.log(persona.nombre);  // Ana
console.log(persona.saludar()); // Hola, soy Ana

const carro = new Object();
carro.marca = "Toyota";
carro.modelo = "Corolla";

Un array es un objeto especial en JavaScript que almacena elementos indexados numéricamente (empezando en 0).
Ejemplo:
let frutas = ["manzana", "banana", "pera"];
console.log(frutas[0]); // "manzana"
console.log(frutas[2]); // "pera"



// Forma literal (más usada)
let numeros = [1, 2, 3, 4, 5];

// Usando el constructor
let colores = new Array("rojo", "verde", "azul");

// Array vacío
let vacio = [];




 Propiedades de los Arrays
length: número de elementos en el array.
Los índices comienzan en 0.
Pueden almacenar valores mixtos.
let datos = [42, "texto", true, {nombre: "Ana"}, [1,2,3]];
console.log(datos.length); // 5
console.log(datos[3].nombre); // "Ana"
console.log(datos[4][1]); // 2



{
  "nombre": "Steven",
  "edad": 25,
  "esEstudiante": false,
  "hobbies": ["programar", "leer", "gym"],
  "direccion": {
    "ciudad": "Bogotá",
    "pais": "Colombia"
  },
  "altura": null}



### Operaciones permitidas

- Suma: `a + b`
- Resta: `a - b`
- Multiplicación: `a * b`
- División entera: `a / b`
- Potencia: `a ** b`
- Módulo: `a % b`
- Comparaciones: `<, >, ==, ===`

### Métodos

- `.toString(radix)`
- `.valueOf()`
