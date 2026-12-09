# If Advanced

<table>
    <tbody>
        <tr>
            <td>
                <strong>Tag:</strong>
            </td>
            <td>
                <img alt="if" src="https://img.shields.io/badge/-while-yellow">
                <img alt="conditions" src="https://img.shields.io/badge/-conditions-yellow">
                <img alt="Boolean logic" src="https://img.shields.io/badge/-Boolean%20logic-yellow">
            </td>
        </tr>
    </tbody>
</table>

Select the languages: [English](#english) | [Italiano](#italiano)

# English

**Theory**
In this exercise, you will need to assign the values `true` or `false` to various variables; the aim is to gain a better understanding of, and learn how to handle, longer and more complex conditions. I have included many logical operators in the exercise; to ensure that these do not pose a problem, I have provided a table showing their meanings and syntax:

| Syntax | Meaning | Explanation |
|---|---|---|
| `!` | NOT (negation) | Inverts the value: `!true` becomes `false` and `!false` becomes `true` |
| `&&` | AND | The result is `true` only if both conditions are true |
| `\|\|` | OR | The result is `true` if at least one of the two conditions is true |

>[!TIP]
> `!!` does not mean OR. It is a double negation: `!!A` returns the same Boolean value as `A`

One last thing, **brackets in a condition are important**:
1. they are much easier to ‘decipher’
2. some older compilers, such as *dev-c++*, require brackets; otherwise, they will return errors

**Solutions:**

<details>
<summary>Click to view the solutions</summary>

```cpp
bool A = true;
bool B = false; // or true
bool C = false;
bool D = true;
```

Let’s look at the first part:

```cpp
A == B || !B
```

Since `A` is `true`, this part is true whether `B` is `true` or `false`:

- If `B` is `true`, `A == B` is true and `!B` is false: `true || false` evaluates to `true`.
- If `B` is `false`, `A == B` is false and `!B` is true: `false || true` evaluates to `true`.

Therefore, the value of `B` does not affect the result, which raises the question: is it really essential to include this condition?

The second part is:

```cpp
!(C == A && C)
```

Since `A` is `true`, `C == A` is true only when `C` is also `true`; therefore, this part is false if `C` is `true` and true if `C` is `false`. To satisfy the condition, we set `C = false`.

Finally, the condition contains `&& D`: with `&&`, both parts must be true, so `D` must be `true`
</details>

<br>

# Italiano

**Teoria**
In questo esercizio dovrai assegnare dei valori `true` o `false` alle varie variabili, l'obbietivo è quello di capire meglio e saper affrontare condizioni più lunghe ed articolate; nell'eserzizio ho inserito molti operatori logici, per essere sicuro che essi non siano un problema ti lascio una tabella con i significati e sintassi:

| Sintassi | Significato | Spiegazione |
|---|---|---|
| `!` | NOT (negazione) | Inverte il valore: `!true` diventa `false` e `!false` diventa `true` |
| `&&` | AND (E) | Il risultato è `true` solo se entrambe le condizioni sono vere |
| `\|\|` | OR (O) | Il risultato è `true` se almeno una delle due condizioni è vera |

>[!TIP]
> `!!` non significa OR È una doppia negazione: `!!A` restituisce lo stesso valore booleano di `A`

Ultima cosa, **le parentesi in una condizioni sono imporatanti**:
1. sono molto più facili da "decifrare"
2. alcuni compilatori più vecchi tipo *dev-c++*, necessitano delle parentesi, se no danno errori


**soluzioni:**

<details>
<summary>Clicka per vedere le soluzioni</summary>

```cpp
bool A = true;
bool B = false; // o true
bool C = false;
bool D = true;
```

Osserviamo la prima parte:

```cpp
A == B || !B
```

dato che `A` vale `true`, questa parte risulta vera sia che `B` valga `true`, sia che valga `false`:

- Se `B` è `true`, `A == B` è vero e `!B` è falso: `true || false` dà `true`.
- Se `B` è `false`, `A == B` è falso e `!B` è vero: `false || true` dà `true`.

Quindi il valore di `B` non cambia il risultato, quindi qui nasce una domanda, è veramente essenziale inserire questa condizione?

La seconda parte è:

```cpp
!(C == A && C)
```

Dato che `A` è `true`, `C == A` è vero solo quando anche `C` è `true`, perciò questa parte è falsa se `C` è `true` e vera se `C` è `false` per soddisfare la condizione, impostiamo `C = false`.

Infine, la condizione contiene `&& D`: con `&&` entrambe le parti devono essere vere, quindi `D` deve valere `true`

</details>
