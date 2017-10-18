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
|                               | `[foo ba\|r baz quux]`     | `foo ba\|r baz quux` |       |             |         |
| Forward slurp                 | `(spy (+ x y) \|) blah`    |`(spy (+ x y) \|blah)`|       | `Cmd+0+Left`| `Ctrl+0+Left`|
|                               |                            |                      |       | `Cmd+0+S`   | `Ctrl+0+S`   |
| Backward slurp                | `(spy + ( x\| y)) blah`    |`(spy (+ x\| y)) blah`|       |`Cmd+9+Right`|`Ctrl+9+Right`|
|                               |                            |                      |       | `Cmd+9+S`   | `Ctrl+9+S`   |
| Forward barf                  | `(spy + ( x\| y) ) blah`   |`(spy + (x\|) y) blah`|       |`Cmd+0+Right`|`Ctrl+0+Right`|
|                               |                            |                      |       |`Cmd+0+B`    |`Ctrl+0+B`    |
| Backward barf                 | `(spy + (x\| y)) blah`     |`(spy + x (\|y)) blah`|       |`Cmd+9+Left` |`Ctrl+9+Left` |
|                               |                            |                      |       |`Cmd+9+B`    |`Ctrl+9+B`    |
