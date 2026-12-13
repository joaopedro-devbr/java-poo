# 04 - Polimorfismo em Java

## Sobre o exercício

Este exercício apresenta o conceito de **polimorfismo** na Programação Orientada a Objetos (POO), utilizando herança e sobrescrita de métodos para demonstrar como diferentes classes podem apresentar comportamentos distintos por meio de uma mesma referência.

O exemplo utiliza as classes `Account` e `SavingsAccount`, em que a segunda herda as características da primeira e sobrescreve o método `withdraw()`.

## Conceitos praticados

- **Herança:** reutilização de atributos e métodos da classe `Account`.
- **Polimorfismo:** utilização de referências do tipo `Account` para trabalhar com objetos de diferentes classes.
- **Sobrescrita de métodos:** redefinição do método `withdraw()` na classe `SavingsAccount`.
- **`@Override`:** anotação utilizada para indicar a sobrescrita de um método herdado.

## Estrutura do projeto

```text
04-polimorfismo/
├── README.md
└── src/
    ├── application/
    │   └── Program.java
    └── entities/
        ├── Account.java
        └── SavingsAccount.java
```

## Funcionamento

O programa cria duas contas:

- Uma instância de `Account`, que aplica uma taxa de R$ 5,00 ao realizar um saque.
- Uma instância de `SavingsAccount`, que sobrescreve o método `withdraw()` e não aplica essa taxa.

Na classe `Program`, ambas são declaradas com referências do tipo `Account`. Ao executar o método `withdraw()`, cada objeto apresenta seu próprio comportamento.

## Resultado esperado

```text
945.0
950.0
```

## Objetivo

Compreender na prática como o polimorfismo permite que objetos de diferentes classes respondam de maneiras distintas à chamada de um mesmo método.

---

**Tecnologias:** Java | Programação Orientada a Objetos (POO)
