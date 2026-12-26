# Codefox Lessons

Official lessons of [Codefox](https://github.com/Mit-Zwei-T-Apps/Codefox). The app downloads them from this repository.

    catalog.json        courses and lessons
    <course>/<id>.md    one file per lesson

A lesson is Markdown with exercise blocks (` ```quiz `, ` ```fill `, ` ```order `, ` ```type `) containing JSON. See the existing files.
A ` ```cheat ` block holds the short note that appears on the cheat sheet after the lesson.
Lessons of a course unlock in the order of `catalog.json`. `"project": true` marks a chapter project.

After changing a lesson, raise its `version` in `catalog.json`, otherwise the app keeps the old copy.
A new lesson also needs an entry in `catalog.json`. `export` of a course can be `java`, `minecraft`, `web`, `python` or `cpp`.

Every push is checked automatically (see the Actions tab).

## License

[CC BY-NC-SA 4.0](LICENSE): share and adapt with credit to **Matteo Mit Zwei T**, not commercially, under the same license.
Selling or other commercial use is only allowed with written permission from Matteo Mit Zwei T (ask at https://github.com/Mit-Zwei-T-Apps).
By contributing you agree to publish your lesson under this license.
