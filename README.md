# 📱 Desafio POO — Modelagem iPhone

Projeto desenvolvido para o desafio de Programação Orientada a Objetos, modelando um componente **iPhone** relembrando o lançamento de 2007.

O objetivo é representar o iPhone como um dispositivo multifuncional utilizando conceitos de **interfaces**, **implementação de métodos** e **modelagem UML**.

## 🧩 Funcionalidades Modeladas

| Função | Interface | Métodos |
|--------|-----------|---------|
| Reprodutor Musical | ReprodutorMusical | tocar(), pausar(), selecionarMusica(String musica) |
| Aparelho Telefônico | AparelhoTelefonico | ligar(String numero), atender(), iniciarCorreioVoz() |
| Navegação Internet | NavegadorInternet | exibirPagina(String url), adicionarNovaAba(), atualizarPagina() |

## 📌 Diagrama UML (Mermaid)

```mermaid
classDiagram
    class ReprodutorMusical {
        <<interface>>
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
    }

    class AparelhoTelefonico {
        <<interface>>
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
    }

    class NavegadorInternet {
        <<interface>>
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class Iphone {
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    Iphone ..|> ReprodutorMusical
    Iphone ..|> AparelhoTelefonico
    Iphone ..|> NavegadorInternet
```

## 🛠️ Tecnologias Utilizadas

- Java 17 (ou a versão que você usar)
- UML (Mermaid)
- Git e GitHub

## 🎯 Execução do código

Compilar:

```
javac src/*.java
```

Executar:

```
java src.Main
```

## 👨‍💻 Autor

Desenvolvido por **Ricardo Paixão** como parte do desafio da plataforma **DIO**. 🚀