# es_gitmods

Хранилище модов для **Everlasting Summer Git Mods Loader** ([ESGML](https://github.com/tsunderekun/esgml_steam)).

> Осторожно! Только русский язык!

Репозиторий создан для Everlasting Summer Git Mods Loader (ранее — Everlasting Summer Git Downloader). Здесь лежат готовые пакеты модов (`.rpyc` и `.rpa`), которые загрузчик скачивает напрямую по raw-ссылкам GitHub. Скрипты и архивы используются как есть, без сборки.

## Какие моды здесь лежат

| Мод | Файлы |
| --- | --- |
| Лена. Альтернативная концовка | `git_lena_alternate_base.rpyc`, `git_lena_alternate.rpa` |
| История Лены | `git_lena_story_base.rpyc`, `git_lena_story.rpa` |
| Дни с Леной | `git_dayswithlena.rpyc`, `git_dayswithlena_res.rpa` |
| Совёнок в тумане | `git_vkun_fog.rpyc`, `VKUN_MOD.rpa` |
| Эпилог МК1 | `emk1_base.rpyc`, `emk1.rpa` |
| Где мои семнадцать лет? | `base_v17.rpyc`, `git_v17.rpa` |
| Deathbottle | `db_init.rpyc`, `db_images1.rpa`, `db_mixed1.rpa`, `db_mixed2.rpa`, `db_music1.rpa`, `db_music2.rpa` |
| Gesmemories (Memories Never Die) | `git_gesmemories_base.rpyc`, `gesmem_*.rpa` |
| Nightmares | `Nightmares.rpa` |

## Как это подключено к загрузчику

ESGML обращается к файлам из этого репозитория по прямым ссылкам вида `https://github.com/tsunderekun/es_gitmods/raw/master/<файл>`. Они прописаны в `git_default_repo.rpy` в репозитории [esgml_steam](https://github.com/tsunderekun/esgml_steam), например:

```renpy
git_easyrepo(
    'dwl',
    ("https://github.com/tsunderekun/es_gitmods/raw/master/git_dayswithlena.rpyc",
     "https://github.com/tsunderekun/es_gitmods/raw/master/git_dayswithlena_res.rpa"),
    'Дни с Леной',
    u'''Описание мода.'''
)
```

Файлы в этом репозитории не переименовывайте: загрузчик скачивает их по точным именам.

## Размер репозитория

В репозитории около 2,4 ГБ бинарных ассетов (`.rpa` и `.rpyc`), поэтому `git clone` скачает весь этот объём. Для работы загрузчика клонировать репозиторий не нужно — он скачивает отдельные файлы по прямым raw-ссылкам.

## Добавить мод

Если ваш мод был удалён из Мастерской Steam (и он был годным), обратитесь к автору в ВК — [@miku_xikka](https://vk.com/miku_xikka) — и он добавит мод в этот репозиторий.

## Лицензия

Файл лицензии в репозитории отсутствует. Права на сами моды принадлежат их авторам.
