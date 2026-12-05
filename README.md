# YouTube UI – AD2

Atividade de Aprendizagem a Distância 2 (AD2) da disciplina de Programação para Dispositivos Móveis (TSI – IFC Camboriú).

A proposta era implementar a interface gráfica de um aplicativo à escolha. Escolhi o YouTube, com duas telas: o feed inicial e a tela do player. O projeto é só de interface, então vídeos, canais e visualizações são dados de exemplo.

| Feed inicial | Filtro por categoria | Aba "Você" | Tela do player |
|---|---|---|---|
| ![Feed inicial](docs/tela-inicial.png) | ![Filtro Java](docs/filtro-java.png) | ![Aba Você](docs/tela-voce.png) | ![Player](docs/tela-player.png) |

## Demonstração

Vídeo curto (cerca de 16 s) do app rodando no emulador: filtro por categoria, abertura do player e a aba "Você".

https://github.com/user-attachments/assets/3905ad57-3c70-4029-989a-fd529dcb7b7f

## Elementos de interface utilizados

**Tela inicial (`activity_main.xml`)**
- `ConstraintLayout` como container principal.
- `MaterialToolbar` com o logo e o menu (transmitir, notificações, pesquisa).
- `ChipGroup` dentro de um `HorizontalScrollView`: tocar em um chip filtra a lista.
- `RecyclerView` com a lista de vídeos; cada item (`item_video.xml`) usa `ImageView`, `TextView` e `ImageView` como botão.
- `BottomNavigationView` com Início, Shorts, Criar, Inscrições e Você. As abas **trocam a tela de verdade**: Início mostra o feed, Você mostra o perfil (com `ScrollView` e faixa de histórico) e as demais mostram uma tela de "em breve". O botão Voltar leva de volta ao Início.

**Tela do player (`activity_watch.xml` e `header_watch.xml`)**
- `ConstraintLayout` com `Guideline` para alinhar os controles.
- `MaterialToolbar` sobre o vídeo, com o botão de voltar.
- `ImageView` (miniatura), `ImageButton` (play/pause) e `SeekBar` com o tempo em `TextView`. A barra avança sozinha enquanto o vídeo está "reproduzindo".
- `Button` (Inscrever-se, Gostei, Compartilhar, Baixar, Salvar) e `EditText` para comentário.
- `ListView` com os vídeos de "A seguir", usando um `ArrayAdapter` próprio.

A navegação entre as telas usa `Intent` para abrir a `WatchActivity`.

O projeto usa Java e layouts em XML, como visto na disciplina. Os textos da interface e os dados de exemplo dos vídeos ficam em `res/values/strings.xml`, e as miniaturas (`res/drawable-nodpi`) e os ícones vetoriais (`res/drawable`) são locais, então não há imagens externas.

## Estrutura do projeto

```
app/src/main/
├── AndroidManifest.xml          Activities do app (MainActivity é a inicial)
├── java/com/example/youtubeui/
│   ├── MainActivity.java        feed, chips, barra inferior e botão Voltar
│   ├── WatchActivity.java       tela do player
│   ├── VideoAdapter.java        adapter do RecyclerView (feed)
│   ├── VideoListAdapter.java    adapter da ListView ("A seguir")
│   ├── Video.java               modelo (guarda ids de recursos; Serializable)
│   └── VideoData.java           dados de exemplo (8 vídeos)
└── res/
    ├── layout/
    │   ├── activity_main.xml        tela inicial
    │   ├── activity_watch.xml       tela do player
    │   ├── header_watch.xml         cabeçalho da lista do player (título, canal, ações, comentário)
    │   ├── item_video.xml           item de vídeo, usado nas duas listas
    │   ├── layout_you.xml           aba "Você"
    │   └── layout_placeholder.xml   abas "em breve"
    ├── menu/                    toolbar (top_menu.xml) e barra inferior (bottom_nav.xml)
    ├── drawable/                ícones vetoriais e fundos
    ├── drawable-nodpi/          miniaturas dos vídeos
    ├── color/                   cores com estado dos chips
    └── values/                  cores, textos e tema
```

## Funcionamento

### Feed e filtro
`MainActivity` carrega os vídeos de `VideoData.getVideos()` e mantém duas listas: `allVideos` (todos) e `shownVideos` (exibidos). Ao trocar de chip, `filterByCategory()` reconstrói `shownVideos` com a categoria escolhida e chama `notifyDataSetChanged()` no `VideoAdapter`. A relação entre chip e categoria fica na tabela `CHIP_CATEGORIES`.

### Navegação inferior
As sub-telas (feed, "Você" e "em breve") estão no mesmo layout, as duas últimas incluídas com `<include>`. `showScreen()` alterna a visibilidade (`VISIBLE`/`GONE`). Um `OnBackPressedCallback`, ativo só fora da aba Início, faz o botão Voltar retornar ao Início.

### Abertura do player
O clique num item chama `openVideo()`, que envia o `Video` como extra da `Intent` (a classe implementa `Serializable`). A `WatchActivity` lê o extra com `IntentCompat.getSerializableExtra()`.

### Player
A duração do vídeo é convertida em segundos e usada como máximo da `SeekBar`. Um `Runnable` agendado por `Handler` avança a barra a cada segundo enquanto está em reprodução; ele é iniciado no `onResume()` e removido no `onPause()`. O botão play/pause alterna o estado e o ícone.

### Cabeçalho e "A seguir"
`header_watch.xml` é adicionado como cabeçalho da `ListView` (`addHeaderView`), para rolar junto com a lista. A lista exibe os demais vídeos (o atual é removido) pelo `VideoListAdapter`; tocar em um deles atualiza o extra e recria a Activity. Os botões do cabeçalho alternam estado (Inscrever-se, Gostei) ou mostram um `Toast`, e o campo de comentário responde à ação Enviar do teclado.

## Índice do código

| Funcionalidade | Local |
|---|---|
| Inicialização da tela inicial | `MainActivity.java:46` |
| Configuração do RecyclerView | `MainActivity.java:74` |
| Abertura do player (Intent) | `MainActivity.java:81` |
| Filtro por chips | `MainActivity.java:87`–`115` |
| Barra inferior e botão Voltar | `MainActivity.java:129`–`161` |
| ViewHolder e bind dos itens | `VideoAdapter.java:33`, `:40` |
| Recebimento do vídeo | `WatchActivity.java:55` |
| Avanço automático da SeekBar | `WatchActivity.java:40`, `:191`, `:197` |
| Cabeçalho e lista "A seguir" | `WatchActivity.java:100`, `:118` |
| Dados de exemplo | `VideoData.java`, `res/values/strings.xml` |

## Como executar

Requisitos: Android Studio Otter (2025.2) ou mais novo. O projeto usa Android Gradle Plugin 8.13, Gradle 8.13 e JDK 21 (o JDK que já vem no Android Studio serve), e a versão mínima do Android é a 7.0 (API 24).

1. Abrir esta pasta no Android Studio (**File > Open**).
2. Aguardar a sincronização do Gradle.
3. Executar no emulador ou em um celular Android.

Ou pela linha de comando:

```bash
./gradlew assembleDebug
```

O APK gerado fica em `app/build/outputs/apk/debug/`.
