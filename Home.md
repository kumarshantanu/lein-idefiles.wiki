Welcome to the lein-idefiles wiki!

### Multi-editor Paredit cheatsheet

| Description                   | Before                     | After                | Emacs | CCW OSX     | CCW Win/*nix |
|-------------------------------|----------------------------|----------------------|-------|-------------|--------------|
| Go to start of top-level form | N/A                        | N/A                  |       | `Cmd+Alt+A` | `Ctrl+Alt+A` |
| Go to end of top-level form   | N/A                        | N/A                  |       | `Cmd+Alt+E` | `Ctrl+Alt+E` |
| Select top-level form         | N/A                        | N/A                  |       | `Cmd+Alt+T` | `Ctrl+Alt+T` |
| Raise over parent form        | `(spy \|(+ x y) z\|) blah` | `\|(+ x y) z\| blah` |       | `Alt+R`     | `Alt+R` |
|                               | `(spy (+ x y) \|z) blah`   | `\|z blah`           |       |             |         |
| Split                         | `(aaa \|bbb)`              | `(aaa)\| (bbb)`      |       | `Alt+S`     | `Alt+S` |
|                               | `"aaa\|bbb"`               | `"aaa"\|"bbb"`       |       |             |         |
| Join                          | `"aaa bbb"\| "ccc ddd"`    | `"aaa bbb\|ccc ddd"` |       | `Alt+J`     | `Alt+J` |
|                               | `[3 4]\| [5 6 7]`          | `[3 4 \|5 6 7]`      |       |             |         |
| Splice                        | `[foo (ba\|r baz) quux]`   |`[foo ba\|r baz quux]`|       | `Ctrl+S`    |         |
|                               | `[foo ba\|r baz quux]`     | `foo ba|r baz quux`  |       |             |         |
