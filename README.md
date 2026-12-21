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

## 🚀 Como executar

### Pré-requisitos

- [Android Studio](https://developer.android.com/studio) (versão recente, compatível com AGP 9.x)
- JDK 11 ou superior
- Android SDK com **Compile SDK 36** instalado

### Passos

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd Volar_Dstructure
   ```
2. Abra a pasta no **Android Studio** e aguarde a sincronização do Gradle.
3. Conecte um dispositivo físico (com depuração USB ativada) ou inicie um **emulador** (API 24+).
4. Clique em **Run ▶** ou execute:
   ```bash
   ./gradlew assembleDebug
   ./gradlew installDebug
   ```

### Linha de comando (sem Android Studio)

Defina o caminho do SDK em `local.properties`:

```properties
sdk.dir=/caminho/para/Android/sdk
```

Depois compile o APK de debug:

```bash
./gradlew assembleDebug
# APK gerado em app/build/outputs/apk/debug/
```

## 🧪 Testes

```bash
# Testes unitários
./gradlew test

# Testes instrumentados (requer emulador/dispositivo)
./gradlew connectedAndroidTest
```

## 🎨 Personalização

- **Tema:** edite os arquivos em `app/src/main/java/com/example/volar_dstructure/ui/theme/` (`Color.kt`, `Theme.kt`, `Type.kt`) para alterar cores, tipografia e suporte a modo claro/escuro.
- **Identificador do app:** `applicationId = "com.example.volar_dstructure"` em `app/build.gradle.kts`.
- **Nome exibido:** string `app_name` em `app/src/main/res/values/strings.xml`.

## 📄 Licença

Projeto de exemplo — use e modifique livremente.
