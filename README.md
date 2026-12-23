# Sudoku

Sudoku for computer, iPad and iPhone: 70,000 puzzles in seven levels from
beginner to extreme, three daily puzzles and those of every day before, hints
in four steps that teach the technique behind each move, lessons and training
for the techniques, a solver that solves any valid puzzle and explains every
step, puzzles read from a photo or the camera, a puzzle or a game as it stands
handed on by a link or a QR code, your times and games, and play without a
connection.

**On the web:** <https://kvotab.se/sudoku.html>

This repository holds Sudoku on its own: the page `sudoku.html` and its folder
`sudoku/`, with the files of the site that they use, at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/sudoku.html>.
[sudoku/README.md](sudoku/README.md) says more: what is in the folder, and how
to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
