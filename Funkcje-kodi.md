

# Sortowanie

Lista metod ([enum](https://github.com/xbmc/xbmc/blob/master/xbmc/SortFileItem.h)) pobrana jest z `xbmc/SortFileItem.h` i się nie zmienia od K18 przez K19 do K20.

### Metody sortowania

Wszystkie metody, których przycisk `buttonId` jest (—) nie są dostępne w pluginach (w `xmbcplugin.addSortMethod()`), patrz [źródło](https://github.com/xbmc/xbmc/blob/master/xbmc/filesystem/PluginDirectory.cpp#L214).

Najbardziej interesujące są te, które w polu maska mają (+), który oznacza, że uwzględniony jest argument `label2Mask`, czyli pole po prawej. Jeśli jest kod maski (np. `%G`) to maska jest wymuszona a argument `label2Mask` jest ignorowany.

Wszystkie obsługiwane metody od K19 mogą użyć `lableMask` czyli zdefiniować pole główne (te po lewej)

| Metoda sortowania                           | K18 | K19 | K20 | Folder¹ | Maska | `buttonId` |
| --------------------------------------------| :-: | :-: | :-: | :-: | :--: | ----: |
| `SORT_METHOD_ALBUM`                         |  +  |  +  |  +  |  +  | `%B` |   558 |
| `SORT_METHOD_ALBUM_IGNORE_THE`              |  +  |  +  |  +  |  +  | `%B` |   558 |
| `SORT_METHOD_ARTIST`                        |  +  |  +  |  +  |  +  | `%A` |   557 |
| `SORT_METHOD_ARTIST_AND_YEAR`               |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_ARTIST_IGNORE_THE`             |  +  |  +  |  +  |  +  | `%A` |   557 |
| `SORT_METHOD_BITRATE`                       |  +  |  +  |  +  |  +  | `%X` |   623 |
| `SORT_METHOD_BPM`                           |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_CHANNEL`                       |  +  |  +  |  +  |  +  |  +   | 19029 |
| `SORT_METHOD_CHANNEL_NUMBER`                |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_CLIENT_CHANNEL_ORDER`          |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_COUNTRY`                       |  +  |  +  |  +  |  +  | `%G` |   574 |
| `SORT_METHOD_DATE`                          |  +  |  +  |  +  |  +  | `%J` |   552 |
| `SORT_METHOD_DATEADDED`                     |  +  |  +  |  +  |     | `%a` |   570 |
| `SORT_METHOD_DATE_TAKEN`                    |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_DRIVE_TYPE`                    |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_DURATION`²                     |  +  |  +  |  +  |  +  | `%D` |   180 |
| `SORT_METHOD_EPISODE`                       |  +  |  +  |  +  |  +  | `%R` | 20359 |
| `SORT_METHOD_FILE`                          |  +  |  +  |  +  |  +  |  +   |   561 |
| `SORT_METHOD_FULLPATH`                      |  +  |  +  |  +  |  +  |  +   |   573 |
| `SORT_METHOD_GENRE`                         |  +  |  +  |  +  |  +  | `%G` |   515 |
| `SORT_METHOD_LABEL`                         |  +  |  +  |  +  |  +  |  +   |   551 |
| `SORT_METHOD_LABEL_IGNORE_FOLDERS`          |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_LABEL_IGNORE_THE`              |  +  |  +  |  +  |  +  |  +   |   551 |
| `SORT_METHOD_LASTPLAYED`                    |  +  |  +  |  +  |     | `%G` |   568 |
| `SORT_METHOD_LISTENERS`                     |  +  |  +  |  +  |     | `%W` | 20455 |
| `SORT_METHOD_MPAA_RATING`                   |  +  |  +  |  +  |  +  | `%O` | 20074 |
| `SORT_METHOD_NONE`³                         |  +  |  +  |  +  |  +  |  +   |   552 |
| `SORT_METHOD_ORIG_DATE`                     |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_PLAYCOUNT`                     |  +  |  +  |  +  |  +  | `%V` |   567 |
| `SORT_METHOD_PLAYLIST_ORDER`⁴               |  +  |  +  |  +  |     | `%D` |   559 |
| `SORT_METHOD_PRODUCTIONCODE`                |  +  |  +  |  +  |  +  | `%P` | 20368 |
| `SORT_METHOD_PROGRAM_COUNT`                 |  +  |  +  |  +  |  +  | `%C` |   567 |
| `SORT_METHOD_SIZE`                          |  +  |  +  |  +  |  +  | `%I` |   553 |
| `SORT_METHOD_SONG_RATING`⁵                  |  +  |  +  |  +  |  +  | `%R` |   563 |
| `SORT_METHOD_SONG_USER_RATING`              |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_STUDIO`                        |  +  |  +  |  +  |  +  | `%U` |   572 |
| `SORT_METHOD_STUDIO_IGNORE_THE`             |  +  |  +  |  +  |  +  | `%U` |   572 |
| `SORT_METHOD_TITLE`⁶                        |  +  |  +  |  +  |  +  |  +   |   556 |
| `SORT_METHOD_TITLE_IGNORE_THE`⁶             |  +  |  +  |  +  |  +  |  +   |   556 |
| `SORT_METHOD_TOTAL_DISCS`                   |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_TRACKNUM`                      |  +  |  +  |  +  |  +  |  +   |   554 |
| `SORT_METHOD_UNSORTED`³                     |  +  |  +  |  +  |  +  |  +   |   571 |
| `SORT_METHOD_VIDEO_RATING`⁵                 |  +  |  +  |  +  |  +  | `%R` |   563 |
| `SORT_METHOD_VIDEO_RUNTIME`²                |  +  |  +  |  +  |  +  | `%D` |   180 |
| `SORT_METHOD_VIDEO_SORT_TITLE`⁶⁷            |  +  |  +  |  +  |  +  | `%M` |   556 |
| `SORT_METHOD_VIDEO_SORT_TITLE_IGNORE_THE`⁶⁷ |  +  |  +  |  +  |  +  | `%M` |   556 |
| `SORT_METHOD_VIDEO_TITLE`⁷                  |  +  |  +  |  +  |  +  | `%M` |   369 |
| `SORT_METHOD_VIDEO_USER_RATING`             |  +  |  +  |  +  |     |      |     — |
| `SORT_METHOD_YEAR`, `SORT_METHOD_VIDEO_YEAR` |  +  |  +⁸ |  +  |  +  | `%Y` |   562 |

¹) Folder `+` oznacza, że maska jest stosowana (nie ważne czy wymuszona) także dla folderów.  
²) `SORT_METHOD_DURATION` i `SORT_METHOD_VIDEO_RUNTIME` są tożsame.  
³) `SORT_METHOD_NONE` i `SORT_METHOD_UNSORTED` dają tak samo nieposortowane (`SortByNone`) tyle, że z innym `buttonId`.  
⁴) `SORT_METHOD_PLAYLIST_ORDER` wymusza `label` (bez folderu) w zależności `CSettings::SETTING_MUSICFILES_TRACKFORMAT`.  
⁵) `SORT_METHOD_SONG_RATING` i `SORT_METHOD_VIDEO_RATING` są tożsame.  
⁶) `SORT_METHOD_TITLE*` i `SORT_METHOD_VIDEO_SORT_TITLE*` sortują tak samo (`SortBySortTitle`), maję ten sam `buttonId` (`556`) ale te drugie wymuszają `%M`.  
⁷) `SORT_METHOD_VIDEO_SORT_TITLE*` i `SORT_METHOD_VIDEO_TITLE` sortują tak samo (`SortBySortTitle`), wymuszają `%M` ale mają inny `buttonId`.  
⁸) K19 jest `SORT_METHOD_VIDEO_YEAR`

### Maski sortowania

Maski podzielone są w sekcje `[...]`, które znikają całe, jak niedostępne są dane przez nie wskazane.

Dane są pobierane w `ListItem` z tego co ustawione w [`setInfo()`](https://alwinesch.github.io/group__python__xbmcgui__listitem.html#ga0f1e91e1d5aa61d8dd0eac90e8edbf18).

[Rodzaje masek](https://github.com/xbmc/xbmc/blob/master/xbmc/utils/LabelFormatter.cpp#L32):

- `%A` – Artist
- `%B` – Album
- `%C` – Programs count
- `%D` – Duration
- `%E` – episode number
- `%F` – FileName
- `%G` – Genre
- `%H` – season*100+episode
- `%I` – Size
- `%J` – Date
- `%K` – Movie/Game title
- `%L` – existing Label
- `%M` – number of episodes
- `%N` – Track Number
- `%O` – mpaa rating
- `%P` – production code
- `%Q` – file time
- `%R` – Movie rating
- `%S` – Disc Number
- `%T` – Title
- `%U` – studio
- `%V` – Playcount
- `%W` – Listeners
- `%X` – Bitrate
- `%Y` – Year
- `%Z` – tvshow title
- `%a` – Date Added
- `%b` – Total number of discs
- `%c` – Relevance - Used for actors' appearances
- `%d` – Date and Time
- `%e` – Original release date
- `%f` – bpm
- `%p` – Last Played
- `%r` – User Rating
- `*t` – Date Taken (suitable for Pictures)
