# Receitas — trabalho de Desenvolvimento Android

App para **buscar receitas** na API pública [TheMealDB](https://www.themealdb.com/api.php), ver os detalhes,
**favoritar** e **cadastrar receitas próprias**, que ficam salvas no celular.

## Telas (prints do app rodando no emulador)

| Busca (API) | Detalhe | Salvas (Room) | Validação |
|---|---|---|---|
| <img src="docs/prints/01-busca.png" width="200"> | <img src="docs/prints/02-detalhe.png" width="200"> | <img src="docs/prints/03-salvas.png" width="200"> | <img src="docs/prints/04-validacao.png" width="200"> |

| Snackbar de sucesso | Após fechar e reabrir | Erro sem internet | Fonte do sistema no máximo |
|---|---|---|---|
| <img src="docs/prints/05-salva.png" width="200"> | <img src="docs/prints/06-depois-de-reabrir.png" width="200"> | <img src="docs/prints/07-erro-offline.png" width="200"> | <img src="docs/prints/08-fonte-maxima.png" width="200"> |

Parcial (Views XML):

| Lista (RecyclerView) | Detalhe (favoritar + chips) |
|---|---|
| <img src="docs/prints/parcial-01-lista.png" width="200"> | <img src="docs/prints/parcial-02-detalhe.png" width="200"> |

## Como rodar

| Item | Versão |
|---|---|
| Android Studio | Rabbit 1 (2026.2.1) ou mais recente |
| JDK | 17 ou mais recente (o JBR que vem com o Android Studio já serve) |
| minSdk / targetSdk / compileSdk | 24 (Android 7.0) / 37 / 37 |
| Gradle / AGP / Kotlin | 9.8.0 (wrapper) / 9.4.1 / 2.4.20 |

1. Clone o repositório: `git clone <url-deste-repositório>`
2. No Android Studio: **File > Open** e escolha a pasta do projeto.
3. Aguarde o *Gradle Sync*. O Android Studio baixa sozinho o SDK que faltar e cria o `local.properties`.
4. Escolha um emulador ou celular com Android 7.0 ou mais recente e clique em **Run**.
5. O celular/emulador precisa de **internet** para a primeira busca. Depois disso, as receitas já vistas abrem offline.

Pela linha de comando:

```bash
./gradlew assembleDebug            # gera o APK
./gradlew testDebugUnitTest        # testes unitários (não precisa de emulador)
./gradlew connectedDebugAndroidTest  # testes de UI (precisa de emulador/celular conectado)
```

**Chaves e senhas:** o projeto não usa nenhuma e **não precisa de `secrets.properties`**. A URL do TheMealDB contém `1`, que é a chave
**pública de teste** documentada pelo próprio site. Ela não é um segredo, por isso não há `.env`.
