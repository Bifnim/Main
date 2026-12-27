# Bifnim · בפנים

Public reader editions for [Bifnim](https://bifnim.pages.dev/).

The **Bifnim** source is included by default. New libraries start with no folders selected. Open **Add books** and expand **Choose folders** to select the collections you want. On the home page, tap a folder title to collapse or expand it. Its books remain searchable while collapsed.

| Folder | Books |
| --- | --- |
| באתי לגני | Bosi LeGani, LeIyuna and Lessons in Basi LeGani 5710 (chapter 17) |
| ה' טבת | Hei Teves 5747 |

Each library has a Hebrew folder name. Add volumes under `<folder>/docs/<series>/<volume>/`. Each folder inside a library’s `docs/` is a series. Its `series.json` declares a title, optional cover, volume order and display titles. Each native volume contains `book.json`, `toc.json`, `presets.json` and a cover. These four legacy editions retain their original section and word identifiers, scan coordinates and custom layout definitions. They use Bifnim's trusted reader format. For new source books use the validated Bifnim MCP draft format.

The `public/` tree preserves the original public resource paths, search indexes and compatibility editions for existing links, older clients and offline readers. The live reader pins a reviewed revision.

Only publish content you have permission to distribute. Never add personal books or credentials here.
