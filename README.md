# PROJECT GUARD

PROJECT GUARD é um aplicativo Android de proteção comportamental e bem-estar digital. O produto cria uma camada de proteção entre o impulso e a ação, com privacidade por padrão e linguagem não julgadora.

## Estado atual

Esta primeira etapa entrega somente a fundação técnica:

- projeto Android em Kotlin;
- Jetpack Compose com tema escuro e identidade inicial;
- módulos `app` e `core:common`;
- configuração de build reproduzível com Gradle Wrapper;
- documentação inicial de arquitetura, privacidade, produto, desenvolvimento e roadmap;
- testes unitários básicos.

VPN, bloqueio, banco local, intervenção, IA, backend e funcionalidades sensíveis ainda não estão implementados.

## Ambiente

- Android Studio 2025.3.4 ou mais recente;
- JDK 17 ou mais recente compatível com o Android Gradle Plugin;
- Android SDK Platform 37;
- SDK Build-Tools 36.1.0 ou mais recente;
- Gradle Wrapper 9.4.1.

O projeto não versiona `local.properties`. Configure o SDK pelo Android Studio ou pelas variáveis de ambiente `ANDROID_HOME`/`ANDROID_SDK_ROOT`.

## Comandos

No Windows:

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat test
```

Para abrir no Android Studio, selecione a pasta raiz do projeto e aguarde a sincronização do Gradle.

## Princípios

- local-first e coleta mínima;
- consentimento explícito para proteções avançadas;
- nenhum histórico completo de navegação;
- nenhum segredo ou token no código-fonte;
- evolução incremental, com testes e documentação em cada etapa.
