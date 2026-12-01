<div align="center">

<a href="https://nodejs.org/en" target="_blank"><img src="https://user-images.githubusercontent.com/3438503/260495760-ca5d8c24-b382-43d9-8fbe-d905b4b208f0.png" width="260" alt="Logo de Node.js" /></a>

# Clase 10 de Node.js

### Kopius · The Academy · Cohort 05 · M3

**TypeScript en Node.js: tipos, interfaces, clases, decoradores y un proyecto funcional**

![Node.js](https://img.shields.io/badge/Node.js-24.x_LTS-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-7.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![ES Modules](https://img.shields.io/badge/ES_Modules-NodeNext-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![tsx](https://img.shields.io/badge/tsx-Dev_Runner-2D2D2D?style=for-the-badge&logo=tsnode&logoColor=white)

</div>

---

> [!NOTE]
> Hasta la Clase 9 escribimos toda la **Hospital REST API** en JavaScript puro. En esta clase damos el paso que da la industria: incorporamos **TypeScript** como capa de verificación estática sobre el mismo JavaScript que ya conocemos. El objetivo no es memorizar sintaxis, sino entender **qué problema resuelve el sistema de tipos, qué se borra al compilar y qué NO valida en tiempo de ejecución**. Cerramos con la **Tarea 016**: dejar un proyecto Node.js + TypeScript realmente funcional, con scripts de desarrollo, _build_ y arranque en producción.

## Mapa de planificación de la clase

| Bloque                            | Objetivo pedagógico                                                                                              | Entregable en el proyecto                                       |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **1. Qué es y por qué**           | Construir el modelo mental: tipos que existen solo en desarrollo y desaparecen al compilar                        | Decisión fundamentada de adoptar TypeScript y sus límites       |
| **2. TypeScript vs JavaScript**   | Distinguir lenguaje, compilador y runtime; conocer las tres formas de ejecutar TypeScript en Node.js             | Primera ejecución del mismo programa en JS y en TS              |
| **3. Tipos de datos**             | Modelar primitivos, literales, uniones, `any` / `unknown` / `never` y aprovechar la inferencia                    | `src/domain/types.ts`                                           |
| **4. Objetos e interfaces**       | Describir contratos estructurales y decidir entre `interface` y `type`                                           | Interfaces `Person` y `Doctor`                                  |
| **5. Tipos de arreglos**          | Distinguir y declarar los tipos de colección: arreglos, `readonly`, tuplas, `Record` y `Map`                     | Elección justificada del tipo de colección en cada caso         |
| **6. Clases y `this`**            | Encapsulamiento real (`#`) vs. de compilación (`private`), getters/setters con validación y pérdida de contexto  | Clase `User` con roles y permisos                               |
| **7. Decoradores**                | Entender la metaprogramación que sostiene NestJS, TypeORM y class-validator                                      | Decoradores `@Log`, `@Measure` y `@Required`                    |
| **8. Tarea 016**                  | Dejar un proyecto Node.js + TypeScript funcional con `dev`, `build`, `start` y `typecheck`                        | Proyecto compilando y ejecutándose en `dist/`                   |

---

## CONTENIDO

1. [¿Qué es y por qué TypeScript?](#1-qué-es-y-por-qué-typescript)
2. [TypeScript vs JavaScript](#2-typescript-vs-javascript)
3. [Tipos de datos](#3-tipos-de-datos)
4. [Objetos e interfaces](#4-objetos-e-interfaces)
5. [Tipos de arreglos](#5-tipos-de-arreglos)
6. [Clases, constructor, campos, getters, setters y `this`](#6-clases-constructor-campos-getters-setters-y-this)
7. [Decoradores](#7-decoradores)
8. [Tarea 016: proyecto Node.js configurado con TypeScript](#8-tarea-016-proyecto-nodejs-configurado-con-typescript)
9. [Referencias](#9-referencias)

---

## 1. ¿Qué es y por qué TypeScript?

**TypeScript** es un lenguaje _open source_ mantenido por Microsoft que se define como un **superconjunto de JavaScript**: todo archivo `.js` válido es también TypeScript válido, y TypeScript agrega por encima un **sistema de tipos estático** que se verifica mientras escribimos el código.

La afirmación más importante de toda la clase es esta:

> [!IMPORTANT]
> **Los tipos no existen en tiempo de ejecución.** El compilador de TypeScript los usa para revisar el programa durante el desarrollo y luego **los borra por completo**. Lo que finalmente ejecuta Node.js es JavaScript común, sin ninguna noción de tipos. Por eso TypeScript **no valida** los datos que llegan por HTTP, ni los de la base de datos, ni los de un archivo: solo valida lo que el programador declaró.

### El tipo como contrato verificable

Un tipo es una **promesa escrita sobre la forma de un valor**. JavaScript permite descubrir que la promesa se rompió recién en producción; TypeScript lo detecta en el editor:

```typescript
type User = {
  name: string;
  age: number;
};

function isAdult(user: User): boolean {
  return user.age >= 18;
}

const justine = { name: "Justine", age: 23 } satisfies User;

console.log(isAdult(justine)); // true
console.log(isAdult({ name: "Justine", age: "23" }));
//                                        ~~~~~~ error TS2322:
// Type 'string' is not assignable to type 'number'.
```

El error aparece **antes de ejecutar nada**: no hace falta escribir un _test_ que lo descubra, ni llegar a producción.

### ¿Por qué adoptarlo?

| Problema típico en JavaScript puro                                                                   | Qué aporta TypeScript                                                                                     |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Un `undefined` inesperado explota en producción porque nadie avisó que ese campo podía faltar         | `strictNullChecks` obliga a tratar `undefined` y `null` como casos explícitos en el código                |
| Un refactor de nombre de propiedad rompe tres archivos que nadie revisó                               | El compilador recorre todo el proyecto y falla en cada uso desactualizado                                 |
| Hay que abrir el archivo para saber qué campos tiene el objeto que devuelve una función               | El editor autocompleta y documenta la forma del valor directamente al escribir                            |
| Cada equipo documenta los contratos en un `README` que se desactualiza                                | La interfaz es documentación **verificada**: si miente, el build falla                                    |
| Se descubre en el _code review_ que una función recibe un tipo que no esperaba                       | El error aparece al escribir la llamada, no en la revisión                                                |
| Una librería de terceros cambió su firma y el proyecto se rompe en el próximo despliegue              | Los tipos publicados (`@types/*` o `.d.ts`) detectan el desajuste al instalar la nueva versión             |

### El costo real (no es gratis)

Ser honesto con las desventajas es parte de la formación profesional:

| Costo                                  | Detalle                                                                                                                        |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Paso de compilación**                | Hay que compilar antes de ejecutar en producción, o usar un _runner_ en desarrollo. Se agrega una herramienta a la cadena.      |
| **Configuración**                      | `tsconfig.json` tiene decenas de opciones y una mal configurada produce falsos errores o un `dist/` inútil.                     |
| **Tipos de terceros**                  | Una librería sin tipos obliga a instalar `@types/<paquete>`, escribir un `.d.ts` propio o recurrir a `any`.                     |
| **Curva de aprendizaje**               | Los genéricos, los tipos condicionales y la inferencia avanzada son un lenguaje propio dentro del lenguaje.                     |
| **Ceremonia en código muy dinámico**   | Patrones de metaprogramación intensiva (por ejemplo, _proxies_ genéricos) requieren _type assertions_ que agregan ruido.        |

### Lo que TypeScript NO reemplaza

> [!WARNING]
> **Tipos estáticos ≠ validación en tiempo de ejecución.** Si un cliente envía `{ "age": "23" }` por `POST /api/patients`, TypeScript **no lo detiene**: el tipo existe solo en tu editor, y en runtime ese `"23"` es un `string` real. La validación de entrada sigue siendo trabajo de la API (en la Clase 9 usamos `yup` para exactamente esto). La regla mental es: **TypeScript protege al programador; los esquemas de validación protegen al sistema**.

Ese malentendido es la causa número uno de incidentes en proyectos que adoptan TypeScript sin entenderlo.

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 2. TypeScript vs JavaScript

| Dimensión              | JavaScript                                                      | TypeScript                                                                    |
| ---------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Naturaleza**         | Lenguaje interpretado por el motor (V8, JavaScriptCore)         | Superconjunto de JavaScript con sintaxis de tipos                              |
| **Tipado**             | Dinámico y débil: el tipo vive en el valor                      | Estático y gradual: el tipo se declara y se verifica antes de ejecutar         |
| **Detección de errores** | En tiempo de ejecución (producción, idealmente en tests)      | En tiempo de compilación (editor y `npm run build`)                            |
| **Ejecución en Node**  | Directa: `node archivo.js`                                      | Indirecta: compilar con `tsc`, o usar un _runner_ / soporte nativo             |
| **Artefacto que corre**| El mismo archivo que se escribe                                 | JavaScript generado en `dist/` (los tipos fueron borrados)                     |
| **Ecosistema**         | Librerías publicadas como `.js`                                 | Mismas librerías + archivos `.d.ts` que describen sus tipos                    |
| **Paso de build**      | Opcional                                                        | Necesario para producción                                                      |
| **Interoperabilidad**  | —                                                               | Total: cualquier `.js` es consumible desde `.ts`, y el resultado es `.js`      |

### 2.1 El mismo programa en ambos lenguajes

```javascript
// greet.js — JavaScript
export function greet(name, times = 1) {
  return `Hola, ${name}`.repeat(times);
}
```

```typescript
// greet.ts — TypeScript
export function greet(name: string, times: number = 1): string {
  return `Hola, ${name}`.repeat(times);
}
```

La diferencia es únicamente **información de tipos**: el cuerpo de la función es idéntico. Nada de la lógica cambió.

### 2.2 Qué produce el compilador: borrado de tipos

Al compilar con `tsc`, las anotaciones desaparecen y el archivo resultante es JavaScript limpio:

```javascript
// dist/greet.js — resultado de compilar greet.ts
export function greet(name, times = 1) {
  return `Hola, ${name}`.repeat(times);
}
```

```mermaid
graph LR
    A["src/*.ts<br/>código + tipos"] --> B["tsc<br/>verifica tipos"]
    B --> C["dist/*.js<br/>tipos borrados"]
    B --> D["dist/*.d.ts<br/>solo tipos"]
    C --> E["node dist/app.js<br/>runtime sin tipos"]
    D --> F["consumidores<br/>autocompletado y chequeo"]
```

| Artefacto  | Contenido                                        | Para quién                                          |
| ---------- | ------------------------------------------------ | --------------------------------------------------- |
| `*.js`     | Código ejecutable, sin anotaciones               | Node.js en producción                               |
| `*.d.ts`   | Solo declaraciones de tipos, sin implementación  | Otros proyectos TypeScript que consumen tu paquete  |
| `*.js.map` | Mapa entre el JS compilado y el TS original      | Depuradores, para ver la línea real del `.ts`       |

### 2.3 Tres formas de ejecutar TypeScript en Node.js

| Ruta                                   | Comando                                | Cuándo conviene                          | Limitaciones                                                                                                                |
| -------------------------------------- | -------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Compilación con `tsc`**              | `npm run build` + `node dist/app.js`   | Producción y CI                          | Cada cambio exige recompilar                                                                                                 |
| **Runner en desarrollo**               | `tsx watch src/app.ts`                 | Día a día, con recarga automática        | Suma una dependencia de desarrollo                                                                                            |
| **Soporte nativo de Node**             | `node src/app.ts`                      | Scripts chicos, prototipos, sin build    | Solo acepta sintaxis **borrable**: no soporta `enum`, `namespace`, _parameter properties_ ni decoradores                      |

#### El soporte nativo de Node.js (y su límite)

Desde Node.js 22.6 el runtime puede ejecutar `.ts` directamente **borrando los tipos** (en Node.js 24 está habilitado por defecto). Funciona con anotaciones, interfaces, `type`, genéricos e `import type`:

```typescript
// src/erasable.ts
type Role = "ADMIN" | "DOCTOR";
const role: Role = "ADMIN";
console.log(`role=${role}`);
```

```bash
$ node src/erasable.ts
role=ADMIN
```

Pero **no** funciona con la sintaxis que requiere una transformación real. Con un archivo que usa decoradores, Node falla:

```bash
$ node src/app.ts
file:///.../src/app.ts:5
@Log("User")
^
SyntaxError: Invalid or unexpected token
```

| Sintaxis                                            | `node archivo.ts` | `tsx` / `tsc` |
| --------------------------------------------------- | ----------------- | ------------- |
| Anotaciones, interfaces, `type`, genéricos, `as`     | ✅                | ✅            |
| `import type` / `export type`                        | ✅                | ✅            |
| `enum`, `namespace` con código, _parameter properties_ | ❌ (requiere `--experimental-transform-types`) | ✅ |
| Decoradores                                          | ❌                | ✅            |

> [!TIP]
> **Decisión de esta clase:** como el temario incluye decoradores y clases con _parameter properties_, el proyecto de la Tarea 016 usa **`tsx` en desarrollo** y **`tsc` para el build**. El soporte nativo de Node queda como herramienta para scripts sueltos. Conocer ambos evita el error clásico de "copié un ejemplo de NestJS y no me corre con `node`".

### 2.4 Las extensiones `.js` en los imports (regla de ESM)

En un proyecto con `"type": "module"` y `module: "NodeNext"`, TypeScript **exige** que los imports relativos terminen en `.js`, aunque el archivo fuente sea `.ts`:

```typescript
// ✅ correcto: se escribe .js porque es lo que existirá en runtime
import { User } from "./domain/user.js";

// ❌ error TS2835: relative import paths need explicit file extensions
import { User } from "./domain/user";
```

La razón no es capricho: TypeScript **no reescribe rutas de import**. Lo que escribas es exactamente lo que Node intentará resolver en `dist/`. Como el archivo compilado será `dist/domain/user.js`, la ruta debe apuntar a `.js` desde el principio.

> [!NOTE]
> `import type` es la forma de importar **solo tipos**. Con `verbatimModuleSyntax` habilitado, TypeScript exige esa distinción: un tipo importado como valor genera un `import` real que en runtime no existe y termina en `SyntaxError`. Es la causa más común de errores al migrar proyectos ESM a TypeScript.

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 3. Tipos de datos

### 3.1 Primitivos

| Tipo      | Ejemplo                    | Nota                                                          |
| --------- | -------------------------- | ------------------------------------------------------------- |
| `string`  | `"Ana"`, `` `Hola ${x}` `` | Comillas simples, dobles o plantillas                          |
| `number`  | `42`, `3.14`, `-0.5`       | Un solo tipo para enteros y decimales (IEEE 754)               |
| `boolean` | `true`, `false`            | —                                                              |
| `bigint`  | `9007199254740993n`        | Enteros arbitrariamente grandes, sufijo `n`                    |
| `symbol`  | `Symbol("id")`             | Identificador único, útil como clave de propiedad              |
| `null`    | `null`                     | Ausencia **intencional** de valor                              |
| `undefined` | `undefined`              | Valor no asignado o propiedad inexistente                      |

### 3.2 Tipos especiales

| Tipo      | Qué significa                                          | Cuándo usarlo                                                              |
| --------- | ------------------------------------------------------ | -------------------------------------------------------------------------- |
| `any`     | Desactiva el chequeo: acepta todo y contamina lo que toca | Solo como último recurso al integrar código sin tipos                    |
| `unknown` | Acepta todo, pero **obliga a verificar antes de usar** | Entradas externas: `JSON.parse`, respuestas HTTP, `catch`                  |
| `void`    | Función que no devuelve valor útil                     | Callbacks, `console.log`, handlers                                         |
| `never`   | Valor que **nunca** puede existir                      | Funciones que siempre lanzan, y chequeo de exhaustividad                    |
| `object`  | Cualquier valor no primitivo                           | Rara vez se usa directamente; se prefieren interfaces                      |

La diferencia entre `any` y `unknown` es la que separa un proyecto seguro de uno que solo aparenta serlo:

```typescript
function shoutUnsafe(input: any) {
  return input.toUpperCase(); // compila; explota en runtime si input es un number
}

function shoutSafe(input: unknown) {
  if (typeof input !== "string") {
    throw new TypeError("Se esperaba un string");
  }
  return input.toUpperCase(); // aquí TypeScript ya sabe que es string
}
```

### 3.3 Uniones, literales y opcionales

```typescript
// Unión de literales: el tipo es exactamente uno de esos valores
type Role = "ADMIN" | "DOCTOR" | "RECEPTIONIST";

// Unión de tipos
type Identifier = number | string;

// Propiedad opcional: puede faltar (equivale a `string | undefined`)
type Doctor = {
  name: string;
  specialty?: string;
};

// Intersección: debe cumplir ambas formas
type Auditable = {
  createdAt: Date;
};
type AuditedDoctor = Doctor & Auditable;

const role: Role = "ADMIN";
const invalid: Role = "OWNER"; // error TS2322: '"OWNER"' is not assignable to type 'Role'
```

Este patrón —uniones de literales en lugar de `string` suelto— es el que hace que un `switch` sobre roles sea exhaustivo y que un typo se detecte al escribir.

### 3.4 Inferencia: no anotes lo que TypeScript ya sabe

```typescript
let count = 0; // inferido: number
count = "uno"; // error TS2322

const names = ["Ana", "Bruno"]; // inferido: string[]
const first = names[0]; // string | undefined con noUncheckedIndexedAccess

function double(value: number) {
  return value * 2; // retorno inferido: number
}
```

La regla profesional es: **anotá los bordes del sistema** (parámetros de funciones públicas, contratos, respuestas) y **dejá que TypeScript infiera el interior**. Anotar cada variable agrega ruido sin aportar seguridad.

### 3.5 `satisfies`: verificar sin perder el tipo específico

```typescript
type Role = "ADMIN" | "DOCTOR" | "RECEPTIONIST";
type Permissions = Record<Role, readonly string[]>;

const permissions = {
  ADMIN: ["patients:read", "patients:write", "users:manage"],
  DOCTOR: ["patients:read", "patients:write"],
  RECEPTIONIST: ["patients:read"],
} satisfies Permissions;

// Si falta un rol, el error aparece acá: falta 'RECEPTIONIST'
// A diferencia de `: Permissions`, conserva los tipos literales de cada clave.
```

### 3.6 `strict`: el interruptor que cambia todo

`"strict": true` no es una opción, es un conjunto. Las más importantes:

| Flag                          | Qué impide                                                                 |
| ----------------------------- | --------------------------------------------------------------------------- |
| `strictNullChecks`            | Usar `null` / `undefined` donde se espera un valor concreto                 |
| `noImplicitAny`               | Dejar parámetros sin tipo (que se conviertan silenciosamente en `any`)      |
| `strictPropertyInitialization` | Declarar una propiedad de clase sin inicializarla en el constructor         |
| `strictFunctionTypes`         | Pasar callbacks con firmas incompatibles                                     |
| `useUnknownInCatchVariables`  | Tratar el error de un `catch` como `any` sin verificar (lo vuelve `unknown`) |

> [!IMPORTANT]
> **Un proyecto nuevo se crea siempre con `strict: true`.** Migrar después cuesta diez veces más, porque el modo estricto descubre cientos de errores reales que el código no estricto venía ocultando. Nunca empieces con `strict: false` "para ir rápido".

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 4. Objetos e interfaces

En JavaScript los objetos son bolsas de propiedades: su forma se descubre en runtime. En TypeScript describimos esa forma con **`interface`** o **`type`**, y el compilador verifica que todo objeto que circule respete la descripción.

### 4.1 `interface` vs `type`

| Criterio                     | `interface`                                                  | `type`                                                       |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Qué describe**             | La forma de un objeto o contrato de clase                    | Cualquier tipo: unión, intersección, primitivo, tupla, mapeado |
| **Extensión**                | `extends` (y múltiples herencias)                            | `&` (intersección)                                           |
| **Declaración duplicada**    | Se fusiona (_declaration merging_)                           | Error: no se puede redeclarar                                |
| **Implementable por clases** | Sí, con `implements`                                         | Sí, si describe un objeto                                    |
| **Uniones**                  | No se pueden expresar                                        | Sí: `type Id = number \| string`                             |
| **Uso recomendado**          | Contratos públicos, entidades, APIs que otros consumen       | Uniones, tuplas, tipos utilitarios, alias internos            |

Regla práctica del curso: **`interface` para contratos de dominio** (lo que una clase implementa o un módulo expone) y **`type` para composición** (uniones, alias, transformaciones).

### 4.2 Tipado estructural: la forma importa, no el nombre

TypeScript es **estructural**: un objeto es compatible si tiene la forma esperada, sin importar cómo se llame su clase o interfaz.

```typescript
interface Person {
  readonly id: number;
  name: string;
  email: string;
}

// El objeto literal no declara `implements Person`, pero su forma coincide
const person: Person = {
  id: 1,
  name: "Ana Gómez",
  email: "ana@hospital.local",
};

person.name = "Ana G."; // ✅ propiedad mutable
person.id = 2; // error TS2540: Cannot assign to 'id' because it is a read-only property
```

> [!TIP]
> `readonly` en una interfaz es una restricción **de compilación**: impide reasignar la propiedad desde TypeScript, pero no congela el objeto en runtime (`Object.freeze` sí lo hace). Es la misma diferencia que veremos en la Clase 6 con `private`.

### 4.3 Propiedades opcionales, `readonly` e índice dinámico

```typescript
interface Doctor extends Person {
  role: "DOCTOR";
  specialty: string;
  yearsOfExperience?: number; // opcional
}

interface Cache {
  readonly [key: string]: string; // índice dinámico de solo lectura
}

const doctor: Doctor = {
  id: 3,
  name: "Carla Ruiz",
  email: "carla@hospital.local",
  role: "DOCTOR",
  specialty: "Cardiología",
};

console.log(doctor.yearsOfExperience ?? "sin dato"); // "sin dato"
```

### 4.4 Funciones como tipos

```typescript
type Comparator<T> = (a: T, b: T) => number;

const byName: Comparator<Person> = (a, b) => a.name.localeCompare(b.name);

interface UserRepository {
  findById(id: number): Promise<Person | undefined>;
  findAll(): Promise<readonly Person[]>;
  save(input: Omit<Person, "id">): Promise<Person>;
}

// Una implementación válida del contrato, sin heredar de nada
class InMemoryUserRepository implements UserRepository {
  private readonly users = new Map<number, Person>();
  private nextId = 1;

  async findById(id: number): Promise<Person | undefined> {
    return this.users.get(id);
  }

  async findAll(): Promise<readonly Person[]> {
    return [...this.users.values()];
  }

  async save(input: Omit<Person, "id">): Promise<Person> {
    const user: Person = { ...input, id: this.nextId++ };
    this.users.set(user.id, user);
    return user;
  }
}
```

`Omit<Person, "id">` es un **tipo utilitario**: construye un tipo con las propiedades de `Person` excepto `id`. Es la forma idiomática de expresar "los datos de entrada de una creación" sin duplicar la interfaz.

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 5. Tipos de arreglos

### Formas de declarar una colección

La forma de declarar una colección comunica intención: si se puede mutar, si la longitud es fija y qué tipo vive en cada posición.

| Forma                          | Significado                                                     | Cuándo usarla                             |
| ------------------------------ | --------------------------------------------------------------- | ----------------------------------------- |
| `string[]`                     | Arreglo de strings                                              | Sintaxis preferida, la más legible        |
| `Array<string>`                | Idéntico al anterior                                            | Solo cuando el tipo es complejo o genérico |
| `readonly string[]`            | Arreglo que no se puede mutar                                   | Retornos de funciones y parámetros        |
| `ReadonlyArray<string>`        | Idéntico al anterior                                            | Alternativa explícita                     |
| `[string, number]`             | Tupla: longitud y tipos fijos por posición                      | Pares clave/valor, retornos múltiples     |
| `readonly [string, number]`    | Tupla inmutable                                                 | Constantes de configuración               |
| `number[][]`                   | Matriz (arreglo de arreglos)                                    | Datos tabulares                           |
| `(string \| number)[]`         | Arreglo heterogéneo                                             | Cuando conviven varios tipos              |
| `Record<Role, string[]>`       | Objeto con claves conocidas y valores de un tipo                | Mapas de configuración                    |
| `Map<number, Person>`          | Colección clave/valor con API propia                            | Búsquedas por id                          |

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 6. Clases, constructor, campos, getters, setters y `this`

### 6.1 Estructura de una clase

```typescript
class User {
  // Campos declarados con su tipo
  readonly id: number;
  name: string;
  private role: Role;

  constructor(id: number, name: string, role: Role) {
    this.id = id;
    this.name = name;
    this.role = role;
  }

  describe(): string {
    return `${this.name} (${this.role})`;
  }
}
```

### 6.2 Modificadores de acceso

| Modificador        | Quién puede leerlo / escribirlo                                        | ¿Existe en runtime?     |
| ------------------ | ---------------------------------------------------------------------- | ----------------------- |
| `public` (default) | Cualquiera                                                             | Sí                      |
| `protected`        | La clase y sus subclases                                               | Sí                      |
| `private`          | Solo la clase (verificado por el compilador)                           | **Sí, con su nombre real** |
| `readonly`         | Todos leen; solo el constructor escribe                                | Sí (es una propiedad normal) |
| `static`           | Se accede por la clase, no por la instancia                            | Sí                      |
| `#campo`           | Solo la clase, con privacidad **real** del motor de JavaScript         | Sí, pero inaccesible    |

```typescript
class Account {
  private balance = 100;
  #secret = "hash";
}

const account = new Account();
account.balance; // error TS2341: Property 'balance' is private and only
                 // accessible within class 'Account'.
```

> [!WARNING]
> **`private` de TypeScript no es privacidad real.** Es una restricción que el compilador verifica y luego **borra**. En el JavaScript emitido, `balance` es una propiedad normal y accesible:
>
> ```javascript
> // Ejecutando el JS compilado de la clase anterior
> console.log(account.balance); // 100
> console.log(Object.keys(account)); // [ 'balance' ]
> ```
>
> Si necesitás que un dato sea inaccesible incluso para quien inspecciona el objeto en runtime (contraseñas, tokens, claves derivadas), usá **campos privados con `#`**: son privacidad del lenguaje JavaScript, no del compilador.

### 6.3 _Parameter properties_: el atajo del constructor

```typescript
class Point {
  constructor(
    public readonly x: number,
    public readonly y: number,
    private label = "punto",
  ) {}

  toString(): string {
    return `${this.label}(${this.x}, ${this.y})`;
  }
}

console.log(new Point(1, 2).toString()); // punto(1, 2)
```

Es azúcar sintáctica: declara el campo y lo asigna en una sola línea. Es el estilo que usa NestJS en sus servicios (`constructor(private readonly repo: UserRepository) {}`).

> [!NOTE]
> Las _parameter properties_ **no son sintaxis borrable**: `node archivo.ts` falla con ellas. Funcionan con `tsc` y con `tsx`, que es la configuración de este curso.

### 6.4 Getters y setters

Permiten exponer una propiedad calculada o validar una asignación sin cambiar la interfaz pública:

```typescript
class User {
  readonly id: number;
  name: string;
  email: string;
  private role: Role;
  #passwordHash: string;

  constructor(
    id: number,
    name: string,
    email: string,
    role: Role,
    passwordHash: string,
  ) {
    this.id = id;
    this.name = name;
    this.email = email;
    this.role = role;
    this.#passwordHash = passwordHash;
  }

  // Getter calculado: se lee como propiedad, no como método
  get roleLabel(): string {
    return this.role === "ADMIN"
      ? "Administrador"
      : this.role === "DOCTOR"
        ? "Médico"
        : "Recepcionista";
  }

  get canManageUsers(): boolean {
    return this.role === "ADMIN";
  }

  // Setter con validación: la asignación puede rechazarse
  set emailAddress(value: string) {
    if (!value.includes("@")) {
      throw new Error(`Email inválido: ${value}`);
    }
    this.email = value;
  }

  checkPassword(candidate: string): boolean {
    return candidate.length >= 8 && this.#passwordHash !== "";
  }
}

const user = new User(1, "Ana", "ana@hospital.local", "ADMIN", "hash");
console.log(user.roleLabel); // "Administrador" — sin paréntesis
console.log(user.canManageUsers); // true
console.log(user.checkPassword("secreta123")); // true

user.emailAddress = "sin-arroba"; // Error: Email inválido: sin-arroba
```

| Regla                                    | Detalle                                                                                     |
| ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| Un getter no lleva paréntesis al invocarse | `user.roleLabel` (no `user.roleLabel()`)                                                   |
| Un getter sin setter es de solo lectura  | `user.canManageUsers = false` → error TS2540                                                |
| El setter no puede tener el mismo nombre que un getter de distinto tipo | `get x(): string` + `set x(v: number)` es error: el tipo debe ser único |
| Un getter nunca debe tener efectos secundarios | Si necesitás hacer trabajo costoso, es un método, no una propiedad                     |

### 6.5 `this`: el contexto que se pierde

`this` es la causa de la mitad de los bugs "misteriosos" en JavaScript. En TypeScript sigue siendo dinámico: los tipos **no** lo corrigen.

```typescript
class Counter {
  private count = 0;

  incrementBroken(): void {
    this.count += 1; // `this` depende de cómo se invoque
  }

  incrementSafe = (): void => {
    this.count += 1; // el arrow captura el `this` de la instancia al construirse
  };

  get value(): number {
    return this.count;
  }
}

const counter = new Counter();
const broken = counter.incrementBroken;
broken(); // TypeError: Cannot read properties of undefined (reading 'count')
```

| Forma                                  | ¿Conserva `this` al desacoplarse? | Cuándo usarla                                    |
| -------------------------------------- | --------------------------------- | ------------------------------------------------ |
| Método normal `metodo() {}`            | No (depende del receptor)         | Cuando siempre se llama como `obj.metodo()`      |
| Arrow como campo `metodo = () => {}`   | Sí                                | Callbacks, listeners, `setTimeout`, paso por referencia |
| `metodo() {}.bind(this)`               | Sí, pero explícito                | Cuando no se puede cambiar la declaración        |
| `static`                               | No aplica: no hay instancia       | Utilidades que no dependen del estado            |

> [!TIP]
> Si vas a pasar un método como callback (`array.map(obj.metodo)`, `emitter.on("x", obj.metodo)`, `setTimeout(obj.metodo)`), declaralo como **arrow function de campo**. Es la solución más limpia y la que evita el clásico `Cannot read properties of undefined`.

### 6.6 `implements` y clases abstractas

```typescript
interface Repository<T> {
  findAll(): readonly T[];
  findById(id: number): T | undefined;
}

abstract class BaseRepository<T extends { id: number }> implements Repository<T> {
  protected items: T[] = [];

  findAll(): readonly T[] {
    return this.items;
  }

  findById(id: number): T | undefined {
    return this.items.find((item) => item.id === id);
  }

  // Contrato obligatorio para las subclases: no tiene implementación
  abstract create(input: Omit<T, "id">): T;
}
```

| Concepto      | Qué expresa                                                                   |
| ------------- | ------------------------------------------------------------------------------ |
| `implements`  | La clase **se compromete** a cumplir la interfaz; no hereda implementación      |
| `extends`     | La clase **hereda** campos y métodos de la clase base                           |
| `abstract`    | No se puede instanciar y puede declarar métodos sin cuerpo                      |
| `protected`   | Permite que la subclase use `items` sin exponerlo al exterior                   |

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 7. Decoradores

Un **decorador** es una función que se aplica a una clase, un método, una propiedad o un parámetro **en el momento en que se define**, y que puede observarla, modificarla o registrar metadatos sobre ella. Es la base de la metaprogramación declarativa en el ecosistema TypeScript: NestJS, TypeORM, class-validator y Angular están construidos sobre este mecanismo.

```typescript
@Log("User") // ← se ejecuta al definir la clase, no al instanciarla
class AuditedUser extends User {}
```

> [!IMPORTANT]
> Un decorador **no se ejecuta cuando usás la clase**, sino cuando el módulo se carga y la definición se evalúa. Esa diferencia explica por qué un `@Log` imprime su mensaje antes de cualquier `console.log` del programa: el decorador ya corrió al importar el archivo.

### 7.1 Habilitarlos en `tsconfig.json`

Existen dos familias de decoradores y **no son intercambiables**:

| Familia                      | Flag necesario                    | Estándar                                | Ecosistema que la usa                     |
| ---------------------------- | --------------------------------- | --------------------------------------- | ----------------------------------------- |
| **Legacy (experimental)**    | `"experimentalDecorators": true`  | Propuesta antigua de TypeScript         | NestJS, TypeORM, Angular, class-validator |
| **Estándar (ES decorators)** | Nada (TypeScript 5+)              | Etapa 3 de ECMAScript, ya estandarizado | Frameworks nuevos, librerías modernas     |

Este curso usa **legacy decorators**, porque es lo que vas a encontrar en cualquier proyecto NestJS o TypeORM existente:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true
  }
}
```

> [!NOTE]
> Opcionalmente, `"emitDecoratorMetadata": true` hace que el compilador emita metadatos de tipo (`design:type`, `design:paramtypes`) que permiten inyección de dependencias por tipo, como hace NestJS. Requiere instalar `reflect-metadata` y no es necesario para entender el mecanismo.

### 7.2 Tipos de decorador y sus firmas

| Tipo          | Firma (legacy)                                          | Se aplica a                      | Uso típico                                     |
| ------------- | ------------------------------------------------------- | -------------------------------- | ---------------------------------------------- |
| **Clase**     | `(target: Function) => void`                            | `class`                          | Registrar, inyectar metadatos, aplicar mixins  |
| **Método**    | `(target, key, descriptor: PropertyDescriptor) => void` | métodos de instancia o estáticos | Logging, medición, caché, control de acceso    |
| **Propiedad** | `(target, key: string) => void`                         | campos                           | Validación, mapeo a columnas de ORM            |
| **Parámetro** | `(target, key, index: number) => void`                  | parámetros de método/constructor | Inyección de dependencias                      |

### 7.3 Implementación: `@Log`, `@Measure` y `@Required`

```typescript
// src/decorators/log.ts

// Decorador de clase: recibe el constructor
export function Log(prefix: string): ClassDecorator {
  return (target) => {
    console.log(`[Log] ${prefix} registrado -> ${target.name}`);
  };
}

// Decorador de método: envuelve la implementación original
export function Measure(
  target: object,
  propertyKey: string,
  descriptor: PropertyDescriptor,
): void {
  const original = descriptor.value as (...args: unknown[]) => unknown;

  descriptor.value = function (this: unknown, ...args: unknown[]) {
    const startedAt = performance.now();
    const result = original.apply(this, args);
    const elapsed = (performance.now() - startedAt).toFixed(2);
    console.log(`[Measure] ${propertyKey} tardó ${elapsed}ms`);
    return result;
  };
}

// Decorador de propiedad: marca la propiedad como obligatoria
export function Required(target: object, propertyKey: string): void {
  Object.defineProperty(target, `required:${propertyKey}`, {
    value: true,
    enumerable: false,
  });
}
```

Uso:

```typescript
// src/app.ts
import { Log, Measure, Required } from "./decorators/log.js";
import { User } from "./domain/user.js";

@Log("User")
class AuditedUser extends User {
  @Required
  override describe(): string {
    return `[audit] ${super.describe()}`;
  }

  @Measure
  syncProfile(): string {
    return `sync ${this.email}`;
  }
}

const audited = new AuditedUser(
  4,
  "Diego Paz",
  "diego@hospital.local",
  "RECEPTIONIST",
  "hash",
);

audited.syncProfile();
```

Salida:

```text
[Log] User registrado -> AuditedUser
[Measure] syncProfile tardó 0.01ms
```

`override` es obligatorio con `noImplicitOverride: true`: deja explícito que el método reemplaza al de la clase base. Evita el bug de "creí que agregaba un método y en realidad pisé uno existente".

### 7.4 Orden de aplicación

Las **expresiones** de los decoradores se evalúan de arriba hacia abajo, pero las **funciones se aplican** de abajo hacia arriba, y los miembros se decoran antes que la clase. La traza real de este archivo:

```typescript
@mark("class", "Demo")
class Demo {
  @mark("propiedad", "a") a = 1;
  @mark("propiedad", "b") b = 2;
  @mark("metodo", "m1") m1() {}
  @mark("metodo", "m2") m2() {}
  @mark("propiedad-estatica", "s") static s = 3;
}
```

```text
aplicado: propiedad a
aplicado: propiedad b
aplicado: metodo m1
aplicado: metodo m2
aplicado: propiedad-estatica s
aplicado: class Demo
```

Orden: **miembros de instancia en orden de declaración → miembros estáticos → clase**.

### 7.5 Advertencias prácticas

> [!WARNING]
> **Los decoradores no son sintaxis borrable.** `node src/app.ts` falla con `SyntaxError: Invalid or unexpected token` en la línea del `@`. Necesitás `tsx` en desarrollo o compilar con `tsc` antes de ejecutar. Es la razón concreta por la que el proyecto de la Tarea 016 no usa el soporte nativo de Node.

| Error frecuente                                                              | Causa                                                       | Solución                                         |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------ |
| `Unable to resolve signature of class decorator`                             | El decorador declara un tipo de retorno incompatible        | Usar `ClassDecorator` o no devolver nada         |
| `Expected ";" but found "@"` al decorar un miembro estático                   | Se escribió `static @dec s = 3`                             | El orden correcto es `@dec static s = 3`         |
| `Experimental support for decorators is a feature that is subject to change` | Falta `experimentalDecorators`                              | Agregar el flag al `tsconfig.json`               |
| El decorador no imprime nada                                                 | Se lo confundió con un método y se lo invocó con paréntesis | Un decorador se aplica con `@nombre`, sin invocarlo |

### 7.6 Dónde te los vas a encontrar

| Librería            | Ejemplo                                     | Qué hace el decorador                              |
| ------------------- | ------------------------------------------- | -------------------------------------------------- |
| **NestJS**          | `@Controller("/patients")`, `@Injectable()` | Registra la clase en el contenedor de dependencias |
| **NestJS**          | `@Get(":id")`, `@Body()`, `@Param("id")`    | Asocia un método a una ruta y extrae parámetros    |
| **TypeORM**         | `@Entity()`, `@Column()`, `@ManyToOne()`    | Mapea la clase a una tabla y sus relaciones        |
| **class-validator** | `@IsEmail()`, `@MinLength(8)`               | Valida propiedades al construir el DTO             |
| **Angular**         | `@Component()`, `@Input()`                  | Declara componentes y sus entradas                 |

Entender la firma de un decorador de método es lo que te permite leer el código de un `@Get(":id")` y saber **qué está pasando por debajo**: una función que envuelve el método original y lo registra en una tabla de rutas.

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 8. Tarea 016: proyecto Node.js configurado con TypeScript

> [!IMPORTANT]
> **Objetivo:** dejar un proyecto Node.js + TypeScript **realmente funcional**, con verificación de tipos, compilación a `dist/`, ejecución en producción y recarga automática en desarrollo. No alcanza con que "compile en el editor": el entregable es un proyecto que se pueda clonar, instalar y correr con tres comandos.

### Alcance

1. Proyecto Node.js con **ES Modules** (`"type": "module"`) y TypeScript en modo `strict`.
2. Estructura `src/` → `dist/` con separación entre código fuente y artefactos.
3. Scripts `dev`, `build`, `start` y `typecheck` funcionando.
4. Un dominio mínimo que demuestre **todo** lo visto en la clase: tipos, interfaces, arreglos tipados, clase con encapsulamiento y getters/setters, y al menos un decorador.
5. `node_modules/`, `dist/` y el archivo de variables de entorno fuera del control de versiones.

### Paso 1 — Crear el proyecto e instalar dependencias

```bash
mkdir typescript-node-basics
cd typescript-node-basics
npm init -y
npm i -D typescript @types/node tsx rimraf
```

| Paquete       | Rol                                                                       |
| ------------- | ------------------------------------------------------------------------- |
| `typescript`  | El compilador `tsc`: verifica tipos y emite JavaScript                     |
| `@types/node` | Declaraciones de tipos de las APIs de Node (`process`, `console`, `fs`…)   |
| `tsx`         | Ejecuta TypeScript directamente y recarga al guardar (reemplaza a ts-node) |
| `rimraf`      | Borra `dist/` de forma portable (equivalente a `rm -rf`)                   |

### Paso 2 — Configurar `package.json`

```json
{
  "name": "typescript-node-basics",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/app.ts",
    "build": "rimraf dist && tsc",
    "start": "node dist/app.js",
    "typecheck": "tsc --noEmit"
  },
  "devDependencies": {
    "@types/node": "^26.6.11",
    "rimraf": "^6.1.4",
    "tsx": "^4.23.15",
    "typescript": "^7.0.2"
  }
}
```

> [!NOTE]
> `"type": "module"` habilita ES Modules reales. Sin esa línea, Node interpreta los `.js` generados como CommonJS y los `import` fallan.

### Paso 3 — Crear `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["ES2023"],
    "types": ["node"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "declaration": true,
    "sourceMap": true,
    "verbatimModuleSyntax": true,
    "experimentalDecorators": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

| Opción                     | Por qué está                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| `rootDir` / `outDir`       | Separa fuente de artefactos: `src/` compila a `dist/`                                           |
| `strict`                   | Activa el conjunto de chequeos estrictos (incluye `strictNullChecks` y `noImplicitAny`)         |
| `noUncheckedIndexedAccess` | `arreglo[i]` devuelve `T \| undefined`: obliga a tratar el caso vacío                            |
| `noImplicitOverride`       | Exige `override` al redefinir un método heredado                                               |
| `declaration`              | Genera `.d.ts`, necesarios si el paquete se consume desde otro proyecto TS                      |
| `sourceMap`                | Permite depurar el `.ts` original desde el `.js` compilado                                     |
| `verbatimModuleSyntax`     | Obliga a distinguir `import` de `import type`, evitando imports fantasma en ESM                 |
| `types: ["node"]`          | Carga las declaraciones de Node (sin esto, `console` y `process` no existen para el compilador) |
| `experimentalDecorators`   | Habilita los decoradores legacy usados en la clase                                              |

> [!TIP]
> **No dejes el `tsconfig.json` que genera `npx tsc --init` sin revisarlo.** Viene con decenas de opciones comentadas y valores pensados para compatibilidad amplia, no para un proyecto nuevo con Node moderno.

### Paso 4 — Crear la estructura de archivos

```text
typescript-node-basics/
├── src/
│   ├── app.ts                 # punto de entrada
│   ├── decorators/
│   │   └── log.ts             # @Log, @Measure, @Required
│   └── domain/
│       ├── types.ts           # Role, Person, Doctor, RolePermissions
│       └── user.ts            # clase User
├── dist/                      # generado por el build (no se versiona)
├── .gitignore
├── package.json
└── tsconfig.json
```

### Paso 5 — Escribir el dominio

```typescript
// src/domain/types.ts
export type Role = "ADMIN" | "DOCTOR" | "RECEPTIONIST";

export interface Person {
  readonly id: number;
  name: string;
  email: string;
}

export interface Doctor extends Person {
  role: "DOCTOR";
  specialty: string;
  yearsOfExperience?: number;
}

export type RolePermissions = Record<Role, readonly string[]>;
```

```typescript
// src/domain/user.ts
import type { Person, Role, RolePermissions } from "./types.js";

const PERMISSIONS: RolePermissions = {
  ADMIN: ["patients:read", "patients:write", "users:manage"],
  DOCTOR: ["patients:read", "patients:write"],
  RECEPTIONIST: ["patients:read"],
};

export class User implements Person {
  readonly id: number;
  name: string;
  email: string;
  private role: Role;
  #passwordHash: string;
  static readonly MIN_PASSWORD_LENGTH = 8;

  constructor(
    id: number,
    name: string,
    email: string,
    role: Role,
    passwordHash: string,
  ) {
    this.id = id;
    this.name = name;
    this.email = email;
    this.role = role;
    this.#passwordHash = passwordHash;
  }

  get roleLabel(): string {
    return this.role === "ADMIN"
      ? "Administrador"
      : this.role === "DOCTOR"
        ? "Médico"
        : "Recepcionista";
  }

  get canManageUsers(): boolean {
    return PERMISSIONS[this.role].includes("users:manage");
  }

  set emailAddress(value: string) {
    if (!value.includes("@")) {
      throw new Error(`Email inválido: ${value}`);
    }
    this.email = value;
  }

  hasPermission(permission: string): boolean {
    return PERMISSIONS[this.role].includes(permission);
  }

  checkPassword(candidate: string): boolean {
    return (
      candidate.length >= User.MIN_PASSWORD_LENGTH && this.#passwordHash !== ""
    );
  }

  describe(): string {
    return `${this.name} (${this.roleLabel})`;
  }
}
```

### Paso 6 — Escribir el punto de entrada con decoradores

```typescript
// src/app.ts
import { Log, Measure, Required } from "./decorators/log.js";
import { User } from "./domain/user.js";
import type { Doctor, Person } from "./domain/types.js";

@Log("User")
class AuditedUser extends User {
  @Required
  override describe(): string {
    return `[audit] ${super.describe()}`;
  }

  @Measure
  syncProfile(): string {
    return `sync ${this.email}`;
  }
}

const people: Person[] = [
  new User(1, "Ana Gómez", "ana@hospital.local", "ADMIN", "hash"),
  new User(2, "Bruno Díaz", "bruno@hospital.local", "DOCTOR", "hash"),
];

const doctor: Doctor = {
  id: 3,
  name: "Carla Ruiz",
  email: "carla@hospital.local",
  role: "DOCTOR",
  specialty: "Cardiología",
};

const metric: readonly [string, number] = ["pacientes", people.length];
const [label, total] = metric;

const audited = new AuditedUser(
  4,
  "Diego Paz",
  "diego@hospital.local",
  "RECEPTIONIST",
  "hash",
);
audited.syncProfile();

console.log(people.map((person) => `${person.id}:${person.name}`).join(" | "));
console.log(
  `${doctor.name} - ${doctor.specialty} - exp: ${doctor.yearsOfExperience ?? "sin dato"}`,
);
console.log(`${label}: ${total}`);
console.log(audited.describe(), "|", audited.roleLabel, "|", audited.canManageUsers);
```

```typescript
// src/decorators/log.ts
export function Log(prefix: string): ClassDecorator {
  return (target) => {
    console.log(`[Log] ${prefix} registrado -> ${target.name}`);
  };
}

export function Measure(
  target: object,
  propertyKey: string,
  descriptor: PropertyDescriptor,
): void {
  const original = descriptor.value as (...args: unknown[]) => unknown;

  descriptor.value = function (this: unknown, ...args: unknown[]) {
    const startedAt = performance.now();
    const result = original.apply(this, args);
    const elapsed = (performance.now() - startedAt).toFixed(2);
    console.log(`[Measure] ${propertyKey} tardó ${elapsed}ms`);
    return result;
  };
}

export function Required(target: object, propertyKey: string): void {
  Object.defineProperty(target, `required:${propertyKey}`, {
    value: true,
    enumerable: false,
  });
}
```

### Paso 7 — Configurar `.gitignore`

```text
node_modules/
dist/
*.log
.env
.env.*
!.env.example
```

### Paso 8 — Verificar que todo funciona

```bash
npm run typecheck   # sin salida = sin errores de tipos
npm run build       # borra dist/ y compila
npm start           # ejecuta dist/app.js
npm run dev         # recarga automática al guardar
```

Salida esperada de `npm start`:

```text
[Log] User registrado -> AuditedUser
[Measure] syncProfile tardó 0.01ms
1:Ana Gómez | 2:Bruno Díaz
Carla Ruiz - Cardiología - exp: sin dato
pacientes: 2
[audit] Diego Paz (Recepcionista) | Recepcionista | false
```

Contenido esperado de `dist/`:

```text
dist/
├── app.d.ts
├── app.js
├── app.js.map
├── decorators/log.js
└── domain/{types.js,user.js}
```

> [!IMPORTANT]
> Verificá también el **camino negativo**: cambiá a propósito `const total: number = "42"` y confirmá que `npm run typecheck` falla con `error TS2322: Type 'string' is not assignable to type 'number'.` Un proyecto TypeScript que nunca falla probablemente no está chequeando nada.

### Criterios de aceptación

- [ ] `npm run typecheck` termina sin errores con `strict: true` y `noUncheckedIndexedAccess: true`.
- [ ] `npm run build` genera `dist/` con archivos `.js`, `.js.map` y `.d.ts`.
- [ ] `npm start` ejecuta `dist/app.js` y produce la salida esperada.
- [ ] `npm run dev` recompila y reinicia al modificar un archivo dentro de `src/`.
- [ ] `node_modules/`, `dist/` y el archivo de entorno no están versionados.
- [ ] Todos los imports relativos terminan en `.js` y los tipos se importan con `import type`.
- [ ] El proyecto demuestra, en código propio: una unión de literales, una `interface`, un arreglo tipado con `readonly`, una clase con campo privado `#`, un getter y un setter con validación, y un decorador aplicado.
- [ ] Un error de tipos provocado a propósito es detectado por `npm run typecheck`.

### Errores comunes al configurar el proyecto

| Síntoma                                                                                       | Causa                                    | Solución                                             |
| --------------------------------------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------------------- |
| `Cannot find name 'console'` / `'process'`                                                    | Falta `@types/node` o la opción `types`  | `npm i -D @types/node` y `"types": ["node"]`         |
| `error TS2835: Relative import paths need explicit file extensions`                            | Import relativo sin `.js`                | Escribir `./domain/user.js`                          |
| `error TS1484: 'Person' is a type and must be imported using a type-only import`               | `verbatimModuleSyntax` activo            | `import type { Person } from "./types.js"`           |
| `SyntaxError: Invalid or unexpected token` en la línea del `@`                                 | Se ejecutó con `node` un archivo con decoradores | Usar `tsx` o compilar con `tsc`                |
| `error TS5112: tsconfig.json is present but will not be loaded…`                               | Se pasaron archivos por línea de comandos | Usar `tsc --noEmit` sin archivos, o `--ignoreConfig` |
| `Cannot find module '/.../dist/app.js'`                                                        | No se compiló antes de `start`           | `npm run build`                                      |
| `error TS1286: ESM syntax is not allowed in a CommonJS module`                                 | Falta `"type": "module"`                 | Agregarlo al `package.json`                          |

> [!NOTE]
> **Sobre las referencias de la consigna:** el [gist de Klerith](https://gist.github.com/Klerith/47af527da090043f604b972b22dd4c01) usa `ts-node` + `nodemon` y `rimraf`, y la [guía oficial de Node.js](https://nodejs.org/learn/typescript/introduction) explica el modelo de tipos y el borrado. Este proyecto llega al mismo resultado con dos diferencias deliberadas: **`tsx` en lugar de `ts-node`** (funciona con ES Modules sin configuración de _loaders_) y **`NodeNext` en lugar de CommonJS**. Si seguís el gist al pie de la letra, vas a necesitar `nodemon.json` con `"exec": "npx ts-node ./src/app.ts"` y quitar `"type": "module"`; ambas rutas son válidas, pero no se mezclan.

<sub>[⬆ Volver al índice](#contenido)</sub>

---

## 9. Referencias

- 📘 [Node.js Learn — Introduction to TypeScript](https://nodejs.org/learn/typescript/introduction)
- 🛠️ [Node.js — Running TypeScript natively (type stripping)](https://nodejs.org/en/learn/typescript/run-natively)
- 📘 [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- 📘 [TypeScript — Decorators](https://www.typescriptlang.org/docs/handbook/decorators.html)
- ⚙️ [TSConfig Reference](https://www.typescriptlang.org/tsconfig)
- 📝 [Gist — Pasos para usar Node con TypeScript (ts-node + nodemon)](https://gist.github.com/Klerith/47af527da090043f604b972b22dd4c01)
- ⚡ [tsx — TypeScript Execute](https://tsx.is/)
- 📦 [DefinitelyTyped — repositorio de `@types/*`](https://github.com/DefinitelyTyped/DefinitelyTyped)
- 🏗️ [NestJS — Custom decorators](https://docs.nestjs.com/custom-decorators)
- 🗄️ [TypeORM — Entities and decorators](https://typeorm.io/entities)

## Mentor

**Ariel Duarte** · Kopius · The Academy

<sub>[⬆ Volver al índice](#contenido)</sub>
