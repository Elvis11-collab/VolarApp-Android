# Volar_Dstructure

Ambiente de desenvolvimento criativo para Android — projeto nativo em Kotlin com **Jetpack Compose** e **Material 3**.

## 📋 Visão geral

O **Volar_Dstructure** é um aplicativo Android iniciado a partir do template padrão do Android Studio (Empty Activity – Compose), configurado para servir como base de um ambiente de desenvolvimento criativo. A interface é construída inteiramente com Jetpack Compose, seguindo a arquitetura declarativa recomendada pelo Google.

## ✨ Tecnologias

| Categoria | Ferramenta / Biblioteca |
|---|---|
| Linguagem | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Build | Gradle (Kotlin DSL - `.kts`) |
| SDK alvo | Android 16 (API 36) |
| SDK mínimo | Android 7.0 (API 24) |
| JDK | Java 11 |
| Testes | JUnit 4, Espresso, Compose UI Test |

- **AGP (Android Gradle Plugin):** 9.1.1
- **Plugin Compose Compiler:** Kotlin 2.0.21
- **Compose BOM:** 2024.09.00

## 📁 Estrutura do projeto

```
Volar_Dstructure/
├── app/
│   ├── build.gradle.kts                 # Configuração do módulo de aplicação
│   ├── proguard-rules.pro               # Regras de ofuscação/minificação
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml      # Manifesto do aplicativo
│       │   ├── java/com/example/volar_dstructure/
│       │   │   ├── MainActivity.kt      # Activity principal (Compose)
│       │   │   └── ui/theme/            # Tema (cores, tipografia, estilos)
│       │   │       ├── Color.kt
│       │   │       ├── Theme.kt
│       │   │       └── Type.kt
│       │   └── res/                     # Recursos (strings, cores, temas, XML)
│       ├── test/                        # Testes unitários (JUnit)
│       └── androidTest/                 # Testes instrumentados (Espresso/Compose)
├── build.gradle.kts                     # Arquivo de build raiz (plugins)
├── settings.gradle.kts                  # Repositórios e módulos incluídos
├── gradle.properties                    # Propriedades do build Gradle
└── gradle/                              # Wrapper do Gradle
```
