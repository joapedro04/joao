# Receitas — trabalho de Desenvolvimento Android

![Capa do trabalho](docs/capa-trabalho-android.png)

> 📄 **Resumo da entrega em PDF** (avaliação, testes, como rodar e QR code do repositório): [`docs/ENTREGA-trabalho-final.pdf`](docs/ENTREGA-trabalho-final.pdf)

## Objetivo

App para **encontrar receitas, ver os detalhes, favoritar e cadastrar as suas próprias receitas**.
As receitas vêm da API pública [TheMealDB](https://www.themealdb.com/api.php). Tudo o que o usuário
favorita ou cria fica salvo no celular (Room) e continua lá depois de fechar e abrir o app.

**Fluxo completo:** buscar receitas na API → ver a lista → abrir o detalhe → favoritar ou criar uma
receita → fechar e reabrir o app → as receitas continuam na tela **Salvas**.

> **Etapas no Git**
> - Parcial (Android Views + XML): tag [`parcial-views`](../../tree/parcial-views)
> - Etapa 2 (Jetpack Compose): tag [`etapa2-compose`](../../tree/etapa2-compose) e branch `main`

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

## Arquitetura

Camadas (de cima para baixo, cada uma só conhece a de baixo):

```
ui (Compose + ViewModel)  →  data/repository  →  data/remote (Retrofit)
                                              →  data/local  (Room)
domain/model e domain/validacao: modelos e regras em Kotlin puro, usados por todos
di: AppContainer cria e entrega as dependências
```

**Fluxo de dados (unidirecional):**
1. O usuário digita → a tela chama `viewModel.aoMudarTermo(...)` (evento).
2. O ViewModel espera a digitação parar (`debounce`), chama o repository em `viewModelScope`.
3. O repository busca na API (em `Dispatchers.IO`), salva no Room e devolve a lista.
4. O ViewModel publica um novo `UiState` num `StateFlow`; a tela coleta com
   `collectAsStateWithLifecycle` e se redesenha.
5. Favoritos e receitas criadas são lidos do Room como `Flow`: quando o banco muda, a tela atualiza sozinha.
